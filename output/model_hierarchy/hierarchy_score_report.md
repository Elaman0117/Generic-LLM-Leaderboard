# Model Hierarchy & Monotonic Scoring Diagnostic Report

- **Total Evaluated Models**: 738 (Catalog Total: 780)
- **Series Hierarchy Grids**: 100
- **Benchmarks Mapped**: 38
- **Primary Scoring Method**: Zero-Leakage Monotone Benchmark Mapping (`src/mapping.py`, ZERO Dykstra label-clamping)
- **Strict Curve Monotonicity**: `True` (min slope `0.0500` >= `0.05`)
- **Total Constraints Evaluated**: 3174
- **Pure-Mapping Concordance**: 3118 / 3174 (98.24%)
- **Residual Genuine Inversions**: 56
- **LOVO Held-Out Generalization**: 98.45% across 2704 held-out pairs (R0_raw=86.54%, R0_LOO=92.94%, R1=98.26%)
- **Optional Post-Projection Reference (Dykstra, NOT used in primary scores)**: 3174 / 3174 (100.00%, 0 violations, converged in 12 epochs)

## Constraint Distribution & Pure-Mapping Concordance by Rule
1. **Rule 1 (Tier Ordering within same series & version)**: 588/610 (96.39%)
2. **Rule 2 (Version Ordering within same series & tier)**: 2075/2104 (98.62%)
3. **Rule 3 (Thinking Level Ordering within same model)**: 410/411 (99.76%)
4. **Rule 4 (Date Snapshot Ordering within same model stem)**: 45/49 (91.84%)

## Multi-Round Mapping Progression (Pure Benchmark Scores)

| Round | Method | Satisfied / Total | Concordance | Inversions | Rule 1 | Rule 2 | Rule 3 | Rule 4 |
|---|---|---|---|---|---|---|---|---|
| `round_0a` | Raw Min-Max Mean | 2710/3174 | **85.38%** | 464 | 90.2% | 84.2% | 86.9% | 63.3% |
| `round_0b` | LOO Linear Calibration | 2920/3174 | **92.00%** | 254 | 93.3% | 92.3% | 92.2% | 61.2% |
| `round_1` | Stage-1 Unsupervised Monotone Calibration | 3106/3174 | **97.86%** | 68 | 94.8% | 98.8% | 98.8% | 89.8% |
| `round_2` | Regularized Benchmark Weight Optimization | 3111/3174 | **98.02%** | 63 | 95.1% | 98.8% | 99.3% | 91.8% |
| `round_3` | Joint Monotone Curve + Weight Optimization | 3117/3174 | **98.20%** | 57 | 95.7% | 98.7% | 99.8% | 93.9% |
| `round_4a` | Pseudo-Huber IRLS Robust Aggregation | 3109/3174 | **97.95%** | 65 | 94.9% | 98.6% | 99.8% | 91.8% |
| `round_4b` | Huber/IRLS + Margin-Annealed Refinement | 3118/3174 | **98.24%** | 56 | 96.4% | 98.6% | 99.8% | 91.8% |

## Leave-One-Vendor-Out (LOVO) Cross-Validation

| Held-Out Vendor | Models | Held-Out Constraints | R0 Raw | R0 LOO | R1 Unsup | R4 Held-Out | vs R0 LOO |
|---|---|---|---|---|---|---|---|
| OpenAI | 113 | 948 | 89.03% | 95.25% | 99.05% | **99.26%** | +4.01% |
| Google | 74 | 482 | 86.72% | 92.53% | 98.96% | **98.96%** | +6.43% |
| Anthropic | 65 | 410 | 90.73% | 96.59% | 99.27% | **99.27%** | +2.68% |
| Alibaba | 88 | 459 | 87.80% | 91.72% | 96.51% | **97.17%** | +5.45% |
| DeepSeek | 36 | 143 | 72.03% | 79.02% | 97.20% | **97.20%** | +18.18% |
| Meta | 27 | 46 | 84.78% | 91.30% | 95.65% | **95.65%** | +4.35% |
| SpaceXAI | 27 | 146 | 72.60% | 87.67% | 96.58% | **96.58%** | +8.90% |
| Z AI | 26 | 70 | 78.57% | 91.43% | 95.71% | **95.71%** | +4.29% |
| **TOTAL LOVO** | — | **2704** | **86.54%** | **92.94%** | **98.26%** | **98.45%** | **+5.51%** |

## Flagship Ordering Chains

- **[PASS]** GPT-6.2 Astra (max) (0.9691) > GPT-6 Astra (max) (0.8767) > GPT-6 Astra (xhigh) (0.8458) > GPT-6 Astra (high) (0.8316) > GPT-6 Astra (medium) (0.8151)
- **[PASS]** GPT-6.2 Sol (max) (0.9353) > GPT-6.1 Sol (max) (0.8932) > GPT-6 Sol (max) (0.8097) > GPT-5.6 Sol (max) (0.7564)
- **[PASS]** GPT-6.2 Astra (max) (0.9691) > GPT-6.2 Sol (max) (0.9353)
- **[PASS]** Gemini 4 Neon (xhigh) (0.9601) > Gemini 4 Neon (high) (0.9510) > Gemini 4 Neon (medium) (0.9216)
- **[PASS]** Gemini 4 Carbon (high) (0.9403) > Gemini 4 Carbon (medium) (0.9205) > Gemini 4 Carbon (low) (0.8870)
- **[PASS]** Gemini 4 Carbon (high) (0.9403) > Gemini 4 Argon (high) (0.8460)
- **[PASS]** Claude Fable 5.2 (max) (1.0000) > Claude Fable 5.1 (max) (0.8521) > Claude Fable 5 (0.7423)
- **[PASS]** Claude Opus 5.5 (max) (0.9212) > Claude Opus 5.5 (xhigh) (0.8998) > Claude Opus 5.5 (high) (0.8633) > Claude Opus 5.5 (medium) (0.8349)
- **[PASS]** Grok 4.3 (high) (0.5056) > Grok 4.3 (medium) (0.4995)
- **[PASS]** MiniMax-M2.7 (0.4861) > MiniMax-M2.5 (0.4481)

## Top 30 Models by Pure Benchmark-Mapped Score

| Rank | Model | Creator | Thinking | Final Score (100) | Raw Avg | Mode |
|---|---|---|---|---|---|---|
| 1 | `Claude Fable 5.2 (max)` | Anthropic | max | **100.00** | 0.9319 | PURE-MAP |
| 2 | `GPT-6.2 Astra (max)` | OpenAI | max | **96.91** | 0.8895 | PURE-MAP |
| 3 | `Claude Fable 5.2 (xhigh)` | Anthropic | xhigh | **96.59** | 0.8950 | PURE-MAP |
| 4 | `GPT-6.2 Astra (xhigh)` | OpenAI | xhigh | **96.01** | 0.8598 | PURE-MAP |
| 5 | `Gemini 4 Neon (xhigh)` | Google | xhigh | **96.01** | 0.8705 | PURE-MAP |
| 6 | `Gemini 4 Neon (high)` | Google | high | **95.10** | 0.8713 | PURE-MAP |
| 7 | `Claude Fable 5.2 (high)` | Anthropic | high | **95.07** | 0.8840 | PURE-MAP |
| 8 | `GPT-6.2 Astra (high)` | OpenAI | high | **94.90** | 0.8457 | PURE-MAP |
| 9 | `Gemini 4 Carbon (high)` | Google | high | **94.03** | 0.8590 | PURE-MAP |
| 10 | `GPT-6.2 Sol (max)` | OpenAI | max | **93.53** | 0.8359 | PURE-MAP |
| 11 | `Gemini 4 Neon (medium)` | Google | medium | **92.16** | 0.8343 | PURE-MAP |
| 12 | `Claude Opus 5.5 (max)` | Anthropic | max | **92.12** | 0.8529 | PURE-MAP |
| 13 | `Gemini 4 Carbon (medium)` | Google | medium | **92.05** | 0.8505 | PURE-MAP |
| 14 | `GPT-6.2 Astra (medium)` | OpenAI | medium | **91.68** | 0.8042 | PURE-MAP |
| 15 | `GPT-6.2 Sol (xhigh)` | OpenAI | xhigh | **91.53** | 0.7889 | PURE-MAP |
| 16 | `Claude Fable 5.2 (medium)` | Anthropic | medium | **91.23** | 0.8523 | PURE-MAP |
| 17 | `Gemini 4 Hydrogen (xhigh)` | Google | xhigh | **90.92** | 0.8053 | PURE-MAP |
| 18 | `GPT-6.2 Sol (high)` | OpenAI | high | **90.83** | 0.7760 | PURE-MAP |
| 19 | `Claude Opus 5.5 (xhigh)` | Anthropic | xhigh | **89.98** | 0.8422 | PURE-MAP |
| 20 | `GPT-6.1 Sol (max)` | OpenAI | max | **89.32** | 0.8331 | PURE-MAP |
| 21 | `GPT-6.2 Sol (medium)` | OpenAI | medium | **89.29** | 0.7515 | PURE-MAP |
| 22 | `Claude Fable 5.2 (low)` | Anthropic | low | **89.18** | 0.8309 | PURE-MAP |
| 23 | `Claude Sonnet 5.5 (max)` | Anthropic | max | **89.18** | 0.8363 | PURE-MAP |
| 24 | `Gemini 4 Carbon (low)` | Google | low | **88.70** | 0.7867 | PURE-MAP |
| 25 | `Gemini 4 Hydrogen (high)` | Google | high | **88.61** | 0.7899 | PURE-MAP |
| 26 | `GPT-6 Astra (max)` | OpenAI | max | **87.67** | 0.8523 | PURE-MAP |
| 27 | `Claude Opus 5.5 (high)` | Anthropic | high | **86.33** | 0.7911 | PURE-MAP |
| 28 | `GPT-6.1 Sol (xhigh)` | OpenAI | xhigh | **86.20** | 0.8124 | PURE-MAP |
| 29 | `Muse Wonder Full (max)` | Meta | max | **85.71** | 0.8037 | PURE-MAP |
| 30 | `GPT-6.2 Astra (low)` | OpenAI | low | **85.67** | 0.7199 | PURE-MAP |

## Top Genuine Residual Data Inversions

| Higher Model | Lower Model | Score Higher | Score Lower | Diff | Reason |
|---|---|---|---|---|---|
| `GLM-5` | `GLM-5.4 (high)` | 0.5029 | 0.7350 | -0.2321 | Rule 1: Series [Z_AI - GLM] version [GLM-5] Tier 1 (Flagship / Pro) > Tier 2 (Turbo / Air) [matching thinking reasoning] |
| `GLM-5` | `GLM-5.4 (low)` | 0.5029 | 0.6790 | -0.1761 | Rule 1: Series [Z_AI - GLM] version [GLM-5] Tier 1 (Flagship / Pro) > Tier 2 (Turbo / Air) [unmatched L:low < H:reasoning] |
| `GLM-5.2 (non-reasoning)` | `GLM-5.1 (non-reasoning)` | 0.3643 | 0.4302 | -0.0659 | Rule 2: Series [Z_AI - GLM] tier [Tier 1 (Flagship / Pro)] GLM-5.2 > GLM-5.1 [matching thinking non-reasoning] |
| `Mistral Small 4 (non-reasoning)` | `Mistral Small 3.1` | 0.1610 | 0.2255 | -0.0644 | Rule 2: Series [Mistral - Mistral] tier [Tier 3 (Small / 7B)] Mistral v4 > Mistral v3.1 [matching thinking non-reasoning] |
| `Mistral Small 3.2` | `Mistral Small 3.1` | 0.1709 | 0.2255 | -0.0546 | Rule 2: Series [Mistral - Mistral] tier [Tier 3 (Small / 7B)] Mistral v3.2 > Mistral v3.1 [matching thinking standard] |
| `Muse Spark 1.1 (xhigh)` | `Muse Spark Open (xhigh)` | 0.5985 | 0.6493 | -0.0508 | Rule 2: Series [Meta - Muse] tier [Tier 2 (Spark)] Muse 1.1 > Muse 1.0 [matching thinking xhigh] |
| `Ling-3.2-air` | `Ling 3.1 Flash 1019` | 0.6562 | 0.6987 | -0.0424 | Rule 2: Series [InclusionAI - Ling] tier [Tier 3 (Flash)] 2025-01 > Ling 3.1 [matching thinking reasoning] |
| `Mixtral 8x7B` | `Mistral Small (Sep)` | 0.0385 | 0.0790 | -0.0405 | Rule 1: Series [Mistral - Mistral] version [Mistral v1] Tier 2 (Medium) > Tier 3 (Small / 7B) [matching thinking standard] |
| `DeepSeek V4 Pro (max)` | `DeepSeek V4 Flash 0731 (max)` | 0.5821 | 0.6202 | -0.0380 | Rule 1: Series [DeepSeek - DeepSeek-V] version [DeepSeek V4] Tier 1 (Pro / Full) > Tier 2 (Flash) [matching thinking max] |
| `Gemini 2.5 Flash (Apr) (non-reasoning)` | `Gemini 2.5 Flash-Lite (Sep) (non-reasoning)` | 0.1981 | 0.2353 | -0.0372 | Rule 1: Series [Google - Gemini] version [Gemini 2.5] Tier 3 (Flash) > Tier 4 (Flash-Lite / Nano) [matching thinking non-reasoning] |
| `Qwen4 35B A3B (xhigh)` | `Qwen3.8 2.4T A95B` | 0.6343 | 0.6684 | -0.0341 | Rule 2: Series [Alibaba - Qwen] tier [Tier 2 (Plus / Ultra MoE)] 2026-12 > Qwen 3.8 [unmatched H:xhigh > L:reasoning] |
| `Claude 4 Opus (non-reasoning)` | `Claude 4 Sonnet (non-reasoning)` | 0.2323 | 0.2650 | -0.0326 | Rule 1: Series [Anthropic - Claude] version [Claude 4] Tier 2 (Opus) > Tier 3 (Sonnet) [matching thinking non-reasoning] |
| `DeepSeek V3.2 Exp` | `DeepSeek V3.1 Terminus` | 0.3584 | 0.3882 | -0.0298 | Rule 2: Series [DeepSeek - DeepSeek-V] tier [Tier 1 (Pro / Full)] DeepSeek V3.2 > DeepSeek V3.1 Terminus [matching thinking reasoning] |
| `Nemotron 3 Nano (non-reasoning)` | `NVIDIA Nemotron Nano 9B V2 (non-reasoning)` | 0.1426 | 0.1699 | -0.0273 | Rule 2: Series [NVIDIA - Nemotron] tier [Tier 3 (Nano 9B / 3 Nano / Lightning)] Nemotron 3 > Nemotron 2 [matching thinking non-reasoning] |
| `Qwen4 35B A3B (xhigh)` | `Qwen3.8-Flash-Next` | 0.6343 | 0.6560 | -0.0217 | Rule 2: Series [Alibaba - Qwen] tier [Tier 2 (Plus / Ultra MoE)] 2026-12 > Qwen 3.8 [unmatched H:xhigh > L:reasoning] |
| `Mistral Medium` | `Mistral Small (Sep)` | 0.0584 | 0.0790 | -0.0205 | Rule 1: Series [Mistral - Mistral] version [Mistral v1] Tier 2 (Medium) > Tier 3 (Small / 7B) [matching thinking standard] |
| `DeepSeek V4 Pro (max)` | `DeepSeek V4 Flash Vision (max)` | 0.5821 | 0.6021 | -0.0200 | Rule 1: Series [DeepSeek - DeepSeek-V] version [DeepSeek V4] Tier 1 (Pro / Full) > Tier 2 (Flash) [matching thinking max] |
| `Qwen3 30B` | `Qwen3 14B` | 0.1895 | 0.2090 | -0.0194 | Rule 1: Series [Alibaba - Qwen] version [Qwen 3] Tier 5 (MoE Mid: 35B-30B A3B) > Tier 6 (Small: 14B-4B) [matching thinking reasoning] |
| `DeepSeek R1 Distill Llama 70B` | `DeepSeek R1 Distill Qwen 14B` | 0.1106 | 0.1299 | -0.0193 | Rule 1: Series [DeepSeek - DeepSeek-R] version [DeepSeek R1] Tier 2 (Distill 70B / 32B) > Tier 3 (Distill 14B / 8B / 1.5B) [matching thinking reasoning] |
| `Nova 2.0 Omni (medium)` | `Nova 2.0 Lite (medium)` | 0.2900 | 0.3079 | -0.0179 | Rule 1: Series [Amazon - Nova] version [Nova 2.0] Tier 1 (Omni / Pro / Premier) > Tier 2 (Lite) [matching thinking medium] |
| `Ling-3.2-air` | `Ling 3.1 Flash` | 0.6562 | 0.6738 | -0.0176 | Rule 2: Series [InclusionAI - Ling] tier [Tier 3 (Flash)] 2025-01 > Ling 3.1 [matching thinking reasoning] |
| `GPT-5.1 Codex (high)` | `GPT-5 Codex (high)` | 0.4477 | 0.4635 | -0.0158 | Rule 2: Series [OpenAI - GPT-Codex] tier [Tier 1 (Codex)] GPT-5.1 > GPT-5 [matching thinking high] |
| `Grok 4.3 (high)` | `Grok 4.20 0309 v2` | 0.5056 | 0.5209 | -0.0153 | Rule 2: Series [SpaceXAI - Grok] tier [Tier 1 (Full / Flagship)] Grok 4.3 > Grok 4.20 [matching thinking high] |
| `Gemini 1.5 Pro (May)` | `Gemini 1.5 Flash (Sep)` | 0.0965 | 0.1096 | -0.0131 | Rule 1: Series [Google - Gemini] version [Gemini 1.5] Tier 2 (Pro) > Tier 3 (Flash) [matching thinking standard] |
| `Mixtral 8x7B` | `Mistral Small (Feb)` | 0.0385 | 0.0513 | -0.0128 | Rule 1: Series [Mistral - Mistral] version [Mistral v1] Tier 2 (Medium) > Tier 3 (Small / 7B) [matching thinking standard] |
