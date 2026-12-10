# The Global LLM Landscape: Architectures, Training, Capabilities and Deployment

> **Source note.** Compiled from my knowledge of the primary papers and model cards (arXiv IDs given in §9). I did not run live web checks, so verify figures against the cited source before submitting, especially for fast-moving 2025+ models. Proprietary labs (OpenAI, Anthropic, Google) do not disclose parameter counts or full architecture. "Undisclosed" below means exactly that, not that I don't know.

## 1. Background: the architectural families

| Family | Mechanism | Strength | Typical use |
|---|---|---|---|
| **Encoder-only** | Bidirectional self-attention; trained with masked-token prediction | Rich understanding of text; cheap | Classification, search/embeddings, NER |
| **Decoder-only** | Causal (left-to-right) attention; next-token prediction | Scales best; natural text generation; in-context learning | Chat, code, reasoning (almost all modern LLMs) |
| **Encoder-decoder** | Encoder reads input, decoder generates output via cross-attention | Good for seq-to-seq with fixed input | Translation, summarisation, multilingual instruction tuning |
| **Mixture of Experts (MoE)** | Feed-forward layer replaced by many "experts"; a router activates top-k per token | Large capacity at low per-token compute | Frontier-scale models |
| **State-space / linear-recurrent (Mamba, RWKV)** | Recurrent state updated per token, O(n) in sequence length | Long context, constant memory at inference | Long sequences, edge |
| **Hybrid** | Interleaves attention with SSM and/or MoE layers | Balances quality and efficiency | Long-context production models |

All of these descend from the Transformer (Vaswani et al., 2017). Common modern refinements: RoPE positional encoding, Grouped-Query Attention (GQA), RMSNorm, SwiGLU activations, FlashAttention kernels.

## 2. Generic working mechanism (applies to all Transformer LLMs)

1. **Tokenisation**: text is split into sub-word tokens (BPE/SentencePiece), 32k–250k vocabulary.
2. **Embedding**: each token becomes a vector; position is injected (RoPE rotates query/key vectors).
3. **Transformer blocks** (repeated dozens of times): self-attention mixes information between tokens (softmax(QKᵀ/√d)V); a feed-forward network (dense, or MoE) transforms each token. Residual connections and normalisation stabilise this.
4. **Output head**: final vectors are projected to a probability distribution over the vocabulary.
5. **Generation**: sample or pick a token (temperature, top-p), append it, and repeat. A **KV cache** stores past keys/values so each new token is cheap. This is why memory, not compute, often limits long contexts, and why GQA and MLA exist.
6. **Learning**: cross-entropy loss on next-token (or masked-token) prediction, optimised by backpropagation with AdamW across thousands of GPUs/TPUs using data, tensor, pipeline and expert parallelism.
7. **Multimodality**: images/audio are converted by a vision/audio encoder into embeddings that are fed in alongside text tokens (adapter or natively multimodal training).

## 3. Generic training pipeline

1. **Pre-training**: trillions of tokens of web, books, code and maths. Scaling-law guidance (Chinchilla) balances parameters and tokens; modern models heavily over-train small models for cheaper inference.
2. **Continued/long-context training**: extend the window (e.g. 8k → 128k) late in training.
3. **Supervised fine-tuning (SFT)** on instruction/response pairs.
4. **Preference optimisation**: RLHF (reward model + PPO; InstructGPT), DPO (direct, no reward model), or RLAIF/Constitutional AI (AI-generated feedback against written principles).
5. **Reinforcement learning with verifiable rewards (RLVR)**: used for reasoning models (e.g. DeepSeek-R1's GRPO) where answers to maths/code can be checked automatically.
6. **Distillation**: a large teacher's outputs train small students.

## 4. Model profiles

Notation: *total / active* parameters for MoE models.

### 4.1 Foundational models (historical reference points)

**BERT** (Google, Oct 2018). Encoder-only Transformer (110M/340M). Pre-trained with masked-language modelling and next-sentence prediction, then fine-tuned per task. Text understanding only, no generation; 512-token context; English (mBERT multilingual). Open weights (Apache 2.0). Still used widely for embeddings and classification; demonstrates why bidirectionality helps understanding but prevents natural generation.

**T5** (Google, Oct 2019). Encoder-decoder; frames every NLP task as text-to-text; span-corruption pre-training on C4. 60M–11B. Open weights (Apache 2.0). Basis of mT5 and Flan-T5.

**GPT-3** (OpenAI, May 2020). Decoder-only dense, 175B, 2,048-token context. Showed few-shot in-context learning emerges at scale. Proprietary, API only. Its successors (InstructGPT → ChatGPT) added SFT + RLHF.

### 4.2 Frontier proprietary models

**GPT-4 / GPT-4o / o-series** (OpenAI, 2023–). GPT-4 technical report discloses no architecture or size (widely rumoured, but unconfirmed, to be MoE). Pre-trained to predict next tokens, then RLHF. GPT-4o is natively multimodal (text, image, audio). The o-series (o1, o3) uses large-scale RL to produce long chains of thought ("test-time compute"). Strong in coding, maths, and 50+ languages; context up to ~128k–1M depending on version. Proprietary; API and ChatGPT only.

**Gemini 1.5 / 2.x / 2.5** (Google DeepMind, Dec 2023–). Natively multimodal (text, image, audio, video); Gemini 1.5 Pro is a **sparse MoE Transformer** with a **1M-token** (research: 10M) context, reporting near-perfect needle-in-haystack retrieval. Trained on TPUs; SFT + RLHF; 2.5 adds "thinking" reasoning. Proprietary; API (AI Studio/Vertex). Open sibling: **Gemma** (2B–27B, decoder-only, open weights).

**Claude** (Anthropic, Mar 2023–). Decoder-only Transformer; architecture undisclosed. Distinctive training: **Constitutional AI** (RLAIF with written principles) plus RLHF; recent models add extended-thinking, tool use, and large contexts (200k–1M tokens). Strong at coding and agentic work. Proprietary; API and cloud partners.

### 4.3 Open-weight Western models

**Llama 3 / 3.1** (Meta, Apr–Jul 2024). Dense decoder-only Transformer (8B, 70B, 405B) with GQA, RoPE, SwiGLU; 128k vocabulary; context 8k → 128k. Pre-trained on ~15T tokens; post-training with SFT, rejection sampling and DPO over multiple rounds; synthetic data and tool use. Multimodal via compositional adapters (paper). 8 languages officially. Open weights under Llama Community Licence (not OSI open source; usage restrictions). 405B needs multi-GPU nodes (≈800 GB at FP16, ≈400 GB at FP8); 8B runs on a laptop GPU quantised.

**Mixtral 8x7B** (Mistral AI, Dec 2023/Jan 2024). Decoder-only **sparse MoE**: 8 experts per layer, router picks top-2 per token → **46.7B total / 12.9B active**; 32k context; strong multilingual, code and maths for its active size. Apache 2.0. Shows MoE gives large-model quality at small-model inference FLOPs, but all weights must still sit in memory.

**gpt-oss-120b / 20b** (OpenAI, Aug 2025). OpenAI's first open-weight LLMs since GPT-2: MoE decoder-only (≈117B/5.1B active and ≈21B/3.6B active), MXFP4 quantised so 120b fits on one 80 GB GPU; reasoning with adjustable effort, tool use; 128k context. Apache 2.0.

**Phi-4** (Microsoft, Dec 2024). 14B dense decoder-only "small language model" trained heavily on curated and synthetic data, showing data quality can beat scale on reasoning benchmarks. MIT licence.

**OLMo 2** (Allen Institute for AI, Nov 2024–). Dense decoder-only (7B, 13B, 32B). **Fully open**: weights, training data (Dolma/OLMo-Mix), code, logs and checkpoints (Apache 2.0). Valuable for research on training dynamics; trails frontier models in raw performance.

### 4.4 Chinese open-weight models

**DeepSeek-V3** (DeepSeek, Dec 2024). **Fine-grained MoE: 671B total / 37B active**, with **Multi-head Latent Attention (MLA)** (compresses KV cache), **DeepSeekMoE** (shared plus routed experts, auxiliary-loss-free load balancing), and **Multi-Token Prediction** objective; 128k context. Pre-trained on 14.8T tokens using **FP8 mixed-precision**, reported at ~2.79M H800 GPU-hours, notably cheap. MIT-style licence for code, model licence permits commercial use.

**DeepSeek-R1** (Jan 2025). Built on V3-Base. **R1-Zero** trained with pure RL (GRPO, rule-based accuracy/format rewards), showing reasoning behaviours (self-verification, long chains of thought) emerge without SFT; R1 adds a cold-start SFT stage plus RL and rejection-sampling SFT. Distilled into Qwen/Llama 1.5B–70B students. MIT licence.

**Qwen2.5 / Qwen3** (Alibaba Cloud, 2024–25). Qwen3 offers dense (0.6B–32B) and MoE (30B-A3B, **235B-A22B**) decoder-only models, pre-trained on ~36T tokens in **119 languages**, with a unified "thinking / non-thinking" mode and thinking-budget control; up to 128k context. Strong code and maths. Mostly Apache 2.0. Also Qwen-VL / Qwen-Omni for multimodal.

**Kimi K2** (Moonshot AI, Jul 2025). MoE, **1T total / 32B active**, built for agentic tool use; trained with the **MuonClip** optimiser (stability at scale) and a large synthetic agentic-data pipeline; 128k context. Modified-MIT licence.

**GLM-4 / GLM-4.5** (Zhipu AI / Tsinghua). Decoder-only (GLM family originated from an autoregressive-blank-infilling objective); GLM-4.5 is MoE (≈355B/32B active) with hybrid reasoning modes. Open weights (MIT).

**Yi** (01.AI, 2023–). Llama-style dense decoder-only (6B–34B), bilingual EN/ZH, up to 200k context; Apache 2.0.

### 4.5 Alternative / hybrid architectures

**Mamba** (Gu & Dao, Dec 2023). Selective state-space model replacing attention. Linear-time sequence processing, constant-size state at inference, ~5× throughput versus Transformers in the paper. Weaker at exact recall/copying from long context.

**Jamba** (AI21 Labs, Israel, Mar 2024). **Hybrid Transformer + Mamba + MoE**: 52B total / 12B active, **256k context**, fits on a single 80 GB GPU; Apache 2.0. Jamba 1.5 scales up to 398B total / 94B active. Shows how mixing layer types keeps attention's recall while cutting KV-cache memory.

**Falcon** (Technology Innovation Institute, UAE, 2023–). Falcon-40B/180B dense decoder-only trained on RefinedWeb; **Falcon Mamba 7B** is a pure-SSM model competitive with Transformers of its size (TII Falcon licence, Apache-derived).

**RWKV** (open-source community, Bo Peng, 2023). RNN-style linear-attention architecture that trains in parallel like a Transformer but infers like an RNN (constant memory); up to 14B; Apache 2.0.

### 4.6 Multilingual, regional and community models

**BLOOM** (BigScience, 2022). 176B dense decoder-only built by ~1,000 volunteer researchers; trained on ROOTS corpus covering **46 natural and 13 programming languages**, with African and Indic languages included deliberately; Responsible AI Licence (open weights with use restrictions).

**Aya 101 / Aya Expanse** (Cohere For AI, 2024). Aya 101 is a 13B **encoder-decoder** (mT5-based) instruction-tuned in **101 languages** using a community-built dataset from ~3,000 collaborators in 119 countries; Apache 2.0. Aya Expanse (decoder-only, 8B/32B, 23 languages) uses multilingual preference training and model merging; non-commercial licence.

**Jais** (G42/MBZUAI/Cerebras, UAE, 2023–). Arabic-English bilingual decoder-only (13B–70B), custom Arabic-aware tokeniser, ALiBi positional encoding; trained on Cerebras hardware. Shows value of language-specific data and tokenisers for under-served languages.

**Other regional efforts** worth citing: SEA-LION (AI Singapore, South-East Asian languages), Swallow (Japan, Llama continued-pretraining on Japanese), EuroLLM (EU), Sarvam (India, Indic languages).

## 5. Comparative table

| Model | Developer (country) | Released | Architecture | Params (total / active) | Context | Modalities | Key training features | Licence / access |
|---|---|---|---|---|---|---|---|---|
| BERT | Google (US) | 2018 | Encoder-only | 110M / 340M | 512 | Text | Masked LM, NSP | Open (Apache 2.0) |
| T5 | Google (US) | 2019 | Encoder-decoder | 60M–11B | 512 | Text | Span corruption, text-to-text | Open (Apache 2.0) |
| GPT-3 | OpenAI (US) | 2020 | Decoder-only, dense | 175B | 2k | Text | Few-shot scaling | Proprietary, API |
| GPT-4 / 4o / o-series | OpenAI (US) | 2023– | Undisclosed (Transformer) | Undisclosed | ~128k+ | Text, image, audio | SFT, RLHF, large-scale RL reasoning | Proprietary, API |
| Gemini 1.5/2.5 | Google DeepMind (UK/US) | 2023– | Sparse MoE Transformer, native multimodal | Undisclosed | 1M–10M | Text, image, audio, video | Multimodal pre-training, RLHF, thinking | Proprietary, API |
| Claude | Anthropic (US) | 2023– | Decoder-only (details undisclosed) | Undisclosed | 200k–1M | Text, image | Constitutional AI + RLHF | Proprietary, API |
| Llama 3.1 | Meta (US) | 2024 | Dense decoder-only, GQA | 8B / 70B / 405B | 128k | Text (+image adapters) | 15T tokens, SFT+DPO | Open weights (community licence) |
| Mixtral 8x7B | Mistral AI (France) | 2023–24 | Sparse MoE, top-2 of 8 | 46.7B / 12.9B | 32k | Text | Router-trained experts | Open (Apache 2.0) |
| gpt-oss-120b | OpenAI (US) | 2025 | MoE decoder-only | ~117B / 5.1B | 128k | Text | RL reasoning, MXFP4 | Open (Apache 2.0) |
| Phi-4 | Microsoft (US) | 2024 | Dense decoder-only | 14B | 16k | Text | Synthetic/curated data | Open (MIT) |
| OLMo 2 | AI2 (US) | 2024 | Dense decoder-only | 7B–32B | 4k–8k | Text | Fully open data+code | Fully open (Apache 2.0) |
| DeepSeek-V3 | DeepSeek (China) | 2024 | MoE + MLA + MTP | 671B / 37B | 128k | Text | FP8 training, 14.8T tokens | Open weights (permissive) |
| DeepSeek-R1 | DeepSeek (China) | 2025 | Same as V3 | 671B / 37B | 128k | Text | GRPO RL for reasoning | Open (MIT) |
| Qwen3 | Alibaba (China) | 2025 | Dense + MoE | 0.6B–32B; 235B / 22B | 32k–128k | Text (family has VL/Omni) | 36T tokens, 119 languages, hybrid thinking | Open (Apache 2.0) |
| Kimi K2 | Moonshot AI (China) | 2025 | MoE | 1T / 32B | 128k | Text | MuonClip, agentic data | Open (modified MIT) |
| GLM-4.5 | Zhipu AI (China) | 2025 | MoE | ~355B / 32B | 128k | Text | Hybrid reasoning | Open (MIT) |
| Yi | 01.AI (China) | 2023 | Dense decoder-only | 6B–34B | 4k–200k | Text | EN/ZH bilingual | Open (Apache 2.0) |
| Mamba | Gu & Dao (CMU/Princeton) | 2023 | Selective SSM | up to 2.8B | Unbounded in theory | Text | Linear-time recurrence | Open |
| Jamba | AI21 Labs (Israel) | 2024 | Hybrid Transformer-Mamba-MoE | 52B / 12B | 256k | Text | Hybrid layers | Open (Apache 2.0) |
| Falcon 180B / Mamba | TII (UAE) | 2023–24 | Dense / pure SSM | 180B / 7B | 2k / long | Text | RefinedWeb | Open (TII licence) |
| RWKV | Community (Peng et al.) | 2023 | RNN-style linear attention | up to 14B | Unbounded | Text | Parallel train, RNN inference | Open (Apache 2.0) |
| BLOOM | BigScience (international) | 2022 | Dense decoder-only | 176B | 2k | Text, code | 46 languages, ROOTS | Open (RAIL) |
| Aya 101 | Cohere For AI (Canada/global) | 2024 | Encoder-decoder (mT5) | 13B | 1k | Text | 101 languages, community data | Open (Apache 2.0) |
| Jais | G42/MBZUAI (UAE) | 2023– | Dense decoder-only, ALiBi | 13B–70B | 2k–8k | Text | Arabic-centric data | Open weights |

Figures are approximate and drawn from the papers/model cards. Check version-specific numbers (context lengths especially vary by release).

## 6. Comparative analysis

### 6.1 How architecture influences capability

- **Encoder-only vs decoder-only.** BERT-style bidirectional attention gives better representations for classification and retrieval per parameter, but cannot generate. Decoder-only scaling plus in-context learning won out for general-purpose assistants.
- **Dense vs MoE.** Dense models (Llama 3.1 405B) use every parameter on every token: simple, predictable, but costly. MoE (Mixtral, DeepSeek-V3, Qwen3-235B, Kimi K2, gpt-oss) gives knowledge capacity of a huge model with the per-token compute of a small one. Trade-offs: all expert weights must be in memory, routing/load-balancing is hard to train, and batched serving is more complex. DeepSeek-V3's 37B active of 671B illustrates the extreme end.
- **Attention variants vs KV cache.** Long context is bounded by KV-cache memory. GQA (Llama, Qwen) and MLA (DeepSeek) shrink it; SSM layers (Mamba, Jamba) remove most of it. Pure SSMs are fast but weaker at exact retrieval, hence hybrids.
- **Training recipe often matters more than architecture.** DeepSeek-R1's reasoning came from RL on verifiable rewards, not from a different network. Phi-4 beats larger models on some reasoning tasks through data curation. Claude's character comes substantially from Constitutional AI.
- **Tokeniser and data drive language coverage.** Jais, Aya, BLOOM and Qwen3 show that deliberate multilingual data/tokeniser design, not size, determines performance in non-English languages.
- **Multimodality.** Native multimodal training (Gemini, GPT-4o) integrates modalities in one model; adapter approaches (Llama 3 vision, Qwen-VL) are cheaper to build onto existing LLMs.

### 6.2 Strengths and limitations

| Group | Strengths | Limitations |
|---|---|---|
| Proprietary frontier (GPT, Gemini, Claude) | Best overall capability, multimodality, huge context, tooling | Closed; cost per token; data leaves your control; no reproducibility |
| Large open dense (Llama 405B) | Strong, well-documented, fine-tunable | Very high serving cost; licence limits |
| Open MoE (DeepSeek, Qwen3, Kimi, Mixtral, gpt-oss) | Frontier-class at lower inference FLOPs; permissive licences | Big memory footprint; complex deployment |
| Small models (Phi-4, Gemma, Qwen3-4B, Llama 8B) | Run locally/on edge; cheap; privacy | Weaker knowledge and long-horizon reasoning |
| SSM/hybrid (Mamba, Jamba, RWKV, Falcon Mamba) | Linear-time, low memory, long context | Less mature tooling; recall weaknesses in pure SSM; fewer large models |
| Regional/multilingual (Jais, Aya, BLOOM, SEA-LION) | Better coverage for under-served languages and culture | Usually smaller/older; lower general reasoning |
| Fully open (OLMo, BLOOM) | Transparent data and training; reproducible science | Trail frontier models on benchmarks |

### 6.3 Computational requirements (rules of thumb)

- Weights memory ≈ parameters × bytes per parameter (FP16 = 2 B, FP8/INT8 = 1 B, 4-bit ≈ 0.5 B). A 70B model needs ~140 GB in FP16 (2×80 GB GPUs) or ~35–40 GB at 4-bit.
- MoE memory scales with **total** params but compute/latency with **active** params. Mixtral needs ~90 GB (FP16) yet runs like a ~13B model.
- Training compute ≈ 6 × parameters × tokens FLOPs (active params for MoE). Llama 3 405B used ~3.8×10²⁵ FLOPs on up to 16k H100s; DeepSeek-V3 reported ~2.8M H800 hours.
- Long context adds KV-cache memory linear in length; MLA/GQA/SSM mitigate this.

### 6.4 Practical applications

- **Chat/assistants, agents, coding, analysis:** frontier proprietary (Claude, GPT, Gemini) or open MoE (DeepSeek, Qwen3, Kimi K2).
- **Reasoning-heavy maths/code:** o-series, DeepSeek-R1, Qwen3 thinking, Gemini 2.5, Claude extended thinking.
- **On-device/private/regulated data:** Phi-4, Llama 8B, Qwen3 small, gpt-oss-20b.
- **Embeddings, classification, search:** encoder models (BERT descendants).
- **Very long documents or video:** Gemini (1M+), Jamba (256k).
- **Under-served languages:** Aya, Jais, BLOOM, SEA-LION, Qwen3.
- **Research and reproducibility:** OLMo, BLOOM, Pythia.

## 7. Trends

1. Convergence on decoder-only Transformers with MoE at the frontier.
2. Efficiency innovations (MLA, FP8/FP4 training, MTP, quantisation) are cutting cost; open Chinese labs lead many of these.
3. Shift from scaling pre-training alone to RL-based reasoning and test-time compute.
4. Open-weight models now trail proprietary frontier models by a small margin.
5. Hybrid SSM-attention designs are the leading challenger to pure Transformers.
6. Growing regional sovereign models (UAE, India, Singapore, EU, Japan).

## 8. Limitations of this study

Benchmark numbers are omitted deliberately: they vary by prompt, version and contamination. Compare using independent evaluations (LMArena, HELM, Open LLM Leaderboard, Artificial Analysis). Proprietary-model details are limited to what the vendors disclose.

## 9. References (primary sources)

- Vaswani et al. 2017, *Attention Is All You Need*. arXiv:1706.03762
- Devlin et al. 2018, *BERT*. arXiv:1810.04805
- Raffel et al. 2019, *T5*. arXiv:1910.10683
- Brown et al. 2020, *GPT-3*. arXiv:2005.14165
- Fedus et al. 2021, *Switch Transformer*. arXiv:2101.03961
- Su et al. 2021, *RoFormer / RoPE*. arXiv:2104.09864
- Ouyang et al. 2022, *InstructGPT*. arXiv:2203.02155
- Hoffmann et al. 2022, *Chinchilla*. arXiv:2203.15556
- Bai et al. 2022, *Constitutional AI*. arXiv:2212.08073
- BigScience 2022, *BLOOM*. arXiv:2211.05100
- Ainslie et al. 2023, *GQA*. arXiv:2305.13245
- Rafailov et al. 2023, *DPO*. arXiv:2305.18290
- Peng et al. 2023, *RWKV*. arXiv:2305.13048
- Sengupta et al. 2023, *Jais*. arXiv:2308.16149
- OpenAI 2023, *GPT-4 Technical Report*. arXiv:2303.08774
- Gu & Dao 2023, *Mamba*. arXiv:2312.00752
- Jiang et al. 2024, *Mixtral of Experts*. arXiv:2401.04088
- Üstün et al. 2024, *Aya Model*. arXiv:2402.07827
- Gemini Team 2024, *Gemini 1.5*. arXiv:2403.05530
- Lieber et al. 2024, *Jamba*. arXiv:2403.19887
- Dubey et al. 2024, *The Llama 3 Herd of Models*. arXiv:2407.21783
- Zuo et al. 2024, *Falcon Mamba*. arXiv:2410.05355
- DeepSeek-AI 2024, *DeepSeek-V3*. arXiv:2412.19437
- Abdin et al. 2024, *Phi-4*. arXiv:2412.08905
- OLMo Team 2024, *2 OLMo 2 Furious*. arXiv:2501.00656
- DeepSeek-AI 2025, *DeepSeek-R1*. arXiv:2501.12948
- Yang et al. 2025, *Qwen3 Technical Report*. arXiv:2505.09388
- Kimi Team 2025, *Kimi K2*. arXiv:2507.20534
- OpenAI 2025, *gpt-oss model card*. arXiv:2508.10925
- Vendor docs: ai.google.dev, docs.anthropic.com, platform.openai.com, huggingface.co model cards.
