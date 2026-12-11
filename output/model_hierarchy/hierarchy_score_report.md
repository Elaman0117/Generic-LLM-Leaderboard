# Model Hierarchy & Monotonic Scoring Diagnostic Report

- **Total Evaluated Models**: 755 (Catalog Total: 799)
- **Series Hierarchy Grids**: 101
- **Benchmarks Mapped**: 38
- **Primary Scoring Method**: Zero-Leakage Monotone Benchmark Mapping (`src/mapping.py`, ZERO Dykstra label-clamping)
- **Strict Curve Monotonicity**: `True` (min slope `0.0500` >= `0.05`)
- **Total Constraints Evaluated**: 3265
- **Pure-Mapping Concordance**: 3204 / 3265 (98.13%)
- **Residual Genuine Inversions**: 61
- **LOVO Held-Out Generalization**: 98.16% across 2768 held-out pairs (R0_raw=85.87%, R0_LOO=92.27%, R1=97.98%)
- **Optional Post-Projection Reference (Dykstra, NOT used in primary scores)**: 3265 / 3265 (100.00%, 0 violations, converged in 37 epochs)

## Constraint Distribution & Pure-Mapping Concordance by Rule
1. **Rule 1 (Tier Ordering within same series & version)**: 608/630 (96.51%)
2. **Rule 2 (Version Ordering within same series & tier)**: 2117/2149 (98.51%)
3. **Rule 3 (Thinking Level Ordering within same model)**: 434/437 (99.31%)
4. **Rule 4 (Date Snapshot Ordering within same model stem)**: 45/49 (91.84%)

## Multi-Round Mapping Progression (Pure Benchmark Scores)

| Round | Method | Satisfied / Total | Concordance | Inversions | Rule 1 | Rule 2 | Rule 3 | Rule 4 |
|---|---|---|---|---|---|---|---|---|
| `round_0a` | Raw Min-Max Mean | 2767/3265 | **84.75%** | 498 | 90.5% | 83.1% | 87.2% | 63.3% |
| `round_0b` | LOO Linear Calibration | 2987/3265 | **91.49%** | 278 | 93.5% | 91.4% | 92.2% | 61.2% |
| `round_1` | Stage-1 Unsupervised Monotone Calibration | 3187/3265 | **97.61%** | 78 | 94.9% | 98.4% | 98.6% | 89.8% |
| `round_2` | Regularized Benchmark Weight Optimization | 3191/3265 | **97.73%** | 74 | 95.2% | 98.4% | 98.9% | 91.8% |
| `round_3` | Joint Monotone Curve + Weight Optimization | 3203/3265 | **98.10%** | 62 | 96.0% | 98.6% | 99.3% | 93.9% |
| `round_4a` | Pseudo-Huber IRLS Robust Aggregation | 3196/3265 | **97.89%** | 69 | 95.2% | 98.5% | 99.5% | 91.8% |
| `round_4b` | Huber/IRLS + Margin-Annealed Refinement | 3204/3265 | **98.13%** | 61 | 96.5% | 98.5% | 99.3% | 91.8% |

## Leave-One-Vendor-Out (LOVO) Cross-Validation

| Held-Out Vendor | Models | Held-Out Constraints | R0 Raw | R0 LOO | R1 Unsup | R4 Held-Out | vs R0 LOO |
|---|---|---|---|---|---|---|---|
| OpenAI | 119 | 986 | 88.24% | 94.62% | 98.38% | **98.78%** | +4.16% |
| Google | 74 | 482 | 86.72% | 92.53% | 98.96% | **98.96%** | +6.43% |
| Anthropic | 65 | 410 | 90.49% | 96.34% | 99.27% | **99.27%** | +2.93% |
| Alibaba | 91 | 479 | 86.22% | 90.40% | 96.24% | **96.45%** | +6.05% |
| DeepSeek | 36 | 143 | 72.03% | 79.02% | 97.20% | **97.20%** | +18.18% |
| Meta | 28 | 52 | 78.85% | 82.69% | 96.15% | **96.15%** | +13.46% |
| SpaceXAI | 27 | 146 | 72.60% | 86.99% | 96.58% | **96.58%** | +9.59% |
| Z AI | 26 | 70 | 78.57% | 91.43% | 95.71% | **95.71%** | +4.29% |
| **TOTAL LOVO** | — | **2768** | **85.87%** | **92.27%** | **97.98%** | **98.16%** | **+5.89%** |

## Flagship Ordering Chains

- **[PASS]** GPT-6.2 Astra (max) (0.9779) > GPT-6 Astra (max) (0.8798) > GPT-6 Astra (xhigh) (0.8457) > GPT-6 Astra (high) (0.8325) > GPT-6 Astra (medium) (0.8162)
- **[PASS]** GPT-6.2 Sol (max) (0.9421) > GPT-6.1 Sol (max) (0.8959) > GPT-6 Sol (max) (0.8119) > GPT-5.6 Sol (max) (0.7560)
- **[PASS]** GPT-6.2 Astra (max) (0.9779) > GPT-6.2 Sol (max) (0.9421)
- **[PASS]** Gemini 4 Neon (xhigh) (0.9658) > Gemini 4 Neon (high) (0.9539) > Gemini 4 Neon (medium) (0.9230)
- **[PASS]** Gemini 4 Carbon (high) (0.9371) > Gemini 4 Carbon (medium) (0.9184) > Gemini 4 Carbon (low) (0.8824)
- **[PASS]** Gemini 4 Carbon (high) (0.9371) > Gemini 4 Argon (high) (0.8470)
- **[PASS]** Claude Fable 5.2 (max) (1.0000) > Claude Fable 5.1 (max) (0.8518) > Claude Fable 5 (0.7424)
- **[PASS]** Claude Opus 5.5 (max) (0.9229) > Claude Opus 5.5 (xhigh) (0.8967) > Claude Opus 5.5 (high) (0.8604) > Claude Opus 5.5 (medium) (0.8333)
- **[PASS]** Grok 4.3 (high) (0.5026) > Grok 4.3 (medium) (0.4985)
- **[PASS]** MiniMax-M2.7 (0.4836) > MiniMax-M2.5 (0.4464)

## Top 30 Models by Pure Benchmark-Mapped Score

| Rank | Model | Creator | Thinking | Final Score (100) | Raw Avg | Mode |
|---|---|---|---|---|---|---|
| 1 | `Claude Fable 5.2 (max)` | Anthropic | max | **100.00** | 0.9286 | PURE-MAP |
| 2 | `GPT-6.2 Astra (max)` | OpenAI | max | **97.79** | 0.8848 | PURE-MAP |
| 3 | `GPT-6.3 Astra (persistent)` | OpenAI | reasoning | **97.13** | 0.8837 | PURE-MAP |
| 4 | `GPT-6.2 Astra (xhigh)` | OpenAI | xhigh | **96.99** | 0.8549 | PURE-MAP |
| 5 | `GPT-6.3 Astra (max)` | OpenAI | max | **96.76** | 0.9046 | PURE-MAP |
| 6 | `Gemini 4 Neon (xhigh)` | Google | xhigh | **96.58** | 0.8668 | PURE-MAP |
| 7 | `Claude Fable 5.2 (xhigh)` | Anthropic | xhigh | **96.27** | 0.8923 | PURE-MAP |
| 8 | `GPT-6.2 Astra (high)` | OpenAI | high | **95.77** | 0.8407 | PURE-MAP |
| 9 | `Gemini 4 Neon (high)` | Google | high | **95.39** | 0.8692 | PURE-MAP |
| 10 | `GPT-6.3 Astra (xhigh)` | OpenAI | xhigh | **95.12** | 0.8838 | PURE-MAP |
| 11 | `Claude Fable 5.2 (high)` | Anthropic | high | **94.74** | 0.8810 | PURE-MAP |
| 12 | `GPT-6.2 Sol (max)` | OpenAI | max | **94.21** | 0.8314 | PURE-MAP |
| 13 | `GPT-6.3 Astra (high)` | OpenAI | high | **93.98** | 0.8736 | PURE-MAP |
| 14 | `Gemini 4 Carbon (high)` | Google | high | **93.71** | 0.8558 | PURE-MAP |
| 15 | `GPT-6.2 Astra (medium)` | OpenAI | medium | **92.35** | 0.8009 | PURE-MAP |
| 16 | `Gemini 4 Neon (medium)` | Google | medium | **92.30** | 0.8326 | PURE-MAP |
| 17 | `Claude Opus 5.5 (max)` | Anthropic | max | **92.29** | 0.8519 | PURE-MAP |
| 18 | `GPT-6.2 Sol (xhigh)` | OpenAI | xhigh | **92.16** | 0.7851 | PURE-MAP |
| 19 | `Gemini 4 Carbon (medium)` | Google | medium | **91.84** | 0.8495 | PURE-MAP |
| 20 | `GPT-6.3 Astra (medium)` | OpenAI | medium | **91.41** | 0.8405 | PURE-MAP |
| 21 | `GPT-6.2 Sol (high)` | OpenAI | high | **91.39** | 0.7724 | PURE-MAP |
| 22 | `Claude Fable 5.2 (medium)` | Anthropic | medium | **91.07** | 0.8491 | PURE-MAP |
| 23 | `Gemini 4 Hydrogen (xhigh)` | Google | xhigh | **91.02** | 0.8039 | PURE-MAP |
| 24 | `GPT-6.2 Sol (medium)` | OpenAI | medium | **89.70** | 0.7486 | PURE-MAP |
| 25 | `Claude Opus 5.5 (xhigh)` | Anthropic | xhigh | **89.67** | 0.8415 | PURE-MAP |
| 26 | `GPT-6.1 Sol (max)` | OpenAI | max | **89.59** | 0.8314 | PURE-MAP |
| 27 | `Claude Sonnet 5.5 (max)` | Anthropic | max | **89.34** | 0.8348 | PURE-MAP |
| 28 | `Claude Fable 5.2 (low)` | Anthropic | low | **88.92** | 0.8285 | PURE-MAP |
| 29 | `Gemini 4 Hydrogen (high)` | Google | high | **88.66** | 0.7887 | PURE-MAP |
| 30 | `Gemini 4 Carbon (low)` | Google | low | **88.24** | 0.7841 | PURE-MAP |

## Top Genuine Residual Data Inversions

| Higher Model | Lower Model | Score Higher | Score Lower | Diff | Reason |
|---|---|---|---|---|---|
| `GLM-5` | `GLM-5.4 (high)` | 0.5007 | 0.7383 | -0.2376 | Rule 1: Series [Z_AI - GLM] version [GLM-5] Tier 1 (Flagship / Pro) > Tier 2 (Turbo / Air) [matching thinking reasoning] |
| `GLM-5` | `GLM-5.4 (low)` | 0.5007 | 0.6860 | -0.1854 | Rule 1: Series [Z_AI - GLM] version [GLM-5] Tier 1 (Flagship / Pro) > Tier 2 (Turbo / Air) [unmatched L:low < H:reasoning] |
| `GLM-5.2 (non-reasoning)` | `GLM-5.1 (non-reasoning)` | 0.3619 | 0.4283 | -0.0664 | Rule 2: Series [Z_AI - GLM] tier [Tier 1 (Flagship / Pro)] GLM-5.2 > GLM-5.1 [matching thinking non-reasoning] |
| `Mistral Small 4 (non-reasoning)` | `Mistral Small 3.1` | 0.1607 | 0.2245 | -0.0637 | Rule 2: Series [Mistral - Mistral] tier [Tier 3 (Small / 7B)] Mistral v4 > Mistral v3.1 [matching thinking non-reasoning] |
| `Mistral Small 3.2` | `Mistral Small 3.1` | 0.1707 | 0.2245 | -0.0538 | Rule 2: Series [Mistral - Mistral] tier [Tier 3 (Small / 7B)] Mistral v3.2 > Mistral v3.1 [matching thinking standard] |
| `Muse Spark 1.1 (xhigh)` | `Muse Spark Open (xhigh)` | 0.5972 | 0.6492 | -0.0521 | Rule 2: Series [Meta - Muse] tier [Tier 2 (Spark)] Muse 1.1 > Muse 1.0 [matching thinking xhigh] |
| `Mixtral 8x7B` | `Mistral Small (Sep)` | 0.0374 | 0.0778 | -0.0404 | Rule 1: Series [Mistral - Mistral] version [Mistral v1] Tier 2 (Medium) > Tier 3 (Small / 7B) [matching thinking standard] |
| `Ling-3.2-air` | `Ling 3.1 Flash 1019` | 0.6589 | 0.6987 | -0.0398 | Rule 2: Series [InclusionAI - Ling] tier [Tier 3 (Flash)] 2025-01 > Ling 3.1 [matching thinking reasoning] |
| `Gemini 2.5 Flash (Apr) (non-reasoning)` | `Gemini 2.5 Flash-Lite (Sep) (non-reasoning)` | 0.1964 | 0.2339 | -0.0375 | Rule 1: Series [Google - Gemini] version [Gemini 2.5] Tier 3 (Flash) > Tier 4 (Flash-Lite / Nano) [matching thinking non-reasoning] |
| `DeepSeek V4 Pro (max)` | `DeepSeek V4 Flash 0731 (max)` | 0.5806 | 0.6167 | -0.0361 | Rule 1: Series [DeepSeek - DeepSeek-V] version [DeepSeek V4] Tier 1 (Pro / Full) > Tier 2 (Flash) [matching thinking max] |
| `Claude 4 Opus (non-reasoning)` | `Claude 4 Sonnet (non-reasoning)` | 0.2313 | 0.2644 | -0.0332 | Rule 1: Series [Anthropic - Claude] version [Claude 4] Tier 2 (Opus) > Tier 3 (Sonnet) [matching thinking non-reasoning] |
| `DeepSeek V3.2 Exp` | `DeepSeek V3.1 Terminus` | 0.3571 | 0.3874 | -0.0303 | Rule 2: Series [DeepSeek - DeepSeek-V] tier [Tier 1 (Pro / Full)] DeepSeek V3.2 > DeepSeek V3.1 Terminus [matching thinking reasoning] |
| `Nemotron 3 Nano (non-reasoning)` | `NVIDIA Nemotron Nano 9B V2 (non-reasoning)` | 0.1416 | 0.1687 | -0.0271 | Rule 2: Series [NVIDIA - Nemotron] tier [Tier 3 (Nano 9B / 3 Nano / Lightning)] Nemotron 3 > Nemotron 2 [matching thinking non-reasoning] |
| `Qwen4 35B A3B (xhigh)` | `Qwen3.8 2.4T A95B` | 0.6424 | 0.6668 | -0.0244 | Rule 2: Series [Alibaba - Qwen] tier [Tier 2 (Plus / Ultra MoE)] 2026-12 > Qwen 3.8 [unmatched H:xhigh > L:reasoning] |
| `Qwen4 35B A3B (high)` | `Qwen3.8 2.4T A95B` | 0.6438 | 0.6668 | -0.0229 | Rule 2: Series [Alibaba - Qwen] tier [Tier 2 (Plus / Ultra MoE)] 2026-12 > Qwen 3.8 [matching thinking high] |
| `DeepSeek V4 Pro (max)` | `DeepSeek V4 Flash Vision (max)` | 0.5806 | 0.6014 | -0.0207 | Rule 1: Series [DeepSeek - DeepSeek-V] version [DeepSeek V4] Tier 1 (Pro / Full) > Tier 2 (Flash) [matching thinking max] |
| `Mistral Medium` | `Mistral Small (Sep)` | 0.0573 | 0.0778 | -0.0205 | Rule 1: Series [Mistral - Mistral] version [Mistral v1] Tier 2 (Medium) > Tier 3 (Small / 7B) [matching thinking standard] |
| `Qwen3 30B` | `Qwen3 14B` | 0.1882 | 0.2084 | -0.0202 | Rule 1: Series [Alibaba - Qwen] version [Qwen 3] Tier 5 (MoE Mid: 35B-30B A3B) > Tier 6 (Small: 14B-4B) [matching thinking reasoning] |
| `DeepSeek R1 Distill Llama 70B` | `DeepSeek R1 Distill Qwen 14B` | 0.1094 | 0.1287 | -0.0193 | Rule 1: Series [DeepSeek - DeepSeek-R] version [DeepSeek R1] Tier 2 (Distill 70B / 32B) > Tier 3 (Distill 14B / 8B / 1.5B) [matching thinking reasoning] |
| `Grok 4.3 (high)` | `Grok 4.20 0309 v2` | 0.5026 | 0.5209 | -0.0183 | Rule 2: Series [SpaceXAI - Grok] tier [Tier 1 (Full / Flagship)] Grok 4.3 > Grok 4.20 [matching thinking high] |
| `Nova 2.0 Omni (medium)` | `Nova 2.0 Lite (medium)` | 0.2904 | 0.3083 | -0.0179 | Rule 1: Series [Amazon - Nova] version [Nova 2.0] Tier 1 (Omni / Pro / Premier) > Tier 2 (Lite) [matching thinking medium] |
| `GPT-5.1 Codex (high)` | `GPT-5 Codex (high)` | 0.4471 | 0.4627 | -0.0156 | Rule 2: Series [OpenAI - GPT-Codex] tier [Tier 1 (Codex)] GPT-5.1 > GPT-5 [matching thinking high] |
| `Qwen4 35B A3B (xhigh)` | `Qwen3.8-Flash-Next` | 0.6424 | 0.6566 | -0.0142 | Rule 2: Series [Alibaba - Qwen] tier [Tier 2 (Plus / Ultra MoE)] 2026-12 > Qwen 3.8 [unmatched H:xhigh > L:reasoning] |
| `Gemini 1.5 Pro (May)` | `Gemini 1.5 Flash (Sep)` | 0.0952 | 0.1091 | -0.0139 | Rule 1: Series [Google - Gemini] version [Gemini 1.5] Tier 2 (Pro) > Tier 3 (Flash) [matching thinking standard] |
| `GPT-6.2 Astra (high)` | `GPT-6.3 Astra (persistent)` | 0.9577 | 0.9713 | -0.0136 | Rule 2: Series [OpenAI - GPT] tier [Tier 1 (Astra / Pro)] GPT-6.2 > GPT-6 [matching thinking high] |
