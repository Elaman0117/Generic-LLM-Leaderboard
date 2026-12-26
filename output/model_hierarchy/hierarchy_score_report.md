# Model Hierarchy & Monotonic Scoring Diagnostic Report

- **Total Evaluated Models**: 781 (Catalog Total: 828)
- **Series Hierarchy Grids**: 105
- **Benchmarks Mapped**: 38
- **Primary Scoring Method**: Zero-Leakage Monotone Benchmark Mapping (`src/mapping.py`, ZERO Dykstra label-clamping)
- **Strict Curve Monotonicity**: `True` (min slope `0.0500` >= `0.05`)
- **Total Constraints Evaluated**: 3462
- **Pure-Mapping Concordance**: 3390 / 3462 (97.92%)
- **Residual Genuine Inversions**: 72
- **LOVO Held-Out Generalization**: 97.98% across 2871 held-out pairs (R0_raw=85.44%, R0_LOO=92.86%, R1=97.94%)
- **Optional Post-Projection Reference (Dykstra, NOT used in primary scores)**: 3462 / 3462 (100.00%, 0 violations, converged in 25 epochs)

## Constraint Distribution & Pure-Mapping Concordance by Rule
1. **Rule 1 (Tier Ordering within same series & version)**: 604/631 (95.72%)
2. **Rule 2 (Version Ordering within same series & tier)**: 2273/2307 (98.53%)
3. **Rule 3 (Thinking Level Ordering within same model)**: 467/471 (99.15%)
4. **Rule 4 (Date Snapshot Ordering within same model stem)**: 46/53 (86.79%)

## Multi-Round Mapping Progression (Pure Benchmark Scores)

| Round | Method | Satisfied / Total | Concordance | Inversions | Rule 1 | Rule 2 | Rule 3 | Rule 4 |
|---|---|---|---|---|---|---|---|---|
| `round_0a` | Raw Min-Max Mean | 2923/3462 | **84.43%** | 539 | 91.0% | 82.2% | 89.2% | 60.4% |
| `round_0b` | LOO Linear Calibration | 3184/3462 | **91.97%** | 278 | 92.7% | 92.1% | 93.4% | 64.2% |
| `round_1` | Stage-1 Unsupervised Monotone Calibration | 3373/3462 | **97.43%** | 89 | 94.9% | 98.2% | 98.7% | 83.0% |
| `round_2` | Regularized Benchmark Weight Optimization | 3376/3462 | **97.52%** | 86 | 95.2% | 98.2% | 98.7% | 84.9% |
| `round_3` | Joint Monotone Curve + Weight Optimization | 3380/3462 | **97.63%** | 82 | 95.7% | 98.1% | 99.2% | 86.8% |
| `round_4a` | Pseudo-Huber IRLS Robust Aggregation | 3375/3462 | **97.49%** | 87 | 95.4% | 98.2% | 98.3% | 84.9% |
| `round_4b` | Huber/IRLS + Margin-Annealed Refinement | 3390/3462 | **97.92%** | 72 | 95.7% | 98.5% | 99.2% | 86.8% |

## Leave-One-Vendor-Out (LOVO) Cross-Validation

| Held-Out Vendor | Models | Held-Out Constraints | R0 Raw | R0 LOO | R1 Unsup | R4 Held-Out | vs R0 LOO |
|---|---|---|---|---|---|---|---|
| OpenAI | 119 | 986 | 85.60% | 94.12% | 98.38% | **99.19%** | +5.07% |
| Google | 79 | 535 | 86.36% | 92.90% | 98.50% | **97.57%** | +4.67% |
| Anthropic | 75 | 516 | 92.25% | 96.90% | 99.03% | **99.03%** | +2.13% |
| Alibaba | 91 | 479 | 87.47% | 91.65% | 96.66% | **96.87%** | +5.22% |
| DeepSeek | 38 | 148 | 69.59% | 81.76% | 94.59% | **94.59%** | +12.84% |
| Meta | 31 | 61 | 70.49% | 83.61% | 96.72% | **93.44%** | +9.84% |
| SpaceXAI | 27 | 146 | 72.60% | 89.04% | 97.26% | **96.58%** | +7.53% |
| **TOTAL LOVO** | — | **2871** | **85.44%** | **92.86%** | **97.94%** | **97.98%** | **+5.12%** |

## Flagship Ordering Chains

- **[PASS]** GPT-6.2 Astra (max) (0.9765) > GPT-6 Astra (max) (0.8905) > GPT-6 Astra (xhigh) (0.8557) > GPT-6 Astra (high) (0.8431) > GPT-6 Astra (medium) (0.8256)
- **[PASS]** GPT-6.2 Sol (max) (0.9252) > GPT-6.1 Sol (max) (0.9068) > GPT-6 Sol (max) (0.8327) > GPT-5.6 Sol (max) (0.7974)
- **[PASS]** GPT-6.2 Astra (max) (0.9765) > GPT-6.2 Sol (max) (0.9252)
- **[PASS]** Gemini 4 Neon (xhigh) (0.9579) > Gemini 4 Neon (high) (0.9335) > Gemini 4 Neon (medium) (0.9057)
- **[PASS]** Gemini 4 Carbon (high) (0.9152) > Gemini 4 Carbon (medium) (0.8934) > Gemini 4 Carbon (low) (0.8660)
- **[PASS]** Gemini 4 Carbon (high) (0.9152) > Gemini 4 Argon (high) (0.8748)
- **[PASS]** Claude Fable 5.2 (max) (0.9994) > Claude Fable 5.1 (max) (0.8865) > Claude Fable 5 (0.7887)
- **[PASS]** Claude Opus 5.5 (max) (0.9366) > Claude Opus 5.5 (xhigh) (0.9059) > Claude Opus 5.5 (high) (0.8596) > Claude Opus 5.5 (medium) (0.8402)
- **[PASS]** Grok 4.3 (high) (0.5534) > Grok 4.3 (medium) (0.5299)
- **[PASS]** MiniMax-M2.7 (0.5272) > MiniMax-M2.5 (0.4699)

## Top 30 Models by Pure Benchmark-Mapped Score

| Rank | Model | Creator | Thinking | Final Score (100) | Raw Avg | Mode |
|---|---|---|---|---|---|---|
| 1 | `Claude Opus 5.6 (max)` | Anthropic | max | **100.00** | 0.9334 | PURE-MAP |
| 2 | `Claude Fable 5.2 (max)` | Anthropic | max | **99.94** | 0.8963 | PURE-MAP |
| 3 | `GPT-6.2 Astra (max)` | OpenAI | max | **97.65** | 0.8371 | PURE-MAP |
| 4 | `GPT-6.2 Astra (xhigh)` | OpenAI | xhigh | **97.63** | 0.8094 | PURE-MAP |
| 5 | `Claude Sonnet 5.6 (max)` | Anthropic | max | **97.08** | 0.8867 | PURE-MAP |
| 6 | `GPT-6.3 Astra (max)` | OpenAI | max | **96.99** | 0.8743 | PURE-MAP |
| 7 | `Claude Opus 5.6 (xhigh)` | Anthropic | xhigh | **96.98** | 0.9105 | PURE-MAP |
| 8 | `GPT-6.2 Astra (high)` | OpenAI | high | **96.39** | 0.7945 | PURE-MAP |
| 9 | `Claude Fable 5.2 (xhigh)` | Anthropic | xhigh | **96.08** | 0.8689 | PURE-MAP |
| 10 | `Claude Opus 5.6 (high)` | Anthropic | high | **96.03** | 0.9005 | PURE-MAP |
| 11 | `Gemini 4 Neon (xhigh)` | Google | xhigh | **95.79** | 0.8450 | PURE-MAP |
| 12 | `Claude Opus 5.6 (low)` | Anthropic | low | **94.91** | 0.8879 | PURE-MAP |
| 13 | `Claude Opus 5.6 (medium)` | Anthropic | medium | **94.87** | 0.8842 | PURE-MAP |
| 14 | `GPT-6.3 Astra (persistent)` | OpenAI | reasoning | **94.66** | 0.8718 | PURE-MAP |
| 15 | `Claude Fable 5.2 (high)` | Anthropic | high | **94.41** | 0.8565 | PURE-MAP |
| 16 | `Claude Sonnet 5.6 (xhigh)` | Anthropic | xhigh | **93.86** | 0.8638 | PURE-MAP |
| 17 | `Claude Opus 5.5 (max)` | Anthropic | max | **93.66** | 0.8161 | PURE-MAP |
| 18 | `Gemini 4 Neon (high)` | Google | high | **93.35** | 0.8307 | PURE-MAP |
| 19 | `GPT-6.2 Astra (medium)` | OpenAI | medium | **92.85** | 0.7528 | PURE-MAP |
| 20 | `Claude Sonnet 5.6 (high)` | Anthropic | high | **92.71** | 0.8502 | PURE-MAP |
| 21 | `GPT-6.2 Sol (max)` | OpenAI | max | **92.52** | 0.7981 | PURE-MAP |
| 22 | `GPT-6.3 Astra (xhigh)` | OpenAI | xhigh | **92.40** | 0.8609 | PURE-MAP |
| 23 | `Gemini Helium (xhigh)` | Google | xhigh | **91.70** | 0.8259 | PURE-MAP |
| 24 | `Gemini 4 Carbon (high)` | Google | high | **91.52** | 0.8303 | PURE-MAP |
| 25 | `GPT-6.3 Astra (high)` | OpenAI | high | **91.27** | 0.8508 | PURE-MAP |
| 26 | `GPT-6.2 Sol (xhigh)` | OpenAI | xhigh | **90.93** | 0.7512 | PURE-MAP |
| 27 | `Claude Fable 5.2 (medium)` | Anthropic | medium | **90.92** | 0.8224 | PURE-MAP |
| 28 | `GPT-6.1 Sol (max)` | OpenAI | max | **90.68** | 0.7875 | PURE-MAP |
| 29 | `Claude Opus 5.5 (xhigh)` | Anthropic | xhigh | **90.59** | 0.8121 | PURE-MAP |
| 30 | `Gemini 4 Neon (medium)` | Google | medium | **90.57** | 0.7928 | PURE-MAP |

## Top Genuine Residual Data Inversions

| Higher Model | Lower Model | Score Higher | Score Lower | Diff | Reason |
|---|---|---|---|---|---|
| `GLM-5` | `GLM-5.4 (high)` | 0.5270 | 0.7362 | -0.2092 | Rule 1: Series [Z_AI - GLM] version [GLM-5] Tier 1 (Flagship / Pro) > Tier 2 (Turbo / Air) [matching thinking reasoning] |
| `GLM-5` | `GLM-5.4 (low)` | 0.5270 | 0.7019 | -0.1748 | Rule 1: Series [Z_AI - GLM] version [GLM-5] Tier 1 (Flagship / Pro) > Tier 2 (Turbo / Air) [unmatched L:low < H:reasoning] |
| `Gemini Helium (low)` | `Gemini 4 Carbon (low)` | 0.7554 | 0.8660 | -0.1106 | Rule 2: Series [Google - Gemini] tier [Tier 2 (Pro)] 2025-01 > Gemini 4 Carbon [matching thinking low] |
| `Ling 3.2 Flash` | `Ling 3.3 Flash` | 0.7145 | 0.7900 | -0.0755 | Rule 2: Series [InclusionAI - Ling] tier [Tier 3 (Flash)] 2026-12 > 2025-01 [matching thinking reasoning] |
| `Gemini Helium (medium)` | `Gemini 4 Carbon (medium)` | 0.8281 | 0.8934 | -0.0653 | Rule 2: Series [Google - Gemini] tier [Tier 2 (Pro)] 2025-01 > Gemini 4 Carbon [matching thinking medium] |
| `GLM-5.2 (non-reasoning)` | `GLM-5.1 (non-reasoning)` | 0.3854 | 0.4503 | -0.0649 | Rule 2: Series [Z_AI - GLM] tier [Tier 1 (Flagship / Pro)] GLM-5.2 > GLM-5.1 [matching thinking non-reasoning] |
| `Muse Spark 1.1 (xhigh)` | `Muse Spark Open (xhigh)` | 0.6314 | 0.6861 | -0.0546 | Rule 2: Series [Meta - Muse] tier [Tier 2 (Spark)] Muse 1.1 > Muse 1.0 [matching thinking xhigh] |
| `Mistral Small 3.2` | `Mistral Small 3.1` | 0.1667 | 0.2160 | -0.0493 | Rule 2: Series [Mistral - Mistral] tier [Tier 3 (Small / 7B)] Mistral v3.2 > Mistral v3.1 [matching thinking standard] |
| `Mistral Small 4 (non-reasoning)` | `Mistral Small 3.1` | 0.1668 | 0.2160 | -0.0492 | Rule 2: Series [Mistral - Mistral] tier [Tier 3 (Small / 7B)] Mistral v4 > Mistral v3.1 [matching thinking non-reasoning] |
| `Ling-3.2-air` | `Ling 3.1 Flash 1019` | 0.6929 | 0.7395 | -0.0466 | Rule 2: Series [InclusionAI - Ling] tier [Tier 3 (Flash)] 2025-01 > Ling 3.1 [matching thinking reasoning] |
| `DeepSeek V4 Pro (max)` | `DeepSeek V4 Flash 0731 (max)` | 0.6119 | 0.6553 | -0.0434 | Rule 1: Series [DeepSeek - DeepSeek-V] version [DeepSeek V4] Tier 1 (Pro / Full) > Tier 2 (Flash) [matching thinking max] |
| `Mixtral 8x7B` | `Mistral Small (Sep)` | 0.0374 | 0.0803 | -0.0428 | Rule 1: Series [Mistral - Mistral] version [Mistral v1] Tier 2 (Medium) > Tier 3 (Small / 7B) [matching thinking standard] |
| `Gemini 2.5 Flash (Apr) (non-reasoning)` | `Gemini 2.5 Flash-Lite (Sep) (non-reasoning)` | 0.2071 | 0.2455 | -0.0383 | Rule 1: Series [Google - Gemini] version [Gemini 2.5] Tier 3 (Flash) > Tier 4 (Flash-Lite / Nano) [matching thinking non-reasoning] |
| `Gemini Helium (high)` | `Gemini 4 Carbon (high)` | 0.8769 | 0.9152 | -0.0382 | Rule 2: Series [Google - Gemini] tier [Tier 2 (Pro)] 2025-01 > Gemini 4 Carbon [matching thinking high] |
| `Claude 4 Opus (non-reasoning)` | `Claude 4 Sonnet (non-reasoning)` | 0.2414 | 0.2789 | -0.0374 | Rule 1: Series [Anthropic - Claude] version [Claude 4] Tier 2 (Opus) > Tier 3 (Sonnet) [matching thinking non-reasoning] |
| `DeepSeek V3.2 Exp` | `DeepSeek V3.1 Terminus` | 0.3730 | 0.4070 | -0.0341 | Rule 2: Series [DeepSeek - DeepSeek-V] tier [Tier 1 (Pro / Full)] DeepSeek V3.2 > DeepSeek V3.1 Terminus [matching thinking reasoning] |
| `Qwen4 35B A3B (high)` | `Qwen3.8 2.4T A95B` | 0.6679 | 0.7016 | -0.0337 | Rule 2: Series [Alibaba - Qwen] tier [Tier 2 (Plus / Ultra MoE)] 2026-12 > Qwen 3.8 [matching thinking high] |
| `Ling-3.2-air` | `Ling 3.1 Flash` | 0.6929 | 0.7248 | -0.0319 | Rule 2: Series [InclusionAI - Ling] tier [Tier 3 (Flash)] 2025-01 > Ling 3.1 [matching thinking reasoning] |
| `DeepSeek V4.1 Flash 1017 (high)` | `DeepSeek V4.1 Flash 1214 (high)` | 0.7273 | 0.7543 | -0.0270 | Rule 4: Same model [DeepSeek V4.1 Flash] newer date (1017 > 1214) [matching thinking high] |
| `Nemotron 3 Nano (non-reasoning)` | `NVIDIA Nemotron Nano 9B V2 (non-reasoning)` | 0.1487 | 0.1753 | -0.0266 | Rule 2: Series [NVIDIA - Nemotron] tier [Tier 3 (Nano 9B / 3 Nano / Lightning)] Nemotron 3 > Nemotron 2 [matching thinking non-reasoning] |
| `Qwen4 35B A3B (xhigh)` | `Qwen3.8 2.4T A95B` | 0.6763 | 0.7016 | -0.0253 | Rule 2: Series [Alibaba - Qwen] tier [Tier 2 (Plus / Ultra MoE)] 2026-12 > Qwen 3.8 [unmatched H:xhigh > L:reasoning] |
| `Ling 3.2 Flash` | `Ling 3.1 Flash 1019` | 0.7145 | 0.7395 | -0.0250 | Rule 2: Series [InclusionAI - Ling] tier [Tier 3 (Flash)] 2026-12 > Ling 3.1 [matching thinking reasoning] |
| `DeepSeek V4 Pro (max)` | `DeepSeek V4 Flash Vision (max)` | 0.6119 | 0.6352 | -0.0233 | Rule 1: Series [DeepSeek - DeepSeek-V] version [DeepSeek V4] Tier 1 (Pro / Full) > Tier 2 (Flash) [matching thinking max] |
| `Mistral Medium` | `Mistral Small (Sep)` | 0.0586 | 0.0803 | -0.0217 | Rule 1: Series [Mistral - Mistral] version [Mistral v1] Tier 2 (Medium) > Tier 3 (Small / 7B) [matching thinking standard] |
| `Kimi K3 (max)` | `Kimi K3.2 Flash (Max)` | 0.7727 | 0.7934 | -0.0207 | Rule 1: Series [Kimi - Kimi] version [Kimi K3] Tier 2 (Standard) > Tier 3 (Linear / Efficient) [matching thinking max] |
