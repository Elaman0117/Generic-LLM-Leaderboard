# Model Hierarchy & Monotonic Scoring Diagnostic Report

- **Total Evaluated Models**: 733 (Catalog Total: 775)
- **Series Hierarchy Grids**: 100
- **Benchmarks Mapped**: 38
- **Primary Scoring Method**: Zero-Leakage Monotone Benchmark Mapping (`src/mapping.py`, ZERO Dykstra label-clamping)
- **Strict Curve Monotonicity**: `True` (min slope `0.0500` >= `0.05`)
- **Total Constraints Evaluated**: 3154
- **Pure-Mapping Concordance**: 3102 / 3154 (98.35%)
- **Residual Genuine Inversions**: 52
- **LOVO Held-Out Generalization**: 98.55% across 2697 held-out pairs (R0_raw=86.50%, R0_LOO=93.03%, R1=98.33%)
- **Optional Post-Projection Reference (Dykstra, NOT used in primary scores)**: 3154 / 3154 (100.00%, 0 violations, converged in 12 epochs)

## Constraint Distribution & Pure-Mapping Concordance by Rule
1. **Rule 1 (Tier Ordering within same series & version)**: 587/608 (96.55%)
2. **Rule 2 (Version Ordering within same series & tier)**: 2061/2089 (98.66%)
3. **Rule 3 (Thinking Level Ordering within same model)**: 407/408 (99.75%)
4. **Rule 4 (Date Snapshot Ordering within same model stem)**: 47/49 (95.92%)

## Multi-Round Mapping Progression (Pure Benchmark Scores)

| Round | Method | Satisfied / Total | Concordance | Inversions | Rule 1 | Rule 2 | Rule 3 | Rule 4 |
|---|---|---|---|---|---|---|---|---|
| `round_0a` | Raw Min-Max Mean | 2692/3154 | **85.35%** | 462 | 90.1% | 84.2% | 86.8% | 63.3% |
| `round_0b` | LOO Linear Calibration | 2905/3154 | **92.11%** | 249 | 93.4% | 92.4% | 92.2% | 61.2% |
| `round_1` | Stage-1 Unsupervised Monotone Calibration | 3088/3154 | **97.91%** | 66 | 95.1% | 98.7% | 99.0% | 89.8% |
| `round_2` | Regularized Benchmark Weight Optimization | 3093/3154 | **98.07%** | 61 | 95.2% | 98.8% | 99.3% | 91.8% |
| `round_3` | Joint Monotone Curve + Weight Optimization | 3098/3154 | **98.22%** | 56 | 96.1% | 98.7% | 99.5% | 93.9% |
| `round_4a` | Pseudo-Huber IRLS Robust Aggregation | 3090/3154 | **97.97%** | 64 | 95.1% | 98.6% | 99.8% | 91.8% |
| `round_4b` | Huber/IRLS + Margin-Annealed Refinement | 3102/3154 | **98.35%** | 52 | 96.5% | 98.7% | 99.8% | 95.9% |

## Leave-One-Vendor-Out (LOVO) Cross-Validation

| Held-Out Vendor | Models | Held-Out Constraints | R0 Raw | R0 LOO | R1 Unsup | R4 Held-Out | vs R0 LOO |
|---|---|---|---|---|---|---|---|
| OpenAI | 113 | 948 | 89.03% | 95.36% | 99.05% | **99.37%** | +4.01% |
| Google | 74 | 482 | 86.72% | 92.53% | 98.96% | **98.76%** | +6.22% |
| Anthropic | 65 | 410 | 90.73% | 96.34% | 99.27% | **99.02%** | +2.68% |
| Alibaba | 88 | 459 | 87.80% | 92.16% | 96.51% | **97.39%** | +5.23% |
| DeepSeek | 36 | 143 | 72.03% | 79.02% | 97.20% | **97.20%** | +18.18% |
| Meta | 27 | 46 | 84.78% | 91.30% | 95.65% | **95.65%** | +4.35% |
| SpaceXAI | 27 | 146 | 72.60% | 87.67% | 96.58% | **97.26%** | +9.59% |
| Z AI | 23 | 63 | 76.19% | 92.06% | 98.41% | **98.41%** | +6.35% |
| **TOTAL LOVO** | — | **2697** | **86.50%** | **93.03%** | **98.33%** | **98.55%** | **+5.52%** |

## Flagship Ordering Chains

- **[PASS]** GPT-6.2 Astra (max) (0.9841) > GPT-6 Astra (max) (0.8758) > GPT-6 Astra (xhigh) (0.8454) > GPT-6 Astra (high) (0.8310) > GPT-6 Astra (medium) (0.8147)
- **[PASS]** GPT-6.2 Sol (max) (0.9495) > GPT-6.1 Sol (max) (0.8932) > GPT-6 Sol (max) (0.8112) > GPT-5.6 Sol (max) (0.7515)
- **[PASS]** GPT-6.2 Astra (max) (0.9841) > GPT-6.2 Sol (max) (0.9495)
- **[PASS]** Gemini 4 Neon (xhigh) (0.9624) > Gemini 4 Neon (high) (0.9537) > Gemini 4 Neon (medium) (0.9256)
- **[PASS]** Gemini 4 Carbon (high) (0.9443) > Gemini 4 Carbon (medium) (0.9269) > Gemini 4 Carbon (low) (0.8925)
- **[PASS]** Gemini 4 Carbon (high) (0.9443) > Gemini 4 Argon (high) (0.8462)
- **[PASS]** Claude Fable 5.2 (max) (1.0000) > Claude Fable 5.1 (max) (0.8519) > Claude Fable 5 (0.7362)
- **[PASS]** Claude Opus 5.5 (max) (0.9205) > Claude Opus 5.5 (xhigh) (0.9002) > Claude Opus 5.5 (high) (0.8647) > Claude Opus 5.5 (medium) (0.8359)
- **[PASS]** Grok 4.3 (high) (0.4923) > Grok 4.3 (medium) (0.4866)
- **[PASS]** MiniMax-M2.7 (0.4715) > MiniMax-M2.5 (0.4333)

## Top 30 Models by Pure Benchmark-Mapped Score

| Rank | Model | Creator | Thinking | Final Score (100) | Raw Avg | Mode |
|---|---|---|---|---|---|---|
| 1 | `Claude Fable 5.2 (max)` | Anthropic | max | **100.00** | 0.9319 | PURE-MAP |
| 2 | `GPT-6.2 Astra (max)` | OpenAI | max | **98.41** | 0.8904 | PURE-MAP |
| 3 | `Claude Fable 5.2 (xhigh)` | Anthropic | xhigh | **96.61** | 0.8951 | PURE-MAP |
| 4 | `GPT-6.2 Astra (xhigh)` | OpenAI | xhigh | **96.37** | 0.8599 | PURE-MAP |
| 5 | `Gemini 4 Neon (xhigh)` | Google | xhigh | **96.24** | 0.8705 | PURE-MAP |
| 6 | `Gemini 4 Neon (high)` | Google | high | **95.37** | 0.8712 | PURE-MAP |
| 7 | `GPT-6.2 Astra (high)` | OpenAI | high | **95.25** | 0.8458 | PURE-MAP |
| 8 | `GPT-6.2 Sol (max)` | OpenAI | max | **94.95** | 0.8343 | PURE-MAP |
| 9 | `Claude Fable 5.2 (high)` | Anthropic | high | **94.94** | 0.8840 | PURE-MAP |
| 10 | `Gemini 4 Carbon (high)` | Google | high | **94.43** | 0.8590 | PURE-MAP |
| 11 | `Gemini 4 Carbon (medium)` | Google | medium | **92.69** | 0.8506 | PURE-MAP |
| 12 | `Gemini 4 Neon (medium)` | Google | medium | **92.56** | 0.8343 | PURE-MAP |
| 13 | `Claude Opus 5.5 (max)` | Anthropic | max | **92.05** | 0.8530 | PURE-MAP |
| 14 | `GPT-6.2 Astra (medium)` | OpenAI | medium | **91.97** | 0.8043 | PURE-MAP |
| 15 | `GPT-6.2 Sol (xhigh)` | OpenAI | xhigh | **91.87** | 0.7889 | PURE-MAP |
| 16 | `Gemini 4 Hydrogen (xhigh)` | Google | xhigh | **91.43** | 0.8053 | PURE-MAP |
| 17 | `Claude Fable 5.2 (medium)` | Anthropic | medium | **91.25** | 0.8522 | PURE-MAP |
| 18 | `GPT-6.2 Sol (high)` | OpenAI | high | **91.17** | 0.7761 | PURE-MAP |
| 19 | `Claude Opus 5.5 (xhigh)` | Anthropic | xhigh | **90.02** | 0.8423 | PURE-MAP |
| 20 | `GPT-6.2 Sol (medium)` | OpenAI | medium | **89.65** | 0.7515 | PURE-MAP |
| 21 | `Claude Sonnet 5.5 (max)` | Anthropic | max | **89.37** | 0.8364 | PURE-MAP |
| 22 | `GPT-6.1 Sol (max)` | OpenAI | max | **89.32** | 0.8331 | PURE-MAP |
| 23 | `Gemini 4 Carbon (low)` | Google | low | **89.25** | 0.7866 | PURE-MAP |
| 24 | `Claude Fable 5.2 (low)` | Anthropic | low | **89.25** | 0.8308 | PURE-MAP |
| 25 | `Gemini 4 Hydrogen (high)` | Google | high | **89.17** | 0.7899 | PURE-MAP |
| 26 | `GPT-6 Astra (max)` | OpenAI | max | **87.58** | 0.8523 | PURE-MAP |
| 27 | `Claude Opus 5.5 (high)` | Anthropic | high | **86.47** | 0.7912 | PURE-MAP |
| 28 | `GPT-6.1 Sol (xhigh)` | OpenAI | xhigh | **86.34** | 0.8123 | PURE-MAP |
| 29 | `Gemini 4 Neon (low)` | Google | low | **86.21** | 0.7388 | PURE-MAP |
| 30 | `GPT-6.2 Astra (low)` | OpenAI | low | **86.17** | 0.7199 | PURE-MAP |

## Top Genuine Residual Data Inversions

| Higher Model | Lower Model | Score Higher | Score Lower | Diff | Reason |
|---|---|---|---|---|---|
| `Mistral Small 4 (non-reasoning)` | `Mistral Small 3.1` | 0.1580 | 0.2213 | -0.0633 | Rule 2: Series [Mistral - Mistral] tier [Tier 3 (Small / 7B)] Mistral v4 > Mistral v3.1 [matching thinking non-reasoning] |
| `GLM-5.2 (non-reasoning)` | `GLM-5.1 (non-reasoning)` | 0.3589 | 0.4178 | -0.0590 | Rule 2: Series [Z_AI - GLM] tier [Tier 1 (Flagship / Pro)] GLM-5.2 > GLM-5.1 [matching thinking non-reasoning] |
| `Mistral Small 3.2` | `Mistral Small 3.1` | 0.1673 | 0.2213 | -0.0540 | Rule 2: Series [Mistral - Mistral] tier [Tier 3 (Small / 7B)] Mistral v3.2 > Mistral v3.1 [matching thinking standard] |
| `Muse Spark 1.1 (xhigh)` | `Muse Spark Open (xhigh)` | 0.5937 | 0.6463 | -0.0526 | Rule 2: Series [Meta - Muse] tier [Tier 2 (Spark)] Muse 1.1 > Muse 1.0 [matching thinking xhigh] |
| `DeepSeek V4 Pro (max)` | `DeepSeek V4 Flash 0731 (max)` | 0.5703 | 0.6143 | -0.0439 | Rule 1: Series [DeepSeek - DeepSeek-V] version [DeepSeek V4] Tier 1 (Pro / Full) > Tier 2 (Flash) [matching thinking max] |
| `Ling-3.2-air` | `Ling 3.1 Flash 1019` | 0.6588 | 0.6994 | -0.0406 | Rule 2: Series [InclusionAI - Ling] tier [Tier 3 (Flash)] 2025-01 > Ling 3.1 [matching thinking reasoning] |
| `Mixtral 8x7B` | `Mistral Small (Sep)` | 0.0377 | 0.0774 | -0.0398 | Rule 1: Series [Mistral - Mistral] version [Mistral v1] Tier 2 (Medium) > Tier 3 (Small / 7B) [matching thinking standard] |
| `Gemini 2.5 Flash (Apr) (non-reasoning)` | `Gemini 2.5 Flash-Lite (Sep) (non-reasoning)` | 0.1942 | 0.2305 | -0.0363 | Rule 1: Series [Google - Gemini] version [Gemini 2.5] Tier 3 (Flash) > Tier 4 (Flash-Lite / Nano) [matching thinking non-reasoning] |
| `Claude 4 Opus (non-reasoning)` | `Claude 4 Sonnet (non-reasoning)` | 0.2274 | 0.2593 | -0.0318 | Rule 1: Series [Anthropic - Claude] version [Claude 4] Tier 2 (Opus) > Tier 3 (Sonnet) [matching thinking non-reasoning] |
| `DeepSeek V3.2 Exp` | `DeepSeek V3.1 Terminus` | 0.3487 | 0.3801 | -0.0313 | Rule 2: Series [DeepSeek - DeepSeek-V] tier [Tier 1 (Pro / Full)] DeepSeek V3.2 > DeepSeek V3.1 Terminus [matching thinking reasoning] |
| `Nemotron 3 Nano (non-reasoning)` | `NVIDIA Nemotron Nano 9B V2 (non-reasoning)` | 0.1393 | 0.1671 | -0.0278 | Rule 2: Series [NVIDIA - Nemotron] tier [Tier 3 (Nano 9B / 3 Nano / Lightning)] Nemotron 3 > Nemotron 2 [matching thinking non-reasoning] |
| `DeepSeek V4 Pro (max)` | `DeepSeek V4 Flash Vision (max)` | 0.5703 | 0.5966 | -0.0263 | Rule 1: Series [DeepSeek - DeepSeek-V] version [DeepSeek V4] Tier 1 (Pro / Full) > Tier 2 (Flash) [matching thinking max] |
| `Mistral Medium` | `Mistral Small (Sep)` | 0.0573 | 0.0774 | -0.0201 | Rule 1: Series [Mistral - Mistral] version [Mistral v1] Tier 2 (Medium) > Tier 3 (Small / 7B) [matching thinking standard] |
| `Qwen4 35B A3B (xhigh)` | `Qwen3.8 2.4T A95B` | 0.6449 | 0.6641 | -0.0192 | Rule 2: Series [Alibaba - Qwen] tier [Tier 2 (Plus / Ultra MoE)] 2026-12 > Qwen 3.8 [unmatched H:xhigh > L:reasoning] |
| `Qwen3 30B` | `Qwen3 14B` | 0.1861 | 0.2046 | -0.0185 | Rule 1: Series [Alibaba - Qwen] version [Qwen 3] Tier 5 (MoE Mid: 35B-30B A3B) > Tier 6 (Small: 14B-4B) [matching thinking reasoning] |
| `DeepSeek R1 Distill Llama 70B` | `DeepSeek R1 Distill Qwen 14B` | 0.1092 | 0.1277 | -0.0185 | Rule 1: Series [DeepSeek - DeepSeek-R] version [DeepSeek R1] Tier 2 (Distill 70B / 32B) > Tier 3 (Distill 14B / 8B / 1.5B) [matching thinking reasoning] |
| `Nova 2.0 Omni (medium)` | `Nova 2.0 Lite (medium)` | 0.2845 | 0.3016 | -0.0171 | Rule 1: Series [Amazon - Nova] version [Nova 2.0] Tier 1 (Omni / Pro / Premier) > Tier 2 (Lite) [matching thinking medium] |
| `GPT-5.1 Codex (high)` | `GPT-5 Codex (high)` | 0.4357 | 0.4508 | -0.0150 | Rule 2: Series [OpenAI - GPT-Codex] tier [Tier 1 (Codex)] GPT-5.1 > GPT-5 [matching thinking high] |
| `Grok 4.3 (high)` | `Grok 4.20 0309 v2` | 0.4923 | 0.5072 | -0.0149 | Rule 2: Series [SpaceXAI - Grok] tier [Tier 1 (Full / Flagship)] Grok 4.3 > Grok 4.20 [matching thinking high] |
| `Gemini 1.5 Pro (May)` | `Gemini 1.5 Flash (Sep)` | 0.0945 | 0.1080 | -0.0135 | Rule 1: Series [Google - Gemini] version [Gemini 1.5] Tier 2 (Pro) > Tier 3 (Flash) [matching thinking standard] |
| `Mixtral 8x7B` | `Mistral Small (Feb)` | 0.0377 | 0.0502 | -0.0126 | Rule 1: Series [Mistral - Mistral] version [Mistral v1] Tier 2 (Medium) > Tier 3 (Small / 7B) [matching thinking standard] |
| `Ling-3.2-air` | `Ling 3.1 Flash` | 0.6588 | 0.6698 | -0.0110 | Rule 2: Series [InclusionAI - Ling] tier [Tier 3 (Flash)] 2025-01 > Ling 3.1 [matching thinking reasoning] |
| `Qwen3 32B (non-reasoning)` | `Qwen2.5 72B` | 0.1275 | 0.1378 | -0.0103 | Rule 2: Series [Alibaba - Qwen] tier [Tier 3 (Dense Large: 110B-27B)] Qwen 3 > Qwen 2.5 [matching thinking non-reasoning] |
| `LFM2.5-8B-A1B` | `LFM2.5-2.6B` | 0.1554 | 0.1652 | -0.0098 | Rule 1: Series [Liquid AI - LFM] version [LFM 2.5] Tier 3 (Small: 8B) > Tier 4 (Compact: 2.6B-1.7B) [matching thinking reasoning] |
| `Qwen3.5 0.8B` | `Qwen3.5 0.8B (non-reasoning)` | 0.0587 | 0.0685 | -0.0098 | Rule 3: Same model [Qwen3.5 0.8B] higher thinking (reasoning > non-reasoning) |
