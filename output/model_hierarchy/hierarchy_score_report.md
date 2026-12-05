# Model Hierarchy & Monotonic Scoring Diagnostic Report

- **Total Evaluated Models**: 735 (Catalog Total: 777)
- **Series Hierarchy Grids**: 100
- **Benchmarks Mapped**: 38
- **Primary Scoring Method**: Zero-Leakage Monotone Benchmark Mapping (`src/mapping.py`, ZERO Dykstra label-clamping)
- **Strict Curve Monotonicity**: `True` (min slope `0.0500` >= `0.05`)
- **Total Constraints Evaluated**: 3162
- **Pure-Mapping Concordance**: 3109 / 3162 (98.32%)
- **Residual Genuine Inversions**: 53
- **LOVO Held-Out Generalization**: 98.59% across 2698 held-out pairs (R0_raw=86.51%, R0_LOO=92.96%, R1=98.30%)
- **Optional Post-Projection Reference (Dykstra, NOT used in primary scores)**: 3162 / 3162 (100.00%, 0 violations, converged in 12 epochs)

## Constraint Distribution & Pure-Mapping Concordance by Rule
1. **Rule 1 (Tier Ordering within same series & version)**: 587/608 (96.55%)
2. **Rule 2 (Version Ordering within same series & tier)**: 2069/2097 (98.66%)
3. **Rule 3 (Thinking Level Ordering within same model)**: 407/408 (99.75%)
4. **Rule 4 (Date Snapshot Ordering within same model stem)**: 46/49 (93.88%)

## Multi-Round Mapping Progression (Pure Benchmark Scores)

| Round | Method | Satisfied / Total | Concordance | Inversions | Rule 1 | Rule 2 | Rule 3 | Rule 4 |
|---|---|---|---|---|---|---|---|---|
| `round_0a` | Raw Min-Max Mean | 2700/3162 | **85.39%** | 462 | 90.1% | 84.3% | 86.8% | 63.3% |
| `round_0b` | LOO Linear Calibration | 2911/3162 | **92.06%** | 251 | 93.4% | 92.4% | 92.2% | 61.2% |
| `round_1` | Stage-1 Unsupervised Monotone Calibration | 3095/3162 | **97.88%** | 67 | 95.1% | 98.7% | 98.8% | 89.8% |
| `round_2` | Regularized Benchmark Weight Optimization | 3101/3162 | **98.07%** | 61 | 95.2% | 98.8% | 99.3% | 91.8% |
| `round_3` | Joint Monotone Curve + Weight Optimization | 3107/3162 | **98.26%** | 55 | 96.1% | 98.7% | 99.8% | 93.9% |
| `round_4a` | Pseudo-Huber IRLS Robust Aggregation | 3098/3162 | **97.98%** | 64 | 95.1% | 98.6% | 99.8% | 91.8% |
| `round_4b` | Huber/IRLS + Margin-Annealed Refinement | 3109/3162 | **98.32%** | 53 | 96.5% | 98.7% | 99.8% | 93.9% |

## Leave-One-Vendor-Out (LOVO) Cross-Validation

| Held-Out Vendor | Models | Held-Out Constraints | R0 Raw | R0 LOO | R1 Unsup | R4 Held-Out | vs R0 LOO |
|---|---|---|---|---|---|---|---|
| OpenAI | 113 | 948 | 89.03% | 95.25% | 98.95% | **99.37%** | +4.11% |
| Google | 74 | 482 | 86.72% | 92.53% | 98.96% | **98.96%** | +6.43% |
| Anthropic | 65 | 410 | 90.73% | 96.59% | 99.27% | **99.02%** | +2.44% |
| Alibaba | 88 | 459 | 87.80% | 91.72% | 96.51% | **97.39%** | +5.66% |
| DeepSeek | 36 | 143 | 72.03% | 79.02% | 97.20% | **97.20%** | +18.18% |
| Meta | 27 | 46 | 84.78% | 91.30% | 95.65% | **95.65%** | +4.35% |
| SpaceXAI | 27 | 146 | 72.60% | 87.67% | 96.58% | **97.26%** | +9.59% |
| Z AI | 24 | 64 | 76.56% | 92.19% | 98.44% | **98.44%** | +6.25% |
| **TOTAL LOVO** | — | **2698** | **86.51%** | **92.96%** | **98.30%** | **98.59%** | **+5.63%** |

## Flagship Ordering Chains

- **[PASS]** GPT-6.2 Astra (max) (0.9714) > GPT-6 Astra (max) (0.8762) > GPT-6 Astra (xhigh) (0.8456) > GPT-6 Astra (high) (0.8313) > GPT-6 Astra (medium) (0.8148)
- **[PASS]** GPT-6.2 Sol (max) (0.9374) > GPT-6.1 Sol (max) (0.8936) > GPT-6 Sol (max) (0.8114) > GPT-5.6 Sol (max) (0.7526)
- **[PASS]** GPT-6.2 Astra (max) (0.9714) > GPT-6.2 Sol (max) (0.9374)
- **[PASS]** Gemini 4 Neon (xhigh) (0.9628) > Gemini 4 Neon (high) (0.9540) > Gemini 4 Neon (medium) (0.9256)
- **[PASS]** Gemini 4 Carbon (high) (0.9456) > Gemini 4 Carbon (medium) (0.9272) > Gemini 4 Carbon (low) (0.8928)
- **[PASS]** Gemini 4 Carbon (high) (0.9456) > Gemini 4 Argon (high) (0.8462)
- **[PASS]** Claude Fable 5.2 (max) (1.0000) > Claude Fable 5.1 (max) (0.8521) > Claude Fable 5 (0.7378)
- **[PASS]** Claude Opus 5.5 (max) (0.9206) > Claude Opus 5.5 (xhigh) (0.9004) > Claude Opus 5.5 (high) (0.8651) > Claude Opus 5.5 (medium) (0.8362)
- **[PASS]** Grok 4.3 (high) (0.4932) > Grok 4.3 (medium) (0.4872)
- **[PASS]** MiniMax-M2.7 (0.4720) > MiniMax-M2.5 (0.4337)

## Top 30 Models by Pure Benchmark-Mapped Score

| Rank | Model | Creator | Thinking | Final Score (100) | Raw Avg | Mode |
|---|---|---|---|---|---|---|
| 1 | `Claude Fable 5.2 (max)` | Anthropic | max | **100.00** | 0.9319 | PURE-MAP |
| 2 | `GPT-6.2 Astra (max)` | OpenAI | max | **97.14** | 0.8895 | PURE-MAP |
| 3 | `Claude Fable 5.2 (xhigh)` | Anthropic | xhigh | **96.53** | 0.8950 | PURE-MAP |
| 4 | `Gemini 4 Neon (xhigh)` | Google | xhigh | **96.28** | 0.8705 | PURE-MAP |
| 5 | `GPT-6.2 Astra (xhigh)` | OpenAI | xhigh | **96.22** | 0.8598 | PURE-MAP |
| 6 | `Gemini 4 Neon (high)` | Google | high | **95.40** | 0.8713 | PURE-MAP |
| 7 | `GPT-6.2 Astra (high)` | OpenAI | high | **95.11** | 0.8457 | PURE-MAP |
| 8 | `Claude Fable 5.2 (high)` | Anthropic | high | **94.88** | 0.8840 | PURE-MAP |
| 9 | `Gemini 4 Carbon (high)` | Google | high | **94.56** | 0.8590 | PURE-MAP |
| 10 | `GPT-6.2 Sol (max)` | OpenAI | max | **93.74** | 0.8359 | PURE-MAP |
| 11 | `Gemini 4 Carbon (medium)` | Google | medium | **92.72** | 0.8505 | PURE-MAP |
| 12 | `Gemini 4 Neon (medium)` | Google | medium | **92.56** | 0.8343 | PURE-MAP |
| 13 | `Claude Opus 5.5 (max)` | Anthropic | max | **92.06** | 0.8529 | PURE-MAP |
| 14 | `GPT-6.2 Astra (medium)` | OpenAI | medium | **91.85** | 0.8042 | PURE-MAP |
| 15 | `GPT-6.2 Sol (xhigh)` | OpenAI | xhigh | **91.76** | 0.7889 | PURE-MAP |
| 16 | `Gemini 4 Hydrogen (xhigh)` | Google | xhigh | **91.41** | 0.8053 | PURE-MAP |
| 17 | `Claude Fable 5.2 (medium)` | Anthropic | medium | **91.18** | 0.8523 | PURE-MAP |
| 18 | `GPT-6.2 Sol (high)` | OpenAI | high | **91.07** | 0.7760 | PURE-MAP |
| 19 | `Claude Opus 5.5 (xhigh)` | Anthropic | xhigh | **90.04** | 0.8422 | PURE-MAP |
| 20 | `GPT-6.2 Sol (medium)` | OpenAI | medium | **89.56** | 0.7515 | PURE-MAP |
| 21 | `Claude Sonnet 5.5 (max)` | Anthropic | max | **89.38** | 0.8363 | PURE-MAP |
| 22 | `GPT-6.1 Sol (max)` | OpenAI | max | **89.36** | 0.8331 | PURE-MAP |
| 23 | `Gemini 4 Carbon (low)` | Google | low | **89.28** | 0.7867 | PURE-MAP |
| 24 | `Claude Fable 5.2 (low)` | Anthropic | low | **89.21** | 0.8309 | PURE-MAP |
| 25 | `Gemini 4 Hydrogen (high)` | Google | high | **89.13** | 0.7899 | PURE-MAP |
| 26 | `GPT-6 Astra (max)` | OpenAI | max | **87.62** | 0.8523 | PURE-MAP |
| 27 | `Claude Opus 5.5 (high)` | Anthropic | high | **86.51** | 0.7911 | PURE-MAP |
| 28 | `GPT-6.1 Sol (xhigh)` | OpenAI | xhigh | **86.35** | 0.8124 | PURE-MAP |
| 29 | `Gemini 4 Neon (low)` | Google | low | **86.17** | 0.7388 | PURE-MAP |
| 30 | `GPT-6.2 Astra (low)` | OpenAI | low | **86.10** | 0.7199 | PURE-MAP |

## Top Genuine Residual Data Inversions

| Higher Model | Lower Model | Score Higher | Score Lower | Diff | Reason |
|---|---|---|---|---|---|
| `Mistral Small 4 (non-reasoning)` | `Mistral Small 3.1` | 0.1582 | 0.2212 | -0.0630 | Rule 2: Series [Mistral - Mistral] tier [Tier 3 (Small / 7B)] Mistral v4 > Mistral v3.1 [matching thinking non-reasoning] |
| `GLM-5.2 (non-reasoning)` | `GLM-5.1 (non-reasoning)` | 0.3578 | 0.4181 | -0.0603 | Rule 2: Series [Z_AI - GLM] tier [Tier 1 (Flagship / Pro)] GLM-5.2 > GLM-5.1 [matching thinking non-reasoning] |
| `Mistral Small 3.2` | `Mistral Small 3.1` | 0.1674 | 0.2212 | -0.0538 | Rule 2: Series [Mistral - Mistral] tier [Tier 3 (Small / 7B)] Mistral v3.2 > Mistral v3.1 [matching thinking standard] |
| `Muse Spark 1.1 (xhigh)` | `Muse Spark Open (xhigh)` | 0.5950 | 0.6475 | -0.0525 | Rule 2: Series [Meta - Muse] tier [Tier 2 (Spark)] Muse 1.1 > Muse 1.0 [matching thinking xhigh] |
| `DeepSeek V4 Pro (max)` | `DeepSeek V4 Flash 0731 (max)` | 0.5712 | 0.6149 | -0.0437 | Rule 1: Series [DeepSeek - DeepSeek-V] version [DeepSeek V4] Tier 1 (Pro / Full) > Tier 2 (Flash) [matching thinking max] |
| `Ling-3.2-air` | `Ling 3.1 Flash 1019` | 0.6595 | 0.7009 | -0.0414 | Rule 2: Series [InclusionAI - Ling] tier [Tier 3 (Flash)] 2025-01 > Ling 3.1 [matching thinking reasoning] |
| `Mixtral 8x7B` | `Mistral Small (Sep)` | 0.0377 | 0.0775 | -0.0398 | Rule 1: Series [Mistral - Mistral] version [Mistral v1] Tier 2 (Medium) > Tier 3 (Small / 7B) [matching thinking standard] |
| `Gemini 2.5 Flash (Apr) (non-reasoning)` | `Gemini 2.5 Flash-Lite (Sep) (non-reasoning)` | 0.1943 | 0.2307 | -0.0364 | Rule 1: Series [Google - Gemini] version [Gemini 2.5] Tier 3 (Flash) > Tier 4 (Flash-Lite / Nano) [matching thinking non-reasoning] |
| `Claude 4 Opus (non-reasoning)` | `Claude 4 Sonnet (non-reasoning)` | 0.2277 | 0.2596 | -0.0319 | Rule 1: Series [Anthropic - Claude] version [Claude 4] Tier 2 (Opus) > Tier 3 (Sonnet) [matching thinking non-reasoning] |
| `DeepSeek V3.2 Exp` | `DeepSeek V3.1 Terminus` | 0.3491 | 0.3805 | -0.0313 | Rule 2: Series [DeepSeek - DeepSeek-V] tier [Tier 1 (Pro / Full)] DeepSeek V3.2 > DeepSeek V3.1 Terminus [matching thinking reasoning] |
| `Nemotron 3 Nano (non-reasoning)` | `NVIDIA Nemotron Nano 9B V2 (non-reasoning)` | 0.1395 | 0.1672 | -0.0277 | Rule 2: Series [NVIDIA - Nemotron] tier [Tier 3 (Nano 9B / 3 Nano / Lightning)] Nemotron 3 > Nemotron 2 [matching thinking non-reasoning] |
| `DeepSeek V4 Pro (max)` | `DeepSeek V4 Flash Vision (max)` | 0.5712 | 0.5968 | -0.0256 | Rule 1: Series [DeepSeek - DeepSeek-V] version [DeepSeek V4] Tier 1 (Pro / Full) > Tier 2 (Flash) [matching thinking max] |
| `Qwen4 35B A3B (xhigh)` | `Qwen3.8 2.4T A95B` | 0.6397 | 0.6648 | -0.0251 | Rule 2: Series [Alibaba - Qwen] tier [Tier 2 (Plus / Ultra MoE)] 2026-12 > Qwen 3.8 [unmatched H:xhigh > L:reasoning] |
| `Mistral Medium` | `Mistral Small (Sep)` | 0.0573 | 0.0775 | -0.0201 | Rule 1: Series [Mistral - Mistral] version [Mistral v1] Tier 2 (Medium) > Tier 3 (Small / 7B) [matching thinking standard] |
| `Qwen3 30B` | `Qwen3 14B` | 0.1862 | 0.2047 | -0.0185 | Rule 1: Series [Alibaba - Qwen] version [Qwen 3] Tier 5 (MoE Mid: 35B-30B A3B) > Tier 6 (Small: 14B-4B) [matching thinking reasoning] |
| `DeepSeek R1 Distill Llama 70B` | `DeepSeek R1 Distill Qwen 14B` | 0.1092 | 0.1277 | -0.0184 | Rule 1: Series [DeepSeek - DeepSeek-R] version [DeepSeek R1] Tier 2 (Distill 70B / 32B) > Tier 3 (Distill 14B / 8B / 1.5B) [matching thinking reasoning] |
| `Nova 2.0 Omni (medium)` | `Nova 2.0 Lite (medium)` | 0.2850 | 0.3021 | -0.0171 | Rule 1: Series [Amazon - Nova] version [Nova 2.0] Tier 1 (Omni / Pro / Premier) > Tier 2 (Lite) [matching thinking medium] |
| `GPT-5.1 Codex (high)` | `GPT-5 Codex (high)` | 0.4363 | 0.4514 | -0.0150 | Rule 2: Series [OpenAI - GPT-Codex] tier [Tier 1 (Codex)] GPT-5.1 > GPT-5 [matching thinking high] |
| `Grok 4.3 (high)` | `Grok 4.20 0309 v2` | 0.4932 | 0.5078 | -0.0147 | Rule 2: Series [SpaceXAI - Grok] tier [Tier 1 (Full / Flagship)] Grok 4.3 > Grok 4.20 [matching thinking high] |
| `Qwen4 35B A3B (xhigh)` | `Qwen3.8-Flash-Next` | 0.6397 | 0.6540 | -0.0143 | Rule 2: Series [Alibaba - Qwen] tier [Tier 2 (Plus / Ultra MoE)] 2026-12 > Qwen 3.8 [unmatched H:xhigh > L:reasoning] |
| `Gemini 1.5 Pro (May)` | `Gemini 1.5 Flash (Sep)` | 0.0945 | 0.1079 | -0.0134 | Rule 1: Series [Google - Gemini] version [Gemini 1.5] Tier 2 (Pro) > Tier 3 (Flash) [matching thinking standard] |
| `Mixtral 8x7B` | `Mistral Small (Feb)` | 0.0377 | 0.0503 | -0.0126 | Rule 1: Series [Mistral - Mistral] version [Mistral v1] Tier 2 (Medium) > Tier 3 (Small / 7B) [matching thinking standard] |
| `Ling-3.2-air` | `Ling 3.1 Flash` | 0.6595 | 0.6710 | -0.0115 | Rule 2: Series [InclusionAI - Ling] tier [Tier 3 (Flash)] 2025-01 > Ling 3.1 [matching thinking reasoning] |
| `Qwen3 32B (non-reasoning)` | `Qwen2.5 72B` | 0.1276 | 0.1379 | -0.0104 | Rule 2: Series [Alibaba - Qwen] tier [Tier 3 (Dense Large: 110B-27B)] Qwen 3 > Qwen 2.5 [matching thinking non-reasoning] |
| `Gemini 2.5 Flash (Apr)` | `Gemini 2.5 Flash-Lite (Sep)` | 0.2629 | 0.2727 | -0.0098 | Rule 1: Series [Google - Gemini] version [Gemini 2.5] Tier 3 (Flash) > Tier 4 (Flash-Lite / Nano) [matching thinking reasoning] |
