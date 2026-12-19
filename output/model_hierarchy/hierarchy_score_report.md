# Model Hierarchy & Monotonic Scoring Diagnostic Report

- **Total Evaluated Models**: 766 (Catalog Total: 812)
- **Series Hierarchy Grids**: 103
- **Benchmarks Mapped**: 38
- **Primary Scoring Method**: Zero-Leakage Monotone Benchmark Mapping (`src/mapping.py`, ZERO Dykstra label-clamping)
- **Strict Curve Monotonicity**: `True` (min slope `0.0500` >= `0.05`)
- **Total Constraints Evaluated**: 3340
- **Pure-Mapping Concordance**: 3270 / 3340 (97.90%)
- **Residual Genuine Inversions**: 70
- **LOVO Held-Out Generalization**: 97.93% across 2757 held-out pairs (R0_raw=86.25%, R0_LOO=92.60%, R1=97.86%)
- **Optional Post-Projection Reference (Dykstra, NOT used in primary scores)**: 3340 / 3340 (100.00%, 0 violations, converged in 26 epochs)

## Constraint Distribution & Pure-Mapping Concordance by Rule
1. **Rule 1 (Tier Ordering within same series & version)**: 604/630 (95.87%)
2. **Rule 2 (Version Ordering within same series & tier)**: 2174/2209 (98.42%)
3. **Rule 3 (Thinking Level Ordering within same model)**: 445/448 (99.33%)
4. **Rule 4 (Date Snapshot Ordering within same model stem)**: 47/53 (88.68%)

## Multi-Round Mapping Progression (Pure Benchmark Scores)

| Round | Method | Satisfied / Total | Concordance | Inversions | Rule 1 | Rule 2 | Rule 3 | Rule 4 |
|---|---|---|---|---|---|---|---|---|
| `round_0a` | Raw Min-Max Mean | 2844/3340 | **85.15%** | 496 | 91.4% | 83.0% | 89.5% | 62.3% |
| `round_0b` | LOO Linear Calibration | 3063/3340 | **91.71%** | 277 | 92.9% | 91.7% | 93.3% | 66.0% |
| `round_1` | Stage-1 Unsupervised Monotone Calibration | 3253/3340 | **97.40%** | 87 | 94.9% | 98.1% | 98.9% | 83.0% |
| `round_2` | Regularized Benchmark Weight Optimization | 3258/3340 | **97.54%** | 82 | 95.4% | 98.2% | 98.9% | 84.9% |
| `round_3` | Joint Monotone Curve + Weight Optimization | 3264/3340 | **97.72%** | 76 | 95.9% | 98.1% | 99.3% | 88.7% |
| `round_4a` | Pseudo-Huber IRLS Robust Aggregation | 3257/3340 | **97.51%** | 83 | 95.4% | 98.1% | 98.9% | 84.9% |
| `round_4b` | Huber/IRLS + Margin-Annealed Refinement | 3270/3340 | **97.90%** | 70 | 95.9% | 98.4% | 99.3% | 88.7% |

## Leave-One-Vendor-Out (LOVO) Cross-Validation

| Held-Out Vendor | Models | Held-Out Constraints | R0 Raw | R0 LOO | R1 Unsup | R4 Held-Out | vs R0 LOO |
|---|---|---|---|---|---|---|---|
| OpenAI | 119 | 986 | 87.63% | 94.22% | 98.28% | **99.09%** | +4.87% |
| Google | 79 | 535 | 87.85% | 92.90% | 98.50% | **97.57%** | +4.67% |
| Anthropic | 65 | 410 | 91.22% | 96.10% | 99.02% | **99.02%** | +2.93% |
| Alibaba | 91 | 479 | 87.47% | 91.23% | 96.66% | **97.08%** | +5.85% |
| DeepSeek | 38 | 148 | 71.62% | 81.76% | 94.59% | **94.59%** | +12.84% |
| Meta | 29 | 53 | 73.58% | 86.79% | 96.23% | **92.45%** | +5.66% |
| SpaceXAI | 27 | 146 | 72.60% | 88.36% | 97.26% | **96.58%** | +8.22% |
| **TOTAL LOVO** | — | **2757** | **86.25%** | **92.60%** | **97.86%** | **97.93%** | **+5.33%** |

## Flagship Ordering Chains

- **[PASS]** GPT-6.2 Astra (max) (0.9863) > GPT-6 Astra (max) (0.8972) > GPT-6 Astra (xhigh) (0.8592) > GPT-6 Astra (high) (0.8470) > GPT-6 Astra (medium) (0.8309)
- **[PASS]** GPT-6.2 Sol (max) (0.9318) > GPT-6.1 Sol (max) (0.9154) > GPT-6 Sol (max) (0.8382) > GPT-5.6 Sol (max) (0.7999)
- **[PASS]** GPT-6.2 Astra (max) (0.9863) > GPT-6.2 Sol (max) (0.9318)
- **[PASS]** Gemini 4 Neon (xhigh) (0.9602) > Gemini 4 Neon (high) (0.9400) > Gemini 4 Neon (medium) (0.9118)
- **[PASS]** Gemini 4 Carbon (high) (0.9160) > Gemini 4 Carbon (medium) (0.9011) > Gemini 4 Carbon (low) (0.8697)
- **[PASS]** Gemini 4 Carbon (high) (0.9160) > Gemini 4 Argon (high) (0.8794)
- **[PASS]** Claude Fable 5.2 (max) (1.0000) > Claude Fable 5.1 (max) (0.8879) > Claude Fable 5 (0.7904)
- **[PASS]** Claude Opus 5.5 (max) (0.9417) > Claude Opus 5.5 (xhigh) (0.9110) > Claude Opus 5.5 (high) (0.8669) > Claude Opus 5.5 (medium) (0.8476)
- **[PASS]** Grok 4.3 (high) (0.5582) > Grok 4.3 (medium) (0.5361)
- **[PASS]** MiniMax-M2.7 (0.5321) > MiniMax-M2.5 (0.4738)

## Top 30 Models by Pure Benchmark-Mapped Score

| Rank | Model | Creator | Thinking | Final Score (100) | Raw Avg | Mode |
|---|---|---|---|---|---|---|
| 1 | `Claude Fable 5.2 (max)` | Anthropic | max | **100.00** | 0.9303 | PURE-MAP |
| 2 | `GPT-6.2 Astra (max)` | OpenAI | max | **98.63** | 0.8686 | PURE-MAP |
| 3 | `GPT-6.2 Astra (xhigh)` | OpenAI | xhigh | **98.61** | 0.8434 | PURE-MAP |
| 4 | `GPT-6.3 Astra (max)` | OpenAI | max | **97.47** | 0.8977 | PURE-MAP |
| 5 | `GPT-6.2 Astra (high)` | OpenAI | high | **97.41** | 0.8267 | PURE-MAP |
| 6 | `GPT-6.3 Astra (persistent)` | OpenAI | reasoning | **96.84** | 0.8752 | PURE-MAP |
| 7 | `Claude Fable 5.2 (xhigh)` | Anthropic | xhigh | **96.06** | 0.8968 | PURE-MAP |
| 8 | `Gemini 4 Neon (xhigh)` | Google | xhigh | **96.02** | 0.8656 | PURE-MAP |
| 9 | `Claude Fable 5.2 (high)` | Anthropic | high | **94.30** | 0.8841 | PURE-MAP |
| 10 | `Claude Opus 5.5 (max)` | Anthropic | max | **94.17** | 0.8441 | PURE-MAP |
| 11 | `Gemini 4 Neon (high)` | Google | high | **94.00** | 0.8606 | PURE-MAP |
| 12 | `GPT-6.2 Astra (medium)` | OpenAI | medium | **93.83** | 0.7840 | PURE-MAP |
| 13 | `GPT-6.2 Sol (max)` | OpenAI | max | **93.18** | 0.8259 | PURE-MAP |
| 14 | `GPT-6.3 Astra (xhigh)` | OpenAI | xhigh | **93.00** | 0.8766 | PURE-MAP |
| 15 | `GPT-6.3 Astra (high)` | OpenAI | high | **91.86** | 0.8663 | PURE-MAP |
| 16 | `Gemini Helium (xhigh)` | Google | xhigh | **91.66** | 0.8494 | PURE-MAP |
| 17 | `Gemini 4 Carbon (high)` | Google | high | **91.60** | 0.8478 | PURE-MAP |
| 18 | `GPT-6.2 Sol (xhigh)` | OpenAI | xhigh | **91.54** | 0.7819 | PURE-MAP |
| 19 | `GPT-6.1 Sol (max)` | OpenAI | max | **91.54** | 0.8244 | PURE-MAP |
| 20 | `Gemini 4 Neon (medium)` | Google | medium | **91.18** | 0.8216 | PURE-MAP |
| 21 | `Claude Opus 5.5 (xhigh)` | Anthropic | xhigh | **91.10** | 0.8385 | PURE-MAP |
| 22 | `Claude Fable 5.2 (medium)` | Anthropic | medium | **91.09** | 0.8489 | PURE-MAP |
| 23 | `Claude Sonnet 5.5 (max)` | Anthropic | max | **90.65** | 0.8321 | PURE-MAP |
| 24 | `GPT-6.2 Sol (high)` | OpenAI | high | **90.56** | 0.7667 | PURE-MAP |
| 25 | `Gemini 4 Carbon (medium)` | Google | medium | **90.11** | 0.8354 | PURE-MAP |
| 26 | `Gemini 4 Hydrogen (xhigh)` | Google | xhigh | **90.00** | 0.7980 | PURE-MAP |
| 27 | `GPT-6 Astra (max)` | OpenAI | max | **89.72** | 0.8416 | PURE-MAP |
| 28 | `Claude Fable 5.2 (low)` | Anthropic | low | **88.86** | 0.8248 | PURE-MAP |
| 29 | `Claude Fable 5.1 (max)` | Anthropic | max | **88.79** | 0.7840 | PURE-MAP |
| 30 | `GPT-6.2 Sol (medium)` | OpenAI | medium | **88.74** | 0.7390 | PURE-MAP |

## Top Genuine Residual Data Inversions

| Higher Model | Lower Model | Score Higher | Score Lower | Diff | Reason |
|---|---|---|---|---|---|
| `GLM-5` | `GLM-5.4 (high)` | 0.5310 | 0.7418 | -0.2107 | Rule 1: Series [Z_AI - GLM] version [GLM-5] Tier 1 (Flagship / Pro) > Tier 2 (Turbo / Air) [matching thinking reasoning] |
| `GLM-5` | `GLM-5.4 (low)` | 0.5310 | 0.7039 | -0.1729 | Rule 1: Series [Z_AI - GLM] version [GLM-5] Tier 1 (Flagship / Pro) > Tier 2 (Turbo / Air) [unmatched L:low < H:reasoning] |
| `Gemini Helium (low)` | `Gemini 4 Carbon (low)` | 0.7573 | 0.8697 | -0.1124 | Rule 2: Series [Google - Gemini] tier [Tier 2 (Pro)] 2025-01 > Gemini 4 Carbon [matching thinking low] |
| `Gemini Helium (medium)` | `Gemini 4 Carbon (medium)` | 0.8308 | 0.9011 | -0.0703 | Rule 2: Series [Google - Gemini] tier [Tier 2 (Pro)] 2025-01 > Gemini 4 Carbon [matching thinking medium] |
| `GLM-5.2 (non-reasoning)` | `GLM-5.1 (non-reasoning)` | 0.3910 | 0.4540 | -0.0629 | Rule 2: Series [Z_AI - GLM] tier [Tier 1 (Flagship / Pro)] GLM-5.2 > GLM-5.1 [matching thinking non-reasoning] |
| `Muse Spark 1.1 (xhigh)` | `Muse Spark Open (xhigh)` | 0.6352 | 0.6903 | -0.0552 | Rule 2: Series [Meta - Muse] tier [Tier 2 (Spark)] Muse 1.1 > Muse 1.0 [matching thinking xhigh] |
| `Mistral Small 4 (non-reasoning)` | `Mistral Small 3.1` | 0.1679 | 0.2192 | -0.0513 | Rule 2: Series [Mistral - Mistral] tier [Tier 3 (Small / 7B)] Mistral v4 > Mistral v3.1 [matching thinking non-reasoning] |
| `Mistral Small 3.2` | `Mistral Small 3.1` | 0.1688 | 0.2192 | -0.0503 | Rule 2: Series [Mistral - Mistral] tier [Tier 3 (Small / 7B)] Mistral v3.2 > Mistral v3.1 [matching thinking standard] |
| `Ling-3.2-air` | `Ling 3.1 Flash 1019` | 0.6986 | 0.7449 | -0.0464 | Rule 2: Series [InclusionAI - Ling] tier [Tier 3 (Flash)] 2025-01 > Ling 3.1 [matching thinking reasoning] |
| `DeepSeek V4 Pro (max)` | `DeepSeek V4 Flash 0731 (max)` | 0.6154 | 0.6598 | -0.0444 | Rule 1: Series [DeepSeek - DeepSeek-V] version [DeepSeek V4] Tier 1 (Pro / Full) > Tier 2 (Flash) [matching thinking max] |
| `Mixtral 8x7B` | `Mistral Small (Sep)` | 0.0372 | 0.0806 | -0.0434 | Rule 1: Series [Mistral - Mistral] version [Mistral v1] Tier 2 (Medium) > Tier 3 (Small / 7B) [matching thinking standard] |
| `Gemini 2.5 Flash (Apr) (non-reasoning)` | `Gemini 2.5 Flash-Lite (Sep) (non-reasoning)` | 0.2095 | 0.2481 | -0.0386 | Rule 1: Series [Google - Gemini] version [Gemini 2.5] Tier 3 (Flash) > Tier 4 (Flash-Lite / Nano) [matching thinking non-reasoning] |
| `Claude 4 Opus (non-reasoning)` | `Claude 4 Sonnet (non-reasoning)` | 0.2435 | 0.2820 | -0.0385 | Rule 1: Series [Anthropic - Claude] version [Claude 4] Tier 2 (Opus) > Tier 3 (Sonnet) [matching thinking non-reasoning] |
| `Gemini Helium (high)` | `Gemini 4 Carbon (high)` | 0.8805 | 0.9160 | -0.0355 | Rule 2: Series [Google - Gemini] tier [Tier 2 (Pro)] 2025-01 > Gemini 4 Carbon [matching thinking high] |
| `DeepSeek V3.2 Exp` | `DeepSeek V3.1 Terminus` | 0.3760 | 0.4115 | -0.0355 | Rule 2: Series [DeepSeek - DeepSeek-V] tier [Tier 1 (Pro / Full)] DeepSeek V3.2 > DeepSeek V3.1 Terminus [matching thinking reasoning] |
| `Qwen4 35B A3B (high)` | `Qwen3.8 2.4T A95B` | 0.6735 | 0.7073 | -0.0338 | Rule 2: Series [Alibaba - Qwen] tier [Tier 2 (Plus / Ultra MoE)] 2026-12 > Qwen 3.8 [matching thinking high] |
| `Ling-3.2-air` | `Ling 3.1 Flash` | 0.6986 | 0.7297 | -0.0311 | Rule 2: Series [InclusionAI - Ling] tier [Tier 3 (Flash)] 2025-01 > Ling 3.1 [matching thinking reasoning] |
| `DeepSeek V4 Pro (max)` | `DeepSeek V4 Flash Vision (max)` | 0.6154 | 0.6432 | -0.0278 | Rule 1: Series [DeepSeek - DeepSeek-V] version [DeepSeek V4] Tier 1 (Pro / Full) > Tier 2 (Flash) [matching thinking max] |
| `Qwen4 35B A3B (xhigh)` | `Qwen3.8 2.4T A95B` | 0.6797 | 0.7073 | -0.0275 | Rule 2: Series [Alibaba - Qwen] tier [Tier 2 (Plus / Ultra MoE)] 2026-12 > Qwen 3.8 [unmatched H:xhigh > L:reasoning] |
| `Ling 3.2 Flash` | `Ling 3.1 Flash 1019` | 0.7175 | 0.7449 | -0.0275 | Rule 2: Series [InclusionAI - Ling] tier [Tier 3 (Flash)] 2026-12 > Ling 3.1 [matching thinking reasoning] |
| `Nemotron 3 Nano (non-reasoning)` | `NVIDIA Nemotron Nano 9B V2 (non-reasoning)` | 0.1496 | 0.1769 | -0.0272 | Rule 2: Series [NVIDIA - Nemotron] tier [Tier 3 (Nano 9B / 3 Nano / Lightning)] Nemotron 3 > Nemotron 2 [matching thinking non-reasoning] |
| `Mistral Medium` | `Mistral Small (Sep)` | 0.0587 | 0.0806 | -0.0219 | Rule 1: Series [Mistral - Mistral] version [Mistral v1] Tier 2 (Medium) > Tier 3 (Small / 7B) [matching thinking standard] |
| `DeepSeek R1 Distill Llama 70B` | `DeepSeek R1 Distill Qwen 14B` | 0.1146 | 0.1352 | -0.0206 | Rule 1: Series [DeepSeek - DeepSeek-R] version [DeepSeek R1] Tier 2 (Distill 70B / 32B) > Tier 3 (Distill 14B / 8B / 1.5B) [matching thinking reasoning] |
| `DeepSeek V4.1 Flash 1017 (high)` | `DeepSeek V4.1 Flash 1214 (high)` | 0.7368 | 0.7555 | -0.0186 | Rule 4: Same model [DeepSeek V4.1 Flash] newer date (1017 > 1214) [matching thinking high] |
| `Qwen4 35B A3B (high)` | `Qwen3.8-Flash-Next` | 0.6735 | 0.6913 | -0.0179 | Rule 2: Series [Alibaba - Qwen] tier [Tier 2 (Plus / Ultra MoE)] 2026-12 > Qwen 3.8 [matching thinking high] |
