# Model Hierarchy & Monotonic Scoring Diagnostic Report

- **Total Evaluated Models**: 760 (Catalog Total: 806)
- **Series Hierarchy Grids**: 103
- **Benchmarks Mapped**: 38
- **Primary Scoring Method**: Zero-Leakage Monotone Benchmark Mapping (`src/mapping.py`, ZERO Dykstra label-clamping)
- **Strict Curve Monotonicity**: `True` (min slope `0.0500` >= `0.05`)
- **Total Constraints Evaluated**: 3286
- **Pure-Mapping Concordance**: 3221 / 3286 (98.02%)
- **Residual Genuine Inversions**: 65
- **LOVO Held-Out Generalization**: 98.22% across 2703 held-out pairs (R0_raw=85.94%, R0_LOO=92.23%, R1=97.89%)
- **Optional Post-Projection Reference (Dykstra, NOT used in primary scores)**: 3286 / 3286 (100.00%, 0 violations, converged in 32 epochs)

## Constraint Distribution & Pure-Mapping Concordance by Rule
1. **Rule 1 (Tier Ordering within same series & version)**: 608/630 (96.51%)
2. **Rule 2 (Version Ordering within same series & tier)**: 2133/2165 (98.52%)
3. **Rule 3 (Thinking Level Ordering within same model)**: 434/438 (99.09%)
4. **Rule 4 (Date Snapshot Ordering within same model stem)**: 46/53 (86.79%)

## Multi-Round Mapping Progression (Pure Benchmark Scores)

| Round | Method | Satisfied / Total | Concordance | Inversions | Rule 1 | Rule 2 | Rule 3 | Rule 4 |
|---|---|---|---|---|---|---|---|---|
| `round_0a` | Raw Min-Max Mean | 2784/3286 | **84.72%** | 502 | 90.5% | 83.1% | 87.0% | 62.3% |
| `round_0b` | LOO Linear Calibration | 3006/3286 | **91.48%** | 280 | 93.5% | 91.4% | 92.5% | 62.3% |
| `round_1` | Stage-1 Unsupervised Monotone Calibration | 3204/3286 | **97.50%** | 82 | 94.9% | 98.4% | 98.6% | 83.0% |
| `round_2` | Regularized Benchmark Weight Optimization | 3210/3286 | **97.69%** | 76 | 95.2% | 98.5% | 98.9% | 84.9% |
| `round_3` | Joint Monotone Curve + Weight Optimization | 3219/3286 | **97.96%** | 67 | 96.0% | 98.6% | 99.1% | 86.8% |
| `round_4a` | Pseudo-Huber IRLS Robust Aggregation | 3214/3286 | **97.81%** | 72 | 95.4% | 98.6% | 99.1% | 84.9% |
| `round_4b` | Huber/IRLS + Margin-Annealed Refinement | 3221/3286 | **98.02%** | 65 | 96.5% | 98.5% | 99.1% | 86.8% |

## Leave-One-Vendor-Out (LOVO) Cross-Validation

| Held-Out Vendor | Models | Held-Out Constraints | R0 Raw | R0 LOO | R1 Unsup | R4 Held-Out | vs R0 LOO |
|---|---|---|---|---|---|---|---|
| OpenAI | 119 | 986 | 88.03% | 94.42% | 98.38% | **99.39%** | +4.97% |
| Google | 74 | 482 | 86.72% | 92.53% | 98.96% | **98.96%** | +6.43% |
| Anthropic | 65 | 410 | 90.49% | 96.34% | 99.27% | **99.02%** | +2.68% |
| Alibaba | 91 | 479 | 86.22% | 90.40% | 96.24% | **96.66%** | +6.26% |
| DeepSeek | 38 | 148 | 71.62% | 79.05% | 94.59% | **94.59%** | +15.54% |
| Meta | 28 | 52 | 78.85% | 84.62% | 96.15% | **94.23%** | +9.62% |
| SpaceXAI | 27 | 146 | 72.60% | 86.99% | 96.58% | **95.89%** | +8.90% |
| **TOTAL LOVO** | — | **2703** | **85.94%** | **92.23%** | **97.89%** | **98.22%** | **+5.99%** |

## Flagship Ordering Chains

- **[PASS]** GPT-6.2 Astra (max) (0.9538) > GPT-6 Astra (max) (0.8784) > GPT-6 Astra (xhigh) (0.8463) > GPT-6 Astra (high) (0.8349) > GPT-6 Astra (medium) (0.8181)
- **[PASS]** GPT-6.2 Sol (max) (0.9238) > GPT-6.1 Sol (max) (0.8919) > GPT-6 Sol (max) (0.8133) > GPT-5.6 Sol (max) (0.7821)
- **[PASS]** GPT-6.2 Astra (max) (0.9538) > GPT-6.2 Sol (max) (0.9238)
- **[PASS]** Gemini 4 Neon (xhigh) (0.9449) > Gemini 4 Neon (high) (0.9274) > Gemini 4 Neon (medium) (0.9028)
- **[PASS]** Gemini 4 Carbon (high) (0.9108) > Gemini 4 Carbon (medium) (0.8919) > Gemini 4 Carbon (low) (0.8570)
- **[PASS]** Gemini 4 Carbon (high) (0.9108) > Gemini 4 Argon (high) (0.8612)
- **[PASS]** Claude Fable 5.2 (max) (1.0000) > Claude Fable 5.1 (max) (0.8697) > Claude Fable 5 (0.7663)
- **[PASS]** Claude Opus 5.5 (max) (0.9379) > Claude Opus 5.5 (xhigh) (0.9090) > Claude Opus 5.5 (high) (0.8668) > Claude Opus 5.5 (medium) (0.8421)
- **[PASS]** Grok 4.3 (high) (0.5281) > Grok 4.3 (medium) (0.5210)
- **[PASS]** MiniMax-M2.7 (0.5046) > MiniMax-M2.5 (0.4587)

## Top 30 Models by Pure Benchmark-Mapped Score

| Rank | Model | Creator | Thinking | Final Score (100) | Raw Avg | Mode |
|---|---|---|---|---|---|---|
| 1 | `Claude Fable 5.2 (max)` | Anthropic | max | **100.00** | 0.9261 | PURE-MAP |
| 2 | `Claude Fable 5.2 (xhigh)` | Anthropic | xhigh | **96.28** | 0.8925 | PURE-MAP |
| 3 | `GPT-6.3 Astra (max)` | OpenAI | max | **96.08** | 0.8999 | PURE-MAP |
| 4 | `GPT-6.2 Astra (max)` | OpenAI | max | **95.38** | 0.8793 | PURE-MAP |
| 5 | `GPT-6.2 Astra (xhigh)` | OpenAI | xhigh | **94.96** | 0.8549 | PURE-MAP |
| 6 | `Gemini 4 Neon (xhigh)` | Google | xhigh | **94.49** | 0.8651 | PURE-MAP |
| 7 | `Claude Fable 5.2 (high)` | Anthropic | high | **94.46** | 0.8812 | PURE-MAP |
| 8 | `GPT-6.2 Astra (high)` | OpenAI | high | **93.94** | 0.8407 | PURE-MAP |
| 9 | `Claude Opus 5.5 (max)` | Anthropic | max | **93.79** | 0.8494 | PURE-MAP |
| 10 | `GPT-6.3 Astra (persistent)` | OpenAI | reasoning | **92.95** | 0.8839 | PURE-MAP |
| 11 | `Gemini 4 Neon (high)` | Google | high | **92.74** | 0.8696 | PURE-MAP |
| 12 | `GPT-6.2 Sol (max)` | OpenAI | max | **92.38** | 0.8312 | PURE-MAP |
| 13 | `GPT-6.3 Astra (xhigh)` | OpenAI | xhigh | **91.76** | 0.8839 | PURE-MAP |
| 14 | `Claude Fable 5.2 (medium)` | Anthropic | medium | **91.15** | 0.8493 | PURE-MAP |
| 15 | `Gemini 4 Carbon (high)` | Google | high | **91.08** | 0.8543 | PURE-MAP |
| 16 | `Claude Opus 5.5 (xhigh)` | Anthropic | xhigh | **90.90** | 0.8416 | PURE-MAP |
| 17 | `GPT-6.2 Astra (medium)` | OpenAI | medium | **90.65** | 0.8011 | PURE-MAP |
| 18 | `GPT-6.3 Astra (high)` | OpenAI | high | **90.57** | 0.8737 | PURE-MAP |
| 19 | `GPT-6.2 Sol (xhigh)` | OpenAI | xhigh | **90.47** | 0.7853 | PURE-MAP |
| 20 | `Gemini 4 Neon (medium)` | Google | medium | **90.28** | 0.8334 | PURE-MAP |
| 21 | `Claude Sonnet 5.5 (max)` | Anthropic | max | **89.83** | 0.8320 | PURE-MAP |
| 22 | `GPT-6.2 Sol (high)` | OpenAI | high | **89.71** | 0.7726 | PURE-MAP |
| 23 | `Gemini 4 Carbon (medium)` | Google | medium | **89.19** | 0.8496 | PURE-MAP |
| 24 | `GPT-6.1 Sol (max)` | OpenAI | max | **89.19** | 0.8311 | PURE-MAP |
| 25 | `Claude Fable 5.2 (low)` | Anthropic | low | **88.69** | 0.8287 | PURE-MAP |
| 26 | `Gemini 4 Hydrogen (xhigh)` | Google | xhigh | **88.10** | 0.8002 | PURE-MAP |
| 27 | `GPT-6 Astra (max)` | OpenAI | max | **87.84** | 0.8497 | PURE-MAP |
| 28 | `GPT-6.3 Astra (medium)` | OpenAI | medium | **87.79** | 0.8405 | PURE-MAP |
| 29 | `GPT-6.2 Sol (medium)` | OpenAI | medium | **87.77** | 0.7488 | PURE-MAP |
| 30 | `Claude Fable 5.1 (max)` | Anthropic | max | **86.97** | 0.7867 | PURE-MAP |

## Top Genuine Residual Data Inversions

| Higher Model | Lower Model | Score Higher | Score Lower | Diff | Reason |
|---|---|---|---|---|---|
| `GLM-5` | `GLM-5.4 (high)` | 0.5183 | 0.7146 | -0.1964 | Rule 1: Series [Z_AI - GLM] version [GLM-5] Tier 1 (Flagship / Pro) > Tier 2 (Turbo / Air) [matching thinking reasoning] |
| `GLM-5` | `GLM-5.4 (low)` | 0.5183 | 0.6818 | -0.1635 | Rule 1: Series [Z_AI - GLM] version [GLM-5] Tier 1 (Flagship / Pro) > Tier 2 (Turbo / Air) [unmatched L:low < H:reasoning] |
| `GLM-5.2 (non-reasoning)` | `GLM-5.1 (non-reasoning)` | 0.3727 | 0.4426 | -0.0699 | Rule 2: Series [Z_AI - GLM] tier [Tier 1 (Flagship / Pro)] GLM-5.2 > GLM-5.1 [matching thinking non-reasoning] |
| `Mistral Small 4 (non-reasoning)` | `Mistral Small 3.1` | 0.1643 | 0.2322 | -0.0679 | Rule 2: Series [Mistral - Mistral] tier [Tier 3 (Small / 7B)] Mistral v4 > Mistral v3.1 [matching thinking non-reasoning] |
| `Mistral Small 3.2` | `Mistral Small 3.1` | 0.1747 | 0.2322 | -0.0575 | Rule 2: Series [Mistral - Mistral] tier [Tier 3 (Small / 7B)] Mistral v3.2 > Mistral v3.1 [matching thinking standard] |
| `Muse Spark 1.1 (xhigh)` | `Muse Spark Open (xhigh)` | 0.6132 | 0.6684 | -0.0552 | Rule 2: Series [Meta - Muse] tier [Tier 2 (Spark)] Muse 1.1 > Muse 1.0 [matching thinking xhigh] |
| `Ling-3.2-air` | `Ling 3.1 Flash 1019` | 0.6721 | 0.7178 | -0.0456 | Rule 2: Series [InclusionAI - Ling] tier [Tier 3 (Flash)] 2025-01 > Ling 3.1 [matching thinking reasoning] |
| `Mixtral 8x7B` | `Mistral Small (Sep)` | 0.0369 | 0.0786 | -0.0418 | Rule 1: Series [Mistral - Mistral] version [Mistral v1] Tier 2 (Medium) > Tier 3 (Small / 7B) [matching thinking standard] |
| `DeepSeek V4.1 Flash 1017 (high)` | `DeepSeek V4.1 Flash 1214 (high)` | 0.7004 | 0.7408 | -0.0404 | Rule 4: Same model [DeepSeek V4.1 Flash] newer date (1017 > 1214) [matching thinking high] |
| `Gemini 2.5 Flash (Apr) (non-reasoning)` | `Gemini 2.5 Flash-Lite (Sep) (non-reasoning)` | 0.2017 | 0.2396 | -0.0379 | Rule 1: Series [Google - Gemini] version [Gemini 2.5] Tier 3 (Flash) > Tier 4 (Flash-Lite / Nano) [matching thinking non-reasoning] |
| `DeepSeek V4 Pro (max)` | `DeepSeek V4 Flash 0731 (max)` | 0.6056 | 0.6421 | -0.0365 | Rule 1: Series [DeepSeek - DeepSeek-V] version [DeepSeek V4] Tier 1 (Pro / Full) > Tier 2 (Flash) [matching thinking max] |
| `Claude 4 Opus (non-reasoning)` | `Claude 4 Sonnet (non-reasoning)` | 0.2373 | 0.2733 | -0.0360 | Rule 1: Series [Anthropic - Claude] version [Claude 4] Tier 2 (Opus) > Tier 3 (Sonnet) [matching thinking non-reasoning] |
| `DeepSeek V3.2 Exp` | `DeepSeek V3.1 Terminus` | 0.3667 | 0.4020 | -0.0353 | Rule 2: Series [DeepSeek - DeepSeek-V] tier [Tier 1 (Pro / Full)] DeepSeek V3.2 > DeepSeek V3.1 Terminus [matching thinking reasoning] |
| `Ling-3.2-air` | `Ling 3.1 Flash` | 0.6721 | 0.7053 | -0.0332 | Rule 2: Series [InclusionAI - Ling] tier [Tier 3 (Flash)] 2025-01 > Ling 3.1 [matching thinking reasoning] |
| `Qwen4 35B A3B (xhigh)` | `Qwen3.8 2.4T A95B` | 0.6531 | 0.6859 | -0.0328 | Rule 2: Series [Alibaba - Qwen] tier [Tier 2 (Plus / Ultra MoE)] 2026-12 > Qwen 3.8 [unmatched H:xhigh > L:reasoning] |
| `Qwen4 35B A3B (high)` | `Qwen3.8 2.4T A95B` | 0.6536 | 0.6859 | -0.0323 | Rule 2: Series [Alibaba - Qwen] tier [Tier 2 (Plus / Ultra MoE)] 2026-12 > Qwen 3.8 [matching thinking high] |
| `Nemotron 3 Nano (non-reasoning)` | `NVIDIA Nemotron Nano 9B V2 (non-reasoning)` | 0.1424 | 0.1721 | -0.0297 | Rule 2: Series [NVIDIA - Nemotron] tier [Tier 3 (Nano 9B / 3 Nano / Lightning)] Nemotron 3 > Nemotron 2 [matching thinking non-reasoning] |
| `Mistral Medium` | `Mistral Small (Sep)` | 0.0575 | 0.0786 | -0.0212 | Rule 1: Series [Mistral - Mistral] version [Mistral v1] Tier 2 (Medium) > Tier 3 (Small / 7B) [matching thinking standard] |
| `Qwen3 30B` | `Qwen3 14B` | 0.1932 | 0.2141 | -0.0210 | Rule 1: Series [Alibaba - Qwen] version [Qwen 3] Tier 5 (MoE Mid: 35B-30B A3B) > Tier 6 (Small: 14B-4B) [matching thinking reasoning] |
| `DeepSeek R1 Distill Llama 70B` | `DeepSeek R1 Distill Qwen 14B` | 0.1115 | 0.1318 | -0.0203 | Rule 1: Series [DeepSeek - DeepSeek-R] version [DeepSeek R1] Tier 2 (Distill 70B / 32B) > Tier 3 (Distill 14B / 8B / 1.5B) [matching thinking reasoning] |
| `Qwen4 35B A3B (xhigh)` | `Qwen3.8-Flash-Next` | 0.6531 | 0.6717 | -0.0187 | Rule 2: Series [Alibaba - Qwen] tier [Tier 2 (Plus / Ultra MoE)] 2026-12 > Qwen 3.8 [unmatched H:xhigh > L:reasoning] |
| `Grok 4.3 (high)` | `Grok 4.20 0309 v2` | 0.5281 | 0.5464 | -0.0183 | Rule 2: Series [SpaceXAI - Grok] tier [Tier 1 (Full / Flagship)] Grok 4.3 > Grok 4.20 [matching thinking high] |
| `Qwen4 35B A3B (high)` | `Qwen3.8-Flash-Next` | 0.6536 | 0.6717 | -0.0181 | Rule 2: Series [Alibaba - Qwen] tier [Tier 2 (Plus / Ultra MoE)] 2026-12 > Qwen 3.8 [matching thinking high] |
| `Nova 2.0 Omni (medium)` | `Nova 2.0 Lite (medium)` | 0.3029 | 0.3210 | -0.0181 | Rule 1: Series [Amazon - Nova] version [Nova 2.0] Tier 1 (Omni / Pro / Premier) > Tier 2 (Lite) [matching thinking medium] |
| `DeepSeek V4 Pro (max)` | `DeepSeek V4 Flash Vision (max)` | 0.6056 | 0.6219 | -0.0163 | Rule 1: Series [DeepSeek - DeepSeek-V] version [DeepSeek V4] Tier 1 (Pro / Full) > Tier 2 (Flash) [matching thinking max] |
