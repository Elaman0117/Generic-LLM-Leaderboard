# Model Hierarchy & Monotonic Scoring Diagnostic Report

- **Total Evaluated Models**: 757 (Catalog Total: 801)
- **Series Hierarchy Grids**: 103
- **Benchmarks Mapped**: 38
- **Primary Scoring Method**: Zero-Leakage Monotone Benchmark Mapping (`src/mapping.py`, ZERO Dykstra label-clamping)
- **Strict Curve Monotonicity**: `True` (min slope `0.0500` >= `0.05`)
- **Total Constraints Evaluated**: 3267
- **Pure-Mapping Concordance**: 3205 / 3267 (98.10%)
- **Residual Genuine Inversions**: 62
- **LOVO Held-Out Generalization**: 98.16% across 2770 held-out pairs (R0_raw=85.81%, R0_LOO=92.38%, R1=97.91%)
- **Optional Post-Projection Reference (Dykstra, NOT used in primary scores)**: 3267 / 3267 (100.00%, 0 violations, converged in 36 epochs)

## Constraint Distribution & Pure-Mapping Concordance by Rule
1. **Rule 1 (Tier Ordering within same series & version)**: 608/630 (96.51%)
2. **Rule 2 (Version Ordering within same series & tier)**: 2119/2149 (98.60%)
3. **Rule 3 (Thinking Level Ordering within same model)**: 433/437 (99.08%)
4. **Rule 4 (Date Snapshot Ordering within same model stem)**: 45/51 (88.24%)

## Multi-Round Mapping Progression (Pure Benchmark Scores)

| Round | Method | Satisfied / Total | Concordance | Inversions | Rule 1 | Rule 2 | Rule 3 | Rule 4 |
|---|---|---|---|---|---|---|---|---|
| `round_0a` | Raw Min-Max Mean | 2767/3267 | **84.70%** | 500 | 90.5% | 83.1% | 86.7% | 62.7% |
| `round_0b` | LOO Linear Calibration | 2992/3267 | **91.58%** | 275 | 93.5% | 91.5% | 92.4% | 62.7% |
| `round_1` | Stage-1 Unsupervised Monotone Calibration | 3187/3267 | **97.55%** | 80 | 94.9% | 98.4% | 98.6% | 86.3% |
| `round_2` | Regularized Benchmark Weight Optimization | 3192/3267 | **97.70%** | 75 | 95.1% | 98.5% | 98.9% | 88.2% |
| `round_3` | Joint Monotone Curve + Weight Optimization | 3203/3267 | **98.04%** | 64 | 96.0% | 98.6% | 99.1% | 90.2% |
| `round_4a` | Pseudo-Huber IRLS Robust Aggregation | 3199/3267 | **97.92%** | 68 | 95.6% | 98.6% | 99.1% | 88.2% |
| `round_4b` | Huber/IRLS + Margin-Annealed Refinement | 3205/3267 | **98.10%** | 62 | 96.5% | 98.6% | 99.1% | 88.2% |

## Leave-One-Vendor-Out (LOVO) Cross-Validation

| Held-Out Vendor | Models | Held-Out Constraints | R0 Raw | R0 LOO | R1 Unsup | R4 Held-Out | vs R0 LOO |
|---|---|---|---|---|---|---|---|
| OpenAI | 119 | 986 | 88.13% | 94.73% | 98.38% | **99.29%** | +4.56% |
| Google | 74 | 482 | 86.72% | 92.53% | 98.96% | **98.76%** | +6.22% |
| Anthropic | 65 | 410 | 90.49% | 96.34% | 99.27% | **99.02%** | +2.68% |
| Alibaba | 91 | 479 | 86.22% | 90.40% | 96.24% | **96.45%** | +6.05% |
| DeepSeek | 37 | 145 | 71.72% | 79.31% | 95.86% | **95.86%** | +16.55% |
| Meta | 28 | 52 | 78.85% | 84.62% | 96.15% | **96.15%** | +11.54% |
| SpaceXAI | 27 | 146 | 72.60% | 87.67% | 96.58% | **95.89%** | +8.22% |
| Z AI | 26 | 70 | 78.57% | 91.43% | 95.71% | **95.71%** | +4.29% |
| **TOTAL LOVO** | — | **2770** | **85.81%** | **92.38%** | **97.91%** | **98.16%** | **+5.78%** |

## Flagship Ordering Chains

- **[PASS]** GPT-6.2 Astra (max) (0.9628) > GPT-6 Astra (max) (0.8806) > GPT-6 Astra (xhigh) (0.8452) > GPT-6 Astra (high) (0.8333) > GPT-6 Astra (medium) (0.8164)
- **[PASS]** GPT-6.2 Sol (max) (0.9287) > GPT-6.1 Sol (max) (0.8931) > GPT-6 Sol (max) (0.8146) > GPT-5.6 Sol (max) (0.7712)
- **[PASS]** GPT-6.2 Astra (max) (0.9628) > GPT-6.2 Sol (max) (0.9287)
- **[PASS]** Gemini 4 Neon (xhigh) (0.9497) > Gemini 4 Neon (high) (0.9350) > Gemini 4 Neon (medium) (0.9063)
- **[PASS]** Gemini 4 Carbon (high) (0.9153) > Gemini 4 Carbon (medium) (0.8919) > Gemini 4 Carbon (low) (0.8581)
- **[PASS]** Gemini 4 Carbon (high) (0.9153) > Gemini 4 Argon (high) (0.8564)
- **[PASS]** Claude Fable 5.2 (max) (1.0000) > Claude Fable 5.1 (max) (0.8622) > Claude Fable 5 (0.7572)
- **[PASS]** Claude Opus 5.5 (max) (0.9322) > Claude Opus 5.5 (xhigh) (0.9026) > Claude Opus 5.5 (high) (0.8589) > Claude Opus 5.5 (medium) (0.8328)
- **[PASS]** Grok 4.3 (high) (0.5167) > Grok 4.3 (medium) (0.5096)
- **[PASS]** MiniMax-M2.7 (0.4951) > MiniMax-M2.5 (0.4532)

## Top 30 Models by Pure Benchmark-Mapped Score

| Rank | Model | Creator | Thinking | Final Score (100) | Raw Avg | Mode |
|---|---|---|---|---|---|---|
| 1 | `Claude Fable 5.2 (max)` | Anthropic | max | **100.00** | 0.9287 | PURE-MAP |
| 2 | `Claude Fable 5.2 (xhigh)` | Anthropic | xhigh | **96.36** | 0.8923 | PURE-MAP |
| 3 | `GPT-6.2 Astra (max)` | OpenAI | max | **96.28** | 0.8842 | PURE-MAP |
| 4 | `GPT-6.3 Astra (max)` | OpenAI | max | **95.57** | 0.8930 | PURE-MAP |
| 5 | `GPT-6.2 Astra (xhigh)` | OpenAI | xhigh | **95.51** | 0.8543 | PURE-MAP |
| 6 | `Gemini 4 Neon (xhigh)` | Google | xhigh | **94.97** | 0.8667 | PURE-MAP |
| 7 | `Claude Fable 5.2 (high)` | Anthropic | high | **94.84** | 0.8810 | PURE-MAP |
| 8 | `GPT-6.3 Astra (persistent)` | OpenAI | reasoning | **94.53** | 0.8838 | PURE-MAP |
| 9 | `GPT-6.2 Astra (high)` | OpenAI | high | **94.33** | 0.8401 | PURE-MAP |
| 10 | `Gemini 4 Neon (high)` | Google | high | **93.50** | 0.8691 | PURE-MAP |
| 11 | `Claude Opus 5.5 (max)` | Anthropic | max | **93.22** | 0.8514 | PURE-MAP |
| 12 | `GPT-6.2 Sol (max)` | OpenAI | max | **92.87** | 0.8313 | PURE-MAP |
| 13 | `GPT-6.3 Astra (xhigh)` | OpenAI | xhigh | **92.61** | 0.8829 | PURE-MAP |
| 14 | `Gemini 4 Carbon (high)` | Google | high | **91.53** | 0.8558 | PURE-MAP |
| 15 | `GPT-6.3 Astra (high)` | OpenAI | high | **91.51** | 0.8727 | PURE-MAP |
| 16 | `GPT-6.2 Astra (medium)` | OpenAI | medium | **91.13** | 0.8003 | PURE-MAP |
| 17 | `Claude Fable 5.2 (medium)` | Anthropic | medium | **90.97** | 0.8491 | PURE-MAP |
| 18 | `GPT-6.2 Sol (xhigh)` | OpenAI | xhigh | **90.85** | 0.7851 | PURE-MAP |
| 19 | `Gemini 4 Neon (medium)` | Google | medium | **90.63** | 0.8327 | PURE-MAP |
| 20 | `Claude Opus 5.5 (xhigh)` | Anthropic | xhigh | **90.26** | 0.8409 | PURE-MAP |
| 21 | `GPT-6.2 Sol (high)` | OpenAI | high | **89.98** | 0.7724 | PURE-MAP |
| 22 | `Claude Sonnet 5.5 (max)` | Anthropic | max | **89.59** | 0.8347 | PURE-MAP |
| 23 | `GPT-6.1 Sol (max)` | OpenAI | max | **89.31** | 0.8310 | PURE-MAP |
| 24 | `Gemini 4 Carbon (medium)` | Google | medium | **89.19** | 0.8487 | PURE-MAP |
| 25 | `GPT-6.3 Astra (medium)` | OpenAI | medium | **89.03** | 0.8396 | PURE-MAP |
| 26 | `Gemini 4 Hydrogen (xhigh)` | Google | xhigh | **89.01** | 0.8039 | PURE-MAP |
| 27 | `Claude Fable 5.2 (low)` | Anthropic | low | **88.54** | 0.8285 | PURE-MAP |
| 28 | `GPT-6.2 Sol (medium)` | OpenAI | medium | **88.30** | 0.7485 | PURE-MAP |
| 29 | `GPT-6 Astra (max)` | OpenAI | max | **88.06** | 0.8501 | PURE-MAP |
| 30 | `Gemini 4 Hydrogen (high)` | Google | high | **86.67** | 0.7889 | PURE-MAP |

## Top Genuine Residual Data Inversions

| Higher Model | Lower Model | Score Higher | Score Lower | Diff | Reason |
|---|---|---|---|---|---|
| `GLM-5` | `GLM-5.4 (high)` | 0.5109 | 0.7205 | -0.2095 | Rule 1: Series [Z_AI - GLM] version [GLM-5] Tier 1 (Flagship / Pro) > Tier 2 (Turbo / Air) [matching thinking reasoning] |
| `GLM-5` | `GLM-5.4 (low)` | 0.5109 | 0.6779 | -0.1670 | Rule 1: Series [Z_AI - GLM] version [GLM-5] Tier 1 (Flagship / Pro) > Tier 2 (Turbo / Air) [unmatched L:low < H:reasoning] |
| `GLM-5.2 (non-reasoning)` | `GLM-5.1 (non-reasoning)` | 0.3679 | 0.4364 | -0.0685 | Rule 2: Series [Z_AI - GLM] tier [Tier 1 (Flagship / Pro)] GLM-5.2 > GLM-5.1 [matching thinking non-reasoning] |
| `Mistral Small 4 (non-reasoning)` | `Mistral Small 3.1` | 0.1623 | 0.2289 | -0.0666 | Rule 2: Series [Mistral - Mistral] tier [Tier 3 (Small / 7B)] Mistral v4 > Mistral v3.1 [matching thinking non-reasoning] |
| `Mistral Small 3.2` | `Mistral Small 3.1` | 0.1721 | 0.2289 | -0.0568 | Rule 2: Series [Mistral - Mistral] tier [Tier 3 (Small / 7B)] Mistral v3.2 > Mistral v3.1 [matching thinking standard] |
| `Muse Spark 1.1 (xhigh)` | `Muse Spark Open (xhigh)` | 0.6049 | 0.6570 | -0.0522 | Rule 2: Series [Meta - Muse] tier [Tier 2 (Spark)] Muse 1.1 > Muse 1.0 [matching thinking xhigh] |
| `Ling-3.2-air` | `Ling 3.1 Flash 1019` | 0.6614 | 0.7089 | -0.0476 | Rule 2: Series [InclusionAI - Ling] tier [Tier 3 (Flash)] 2025-01 > Ling 3.1 [matching thinking reasoning] |
| `Mixtral 8x7B` | `Mistral Small (Sep)` | 0.0362 | 0.0773 | -0.0411 | Rule 1: Series [Mistral - Mistral] version [Mistral v1] Tier 2 (Medium) > Tier 3 (Small / 7B) [matching thinking standard] |
| `Gemini 2.5 Flash (Apr) (non-reasoning)` | `Gemini 2.5 Flash-Lite (Sep) (non-reasoning)` | 0.1976 | 0.2355 | -0.0379 | Rule 1: Series [Google - Gemini] version [Gemini 2.5] Tier 3 (Flash) > Tier 4 (Flash-Lite / Nano) [matching thinking non-reasoning] |
| `Qwen4 35B A3B (xhigh)` | `Qwen3.8 2.4T A95B` | 0.6420 | 0.6789 | -0.0369 | Rule 2: Series [Alibaba - Qwen] tier [Tier 2 (Plus / Ultra MoE)] 2026-12 > Qwen 3.8 [unmatched H:xhigh > L:reasoning] |
| `DeepSeek V4 Pro (max)` | `DeepSeek V4 Flash 0731 (max)` | 0.5953 | 0.6320 | -0.0367 | Rule 1: Series [DeepSeek - DeepSeek-V] version [DeepSeek V4] Tier 1 (Pro / Full) > Tier 2 (Flash) [matching thinking max] |
| `DeepSeek V4.1 Flash (max)` | `DeepSeek V4.1 Flash 1214 (max)` | 0.7234 | 0.7601 | -0.0367 | Rule 4: Same model [DeepSeek V4.1 Flash] newer date (2026-09-10 > 1214) [matching thinking max] |
| `Claude 4 Opus (non-reasoning)` | `Claude 4 Sonnet (non-reasoning)` | 0.2337 | 0.2680 | -0.0343 | Rule 1: Series [Anthropic - Claude] version [Claude 4] Tier 2 (Opus) > Tier 3 (Sonnet) [matching thinking non-reasoning] |
| `Qwen4 35B A3B (high)` | `Qwen3.8 2.4T A95B` | 0.6450 | 0.6789 | -0.0338 | Rule 2: Series [Alibaba - Qwen] tier [Tier 2 (Plus / Ultra MoE)] 2026-12 > Qwen 3.8 [matching thinking high] |
| `DeepSeek V3.2 Exp` | `DeepSeek V3.1 Terminus` | 0.3619 | 0.3946 | -0.0328 | Rule 2: Series [DeepSeek - DeepSeek-V] tier [Tier 1 (Pro / Full)] DeepSeek V3.2 > DeepSeek V3.1 Terminus [matching thinking reasoning] |
| `Ling-3.2-air` | `Ling 3.1 Flash` | 0.6614 | 0.6926 | -0.0313 | Rule 2: Series [InclusionAI - Ling] tier [Tier 3 (Flash)] 2025-01 > Ling 3.1 [matching thinking reasoning] |
| `Nemotron 3 Nano (non-reasoning)` | `NVIDIA Nemotron Nano 9B V2 (non-reasoning)` | 0.1409 | 0.1696 | -0.0287 | Rule 2: Series [NVIDIA - Nemotron] tier [Tier 3 (Nano 9B / 3 Nano / Lightning)] Nemotron 3 > Nemotron 2 [matching thinking non-reasoning] |
| `Qwen4 35B A3B (xhigh)` | `Qwen3.8-Flash-Next` | 0.6420 | 0.6646 | -0.0227 | Rule 2: Series [Alibaba - Qwen] tier [Tier 2 (Plus / Ultra MoE)] 2026-12 > Qwen 3.8 [unmatched H:xhigh > L:reasoning] |
| `Mistral Medium` | `Mistral Small (Sep)` | 0.0564 | 0.0773 | -0.0209 | Rule 1: Series [Mistral - Mistral] version [Mistral v1] Tier 2 (Medium) > Tier 3 (Small / 7B) [matching thinking standard] |
| `Qwen3 30B` | `Qwen3 14B` | 0.1902 | 0.2106 | -0.0204 | Rule 1: Series [Alibaba - Qwen] version [Qwen 3] Tier 5 (MoE Mid: 35B-30B A3B) > Tier 6 (Small: 14B-4B) [matching thinking reasoning] |
| `DeepSeek V4.1 Flash 1017 (max)` | `DeepSeek V4.1 Flash 1214 (max)` | 0.7402 | 0.7601 | -0.0199 | Rule 4: Same model [DeepSeek V4.1 Flash] newer date (1017 > 1214) [matching thinking max] |
| `DeepSeek R1 Distill Llama 70B` | `DeepSeek R1 Distill Qwen 14B` | 0.1097 | 0.1295 | -0.0198 | Rule 1: Series [DeepSeek - DeepSeek-R] version [DeepSeek R1] Tier 2 (Distill 70B / 32B) > Tier 3 (Distill 14B / 8B / 1.5B) [matching thinking reasoning] |
| `Qwen4 35B A3B (high)` | `Qwen3.8-Flash-Next` | 0.6450 | 0.6646 | -0.0196 | Rule 2: Series [Alibaba - Qwen] tier [Tier 2 (Plus / Ultra MoE)] 2026-12 > Qwen 3.8 [matching thinking high] |
| `Nova 2.0 Omni (medium)` | `Nova 2.0 Lite (medium)` | 0.2951 | 0.3134 | -0.0183 | Rule 1: Series [Amazon - Nova] version [Nova 2.0] Tier 1 (Omni / Pro / Premier) > Tier 2 (Lite) [matching thinking medium] |
| `Grok 4.3 (high)` | `Grok 4.20 0309 v2` | 0.5167 | 0.5332 | -0.0165 | Rule 2: Series [SpaceXAI - Grok] tier [Tier 1 (Full / Flagship)] Grok 4.3 > Grok 4.20 [matching thinking high] |
