# Model Hierarchy & Monotonic Scoring Diagnostic Report

- **Total Evaluated Models**: 757 (Catalog Total: 801)
- **Series Hierarchy Grids**: 103
- **Benchmarks Mapped**: 38
- **Primary Scoring Method**: Zero-Leakage Monotone Benchmark Mapping (`src/mapping.py`, ZERO Dykstra label-clamping)
- **Strict Curve Monotonicity**: `True` (min slope `0.0500` >= `0.05`)
- **Total Constraints Evaluated**: 3267
- **Pure-Mapping Concordance**: 3204 / 3267 (98.07%)
- **Residual Genuine Inversions**: 63
- **LOVO Held-Out Generalization**: 98.04% across 2700 held-out pairs (R0_raw=85.96%, R0_LOO=92.26%, R1=97.96%)
- **Optional Post-Projection Reference (Dykstra, NOT used in primary scores)**: 3267 / 3267 (100.00%, 0 violations, converged in 38 epochs)

## Constraint Distribution & Pure-Mapping Concordance by Rule
1. **Rule 1 (Tier Ordering within same series & version)**: 608/630 (96.51%)
2. **Rule 2 (Version Ordering within same series & tier)**: 2118/2149 (98.56%)
3. **Rule 3 (Thinking Level Ordering within same model)**: 433/437 (99.08%)
4. **Rule 4 (Date Snapshot Ordering within same model stem)**: 45/51 (88.24%)

## Multi-Round Mapping Progression (Pure Benchmark Scores)

| Round | Method | Satisfied / Total | Concordance | Inversions | Rule 1 | Rule 2 | Rule 3 | Rule 4 |
|---|---|---|---|---|---|---|---|---|
| `round_0a` | Raw Min-Max Mean | 2766/3267 | **84.66%** | 501 | 90.5% | 83.0% | 87.0% | 62.7% |
| `round_0b` | LOO Linear Calibration | 2988/3267 | **91.46%** | 279 | 93.5% | 91.3% | 92.4% | 62.7% |
| `round_1` | Stage-1 Unsupervised Monotone Calibration | 3187/3267 | **97.55%** | 80 | 94.9% | 98.4% | 98.6% | 86.3% |
| `round_2` | Regularized Benchmark Weight Optimization | 3193/3267 | **97.73%** | 74 | 95.2% | 98.5% | 98.9% | 88.2% |
| `round_3` | Joint Monotone Curve + Weight Optimization | 3202/3267 | **98.01%** | 65 | 96.0% | 98.6% | 99.1% | 90.2% |
| `round_4a` | Pseudo-Huber IRLS Robust Aggregation | 3196/3267 | **97.83%** | 71 | 95.4% | 98.5% | 99.1% | 88.2% |
| `round_4b` | Huber/IRLS + Margin-Annealed Refinement | 3204/3267 | **98.07%** | 63 | 96.5% | 98.6% | 99.1% | 88.2% |

## Leave-One-Vendor-Out (LOVO) Cross-Validation

| Held-Out Vendor | Models | Held-Out Constraints | R0 Raw | R0 LOO | R1 Unsup | R4 Held-Out | vs R0 LOO |
|---|---|---|---|---|---|---|---|
| OpenAI | 119 | 986 | 88.03% | 94.42% | 98.38% | **98.88%** | +4.46% |
| Google | 74 | 482 | 86.72% | 92.53% | 98.96% | **98.55%** | +6.02% |
| Anthropic | 65 | 410 | 90.49% | 96.34% | 99.27% | **99.02%** | +2.68% |
| Alibaba | 91 | 479 | 86.22% | 90.40% | 96.24% | **96.45%** | +6.05% |
| DeepSeek | 37 | 145 | 71.72% | 79.31% | 95.86% | **95.86%** | +16.55% |
| Meta | 28 | 52 | 78.85% | 84.62% | 96.15% | **96.15%** | +11.54% |
| SpaceXAI | 27 | 146 | 72.60% | 86.99% | 96.58% | **95.89%** | +8.90% |
| **TOTAL LOVO** | — | **2700** | **85.96%** | **92.26%** | **97.96%** | **98.04%** | **+5.78%** |

## Flagship Ordering Chains

- **[PASS]** GPT-6.2 Astra (max) (0.9563) > GPT-6 Astra (max) (0.8798) > GPT-6 Astra (xhigh) (0.8496) > GPT-6 Astra (high) (0.8376) > GPT-6 Astra (medium) (0.8204)
- **[PASS]** GPT-6.2 Sol (max) (0.9298) > GPT-6.1 Sol (max) (0.8931) > GPT-6 Sol (max) (0.8114) > GPT-5.6 Sol (max) (0.7758)
- **[PASS]** GPT-6.2 Astra (max) (0.9563) > GPT-6.2 Sol (max) (0.9298)
- **[PASS]** Gemini 4 Neon (xhigh) (0.9508) > Gemini 4 Neon (high) (0.9388) > Gemini 4 Neon (medium) (0.9084)
- **[PASS]** Gemini 4 Carbon (high) (0.9192) > Gemini 4 Carbon (medium) (0.8988) > Gemini 4 Carbon (low) (0.8632)
- **[PASS]** Gemini 4 Carbon (high) (0.9192) > Gemini 4 Argon (high) (0.8538)
- **[PASS]** Claude Fable 5.2 (max) (1.0000) > Claude Fable 5.1 (max) (0.8603) > Claude Fable 5 (0.7615)
- **[PASS]** Claude Opus 5.5 (max) (0.9336) > Claude Opus 5.5 (xhigh) (0.9070) > Claude Opus 5.5 (high) (0.8638) > Claude Opus 5.5 (medium) (0.8369)
- **[PASS]** Grok 4.3 (high) (0.5195) > Grok 4.3 (medium) (0.5128)
- **[PASS]** MiniMax-M2.7 (0.4980) > MiniMax-M2.5 (0.4561)

## Top 30 Models by Pure Benchmark-Mapped Score

| Rank | Model | Creator | Thinking | Final Score (100) | Raw Avg | Mode |
|---|---|---|---|---|---|---|
| 1 | `Claude Fable 5.2 (max)` | Anthropic | max | **100.00** | 0.9261 | PURE-MAP |
| 2 | `GPT-6.3 Astra (max)` | OpenAI | max | **96.75** | 0.8999 | PURE-MAP |
| 3 | `Claude Fable 5.2 (xhigh)` | Anthropic | xhigh | **96.68** | 0.8925 | PURE-MAP |
| 4 | `GPT-6.2 Astra (xhigh)` | OpenAI | xhigh | **95.71** | 0.8549 | PURE-MAP |
| 5 | `GPT-6.2 Astra (max)` | OpenAI | max | **95.63** | 0.8793 | PURE-MAP |
| 6 | `Claude Fable 5.2 (high)` | Anthropic | high | **95.18** | 0.8812 | PURE-MAP |
| 7 | `Gemini 4 Neon (xhigh)` | Google | xhigh | **95.08** | 0.8651 | PURE-MAP |
| 8 | `GPT-6.3 Astra (persistent)` | OpenAI | reasoning | **94.91** | 0.8839 | PURE-MAP |
| 9 | `GPT-6.2 Astra (high)` | OpenAI | high | **94.59** | 0.8407 | PURE-MAP |
| 10 | `Gemini 4 Neon (high)` | Google | high | **93.88** | 0.8696 | PURE-MAP |
| 11 | `Claude Opus 5.5 (max)` | Anthropic | max | **93.36** | 0.8494 | PURE-MAP |
| 12 | `GPT-6.3 Astra (xhigh)` | OpenAI | xhigh | **93.16** | 0.8839 | PURE-MAP |
| 13 | `GPT-6.2 Sol (max)` | OpenAI | max | **92.98** | 0.8312 | PURE-MAP |
| 14 | `GPT-6.3 Astra (high)` | OpenAI | high | **92.05** | 0.8737 | PURE-MAP |
| 15 | `Gemini 4 Carbon (high)` | Google | high | **91.92** | 0.8543 | PURE-MAP |
| 16 | `GPT-6.2 Astra (medium)` | OpenAI | medium | **91.41** | 0.8011 | PURE-MAP |
| 17 | `Claude Fable 5.2 (medium)` | Anthropic | medium | **91.30** | 0.8493 | PURE-MAP |
| 18 | `GPT-6.2 Sol (xhigh)` | OpenAI | xhigh | **91.11** | 0.7853 | PURE-MAP |
| 19 | `Gemini 4 Neon (medium)` | Google | medium | **90.84** | 0.8334 | PURE-MAP |
| 20 | `Claude Opus 5.5 (xhigh)` | Anthropic | xhigh | **90.70** | 0.8416 | PURE-MAP |
| 21 | `GPT-6.2 Sol (high)` | OpenAI | high | **90.27** | 0.7726 | PURE-MAP |
| 22 | `Gemini 4 Carbon (medium)` | Google | medium | **89.88** | 0.8496 | PURE-MAP |
| 23 | `Claude Sonnet 5.5 (max)` | Anthropic | max | **89.65** | 0.8320 | PURE-MAP |
| 24 | `GPT-6.3 Astra (medium)` | OpenAI | medium | **89.50** | 0.8405 | PURE-MAP |
| 25 | `GPT-6.1 Sol (max)` | OpenAI | max | **89.31** | 0.8311 | PURE-MAP |
| 26 | `Gemini 4 Hydrogen (xhigh)` | Google | xhigh | **89.11** | 0.8002 | PURE-MAP |
| 27 | `Claude Fable 5.2 (low)` | Anthropic | low | **88.91** | 0.8287 | PURE-MAP |
| 28 | `GPT-6.2 Sol (medium)` | OpenAI | medium | **88.61** | 0.7488 | PURE-MAP |
| 29 | `GPT-6 Astra (max)` | OpenAI | max | **87.98** | 0.8498 | PURE-MAP |
| 30 | `Gemini 4 Hydrogen (high)` | Google | high | **87.01** | 0.7892 | PURE-MAP |

## Top Genuine Residual Data Inversions

| Higher Model | Lower Model | Score Higher | Score Lower | Diff | Reason |
|---|---|---|---|---|---|
| `GLM-5` | `GLM-5.4 (high)` | 0.5140 | 0.7255 | -0.2115 | Rule 1: Series [Z_AI - GLM] version [GLM-5] Tier 1 (Flagship / Pro) > Tier 2 (Turbo / Air) [matching thinking reasoning] |
| `GLM-5` | `GLM-5.4 (low)` | 0.5140 | 0.6819 | -0.1679 | Rule 1: Series [Z_AI - GLM] version [GLM-5] Tier 1 (Flagship / Pro) > Tier 2 (Turbo / Air) [unmatched L:low < H:reasoning] |
| `GLM-5.2 (non-reasoning)` | `GLM-5.1 (non-reasoning)` | 0.3700 | 0.4391 | -0.0691 | Rule 2: Series [Z_AI - GLM] tier [Tier 1 (Flagship / Pro)] GLM-5.2 > GLM-5.1 [matching thinking non-reasoning] |
| `Mistral Small 4 (non-reasoning)` | `Mistral Small 3.1` | 0.1633 | 0.2295 | -0.0662 | Rule 2: Series [Mistral - Mistral] tier [Tier 3 (Small / 7B)] Mistral v4 > Mistral v3.1 [matching thinking non-reasoning] |
| `Mistral Small 3.2` | `Mistral Small 3.1` | 0.1734 | 0.2295 | -0.0561 | Rule 2: Series [Mistral - Mistral] tier [Tier 3 (Small / 7B)] Mistral v3.2 > Mistral v3.1 [matching thinking standard] |
| `Muse Spark 1.1 (xhigh)` | `Muse Spark Open (xhigh)` | 0.6093 | 0.6614 | -0.0522 | Rule 2: Series [Meta - Muse] tier [Tier 2 (Spark)] Muse 1.1 > Muse 1.0 [matching thinking xhigh] |
| `Ling-3.2-air` | `Ling 3.1 Flash 1019` | 0.6648 | 0.7123 | -0.0475 | Rule 2: Series [InclusionAI - Ling] tier [Tier 3 (Flash)] 2025-01 > Ling 3.1 [matching thinking reasoning] |
| `DeepSeek V4.1 Flash (max)` | `DeepSeek V4.1 Flash 1214 (max)` | 0.7267 | 0.7699 | -0.0432 | Rule 4: Same model [DeepSeek V4.1 Flash] newer date (2026-09-10 > 1214) [matching thinking max] |
| `Mixtral 8x7B` | `Mistral Small (Sep)` | 0.0365 | 0.0779 | -0.0413 | Rule 1: Series [Mistral - Mistral] version [Mistral v1] Tier 2 (Medium) > Tier 3 (Small / 7B) [matching thinking standard] |
| `Gemini 2.5 Flash (Apr) (non-reasoning)` | `Gemini 2.5 Flash-Lite (Sep) (non-reasoning)` | 0.1989 | 0.2371 | -0.0382 | Rule 1: Series [Google - Gemini] version [Gemini 2.5] Tier 3 (Flash) > Tier 4 (Flash-Lite / Nano) [matching thinking non-reasoning] |
| `DeepSeek V4 Pro (max)` | `DeepSeek V4 Flash 0731 (max)` | 0.5991 | 0.6354 | -0.0363 | Rule 1: Series [DeepSeek - DeepSeek-V] version [DeepSeek V4] Tier 1 (Pro / Full) > Tier 2 (Flash) [matching thinking max] |
| `Qwen4 35B A3B (xhigh)` | `Qwen3.8 2.4T A95B` | 0.6468 | 0.6822 | -0.0353 | Rule 2: Series [Alibaba - Qwen] tier [Tier 2 (Plus / Ultra MoE)] 2026-12 > Qwen 3.8 [unmatched H:xhigh > L:reasoning] |
| `Claude 4 Opus (non-reasoning)` | `Claude 4 Sonnet (non-reasoning)` | 0.2351 | 0.2697 | -0.0346 | Rule 1: Series [Anthropic - Claude] version [Claude 4] Tier 2 (Opus) > Tier 3 (Sonnet) [matching thinking non-reasoning] |
| `Qwen4 35B A3B (high)` | `Qwen3.8 2.4T A95B` | 0.6484 | 0.6822 | -0.0337 | Rule 2: Series [Alibaba - Qwen] tier [Tier 2 (Plus / Ultra MoE)] 2026-12 > Qwen 3.8 [matching thinking high] |
| `DeepSeek V3.2 Exp` | `DeepSeek V3.1 Terminus` | 0.3641 | 0.3973 | -0.0332 | Rule 2: Series [DeepSeek - DeepSeek-V] tier [Tier 1 (Pro / Full)] DeepSeek V3.2 > DeepSeek V3.1 Terminus [matching thinking reasoning] |
| `Ling-3.2-air` | `Ling 3.1 Flash` | 0.6648 | 0.6967 | -0.0319 | Rule 2: Series [InclusionAI - Ling] tier [Tier 3 (Flash)] 2025-01 > Ling 3.1 [matching thinking reasoning] |
| `Nemotron 3 Nano (non-reasoning)` | `NVIDIA Nemotron Nano 9B V2 (non-reasoning)` | 0.1418 | 0.1707 | -0.0289 | Rule 2: Series [NVIDIA - Nemotron] tier [Tier 3 (Nano 9B / 3 Nano / Lightning)] Nemotron 3 > Nemotron 2 [matching thinking non-reasoning] |
| `DeepSeek V4.1 Flash 1017 (max)` | `DeepSeek V4.1 Flash 1214 (max)` | 0.7425 | 0.7699 | -0.0274 | Rule 4: Same model [DeepSeek V4.1 Flash] newer date (1017 > 1214) [matching thinking max] |
| `Qwen4 35B A3B (xhigh)` | `Qwen3.8-Flash-Next` | 0.6468 | 0.6680 | -0.0212 | Rule 2: Series [Alibaba - Qwen] tier [Tier 2 (Plus / Ultra MoE)] 2026-12 > Qwen 3.8 [unmatched H:xhigh > L:reasoning] |
| `Mistral Medium` | `Mistral Small (Sep)` | 0.0569 | 0.0779 | -0.0210 | Rule 1: Series [Mistral - Mistral] version [Mistral v1] Tier 2 (Medium) > Tier 3 (Small / 7B) [matching thinking standard] |
| `Qwen3 30B` | `Qwen3 14B` | 0.1913 | 0.2122 | -0.0209 | Rule 1: Series [Alibaba - Qwen] version [Qwen 3] Tier 5 (MoE Mid: 35B-30B A3B) > Tier 6 (Small: 14B-4B) [matching thinking reasoning] |
| `DeepSeek R1 Distill Llama 70B` | `DeepSeek R1 Distill Qwen 14B` | 0.1105 | 0.1304 | -0.0199 | Rule 1: Series [DeepSeek - DeepSeek-R] version [DeepSeek R1] Tier 2 (Distill 70B / 32B) > Tier 3 (Distill 14B / 8B / 1.5B) [matching thinking reasoning] |
| `Qwen4 35B A3B (high)` | `Qwen3.8-Flash-Next` | 0.6484 | 0.6680 | -0.0196 | Rule 2: Series [Alibaba - Qwen] tier [Tier 2 (Plus / Ultra MoE)] 2026-12 > Qwen 3.8 [matching thinking high] |
| `Nova 2.0 Omni (medium)` | `Nova 2.0 Lite (medium)` | 0.2970 | 0.3154 | -0.0184 | Rule 1: Series [Amazon - Nova] version [Nova 2.0] Tier 1 (Omni / Pro / Premier) > Tier 2 (Lite) [matching thinking medium] |
| `Grok 4.3 (high)` | `Grok 4.20 0309 v2` | 0.5195 | 0.5365 | -0.0170 | Rule 2: Series [SpaceXAI - Grok] tier [Tier 1 (Full / Flagship)] Grok 4.3 > Grok 4.20 [matching thinking high] |
