# Model Hierarchy & Monotonic Scoring Diagnostic Report

- **Total Evaluated Models**: 745 (Catalog Total: 789)
- **Series Hierarchy Grids**: 101
- **Benchmarks Mapped**: 38
- **Primary Scoring Method**: Zero-Leakage Monotone Benchmark Mapping (`src/mapping.py`, ZERO Dykstra label-clamping)
- **Strict Curve Monotonicity**: `True` (min slope `0.0500` >= `0.05`)
- **Total Constraints Evaluated**: 3206
- **Pure-Mapping Concordance**: 3149 / 3206 (98.22%)
- **Residual Genuine Inversions**: 57
- **LOVO Held-Out Generalization**: 98.45% across 2710 held-out pairs (R0_raw=86.42%, R0_LOO=92.84%, R1=98.23%)
- **Optional Post-Projection Reference (Dykstra, NOT used in primary scores)**: 3206 / 3206 (100.00%, 0 violations, converged in 12 epochs)

## Constraint Distribution & Pure-Mapping Concordance by Rule
1. **Rule 1 (Tier Ordering within same series & version)**: 588/610 (96.39%)
2. **Rule 2 (Version Ordering within same series & tier)**: 2097/2126 (98.64%)
3. **Rule 3 (Thinking Level Ordering within same model)**: 419/421 (99.52%)
4. **Rule 4 (Date Snapshot Ordering within same model stem)**: 45/49 (91.84%)

## Multi-Round Mapping Progression (Pure Benchmark Scores)

| Round | Method | Satisfied / Total | Concordance | Inversions | Rule 1 | Rule 2 | Rule 3 | Rule 4 |
|---|---|---|---|---|---|---|---|---|
| `round_0a` | Raw Min-Max Mean | 2731/3206 | **85.18%** | 475 | 90.2% | 83.9% | 86.9% | 63.3% |
| `round_0b` | LOO Linear Calibration | 2948/3206 | **91.95%** | 258 | 93.3% | 92.2% | 92.2% | 61.2% |
| `round_1` | Stage-1 Unsupervised Monotone Calibration | 3136/3206 | **97.82%** | 70 | 94.6% | 98.8% | 98.6% | 89.8% |
| `round_2` | Regularized Benchmark Weight Optimization | 3142/3206 | **98.00%** | 64 | 95.1% | 98.8% | 99.0% | 91.8% |
| `round_3` | Joint Monotone Curve + Weight Optimization | 3147/3206 | **98.16%** | 59 | 95.7% | 98.7% | 99.3% | 93.9% |
| `round_4a` | Pseudo-Huber IRLS Robust Aggregation | 3140/3206 | **97.94%** | 66 | 94.9% | 98.6% | 99.5% | 91.8% |
| `round_4b` | Huber/IRLS + Margin-Annealed Refinement | 3149/3206 | **98.22%** | 57 | 96.4% | 98.6% | 99.5% | 91.8% |

## Leave-One-Vendor-Out (LOVO) Cross-Validation

| Held-Out Vendor | Models | Held-Out Constraints | R0 Raw | R0 LOO | R1 Unsup | R4 Held-Out | vs R0 LOO |
|---|---|---|---|---|---|---|---|
| OpenAI | 113 | 948 | 89.03% | 95.25% | 99.05% | **99.37%** | +4.11% |
| Google | 74 | 482 | 86.72% | 92.53% | 98.96% | **98.76%** | +6.22% |
| Anthropic | 65 | 410 | 90.73% | 96.59% | 99.02% | **99.27%** | +2.68% |
| Alibaba | 88 | 459 | 87.80% | 91.72% | 96.51% | **97.17%** | +5.45% |
| DeepSeek | 36 | 143 | 72.03% | 79.02% | 97.20% | **97.20%** | +18.18% |
| Meta | 28 | 52 | 78.85% | 86.54% | 96.15% | **96.15%** | +9.62% |
| SpaceXAI | 27 | 146 | 72.60% | 87.67% | 96.58% | **96.58%** | +8.90% |
| Z AI | 26 | 70 | 78.57% | 91.43% | 95.71% | **95.71%** | +4.29% |
| **TOTAL LOVO** | — | **2710** | **86.42%** | **92.84%** | **98.23%** | **98.45%** | **+5.61%** |

## Flagship Ordering Chains

- **[PASS]** GPT-6.2 Astra (max) (0.9698) > GPT-6 Astra (max) (0.8770) > GPT-6 Astra (xhigh) (0.8457) > GPT-6 Astra (high) (0.8313) > GPT-6 Astra (medium) (0.8150)
- **[PASS]** GPT-6.2 Sol (max) (0.9366) > GPT-6.1 Sol (max) (0.8940) > GPT-6 Sol (max) (0.8110) > GPT-5.6 Sol (max) (0.7563)
- **[PASS]** GPT-6.2 Astra (max) (0.9698) > GPT-6.2 Sol (max) (0.9366)
- **[PASS]** Gemini 4 Neon (xhigh) (0.9615) > Gemini 4 Neon (high) (0.9529) > Gemini 4 Neon (medium) (0.9226)
- **[PASS]** Gemini 4 Carbon (high) (0.9408) > Gemini 4 Carbon (medium) (0.9219) > Gemini 4 Carbon (low) (0.8878)
- **[PASS]** Gemini 4 Carbon (high) (0.9408) > Gemini 4 Argon (high) (0.8457)
- **[PASS]** Claude Fable 5.2 (max) (1.0000) > Claude Fable 5.1 (max) (0.8523) > Claude Fable 5 (0.7426)
- **[PASS]** Claude Opus 5.5 (max) (0.9214) > Claude Opus 5.5 (xhigh) (0.9004) > Claude Opus 5.5 (high) (0.8641) > Claude Opus 5.5 (medium) (0.8355)
- **[PASS]** Grok 4.3 (high) (0.5056) > Grok 4.3 (medium) (0.4996)
- **[PASS]** MiniMax-M2.7 (0.4860) > MiniMax-M2.5 (0.4482)

## Top 30 Models by Pure Benchmark-Mapped Score

| Rank | Model | Creator | Thinking | Final Score (100) | Raw Avg | Mode |
|---|---|---|---|---|---|---|
| 1 | `Claude Fable 5.2 (max)` | Anthropic | max | **100.00** | 0.9319 | PURE-MAP |
| 2 | `GPT-6.2 Astra (max)` | OpenAI | max | **96.98** | 0.8895 | PURE-MAP |
| 3 | `Claude Fable 5.2 (xhigh)` | Anthropic | xhigh | **96.57** | 0.8950 | PURE-MAP |
| 4 | `Gemini 4 Neon (xhigh)` | Google | xhigh | **96.15** | 0.8705 | PURE-MAP |
| 5 | `GPT-6.2 Astra (xhigh)` | OpenAI | xhigh | **96.08** | 0.8598 | PURE-MAP |
| 6 | `Gemini 4 Neon (high)` | Google | high | **95.29** | 0.8713 | PURE-MAP |
| 7 | `Claude Fable 5.2 (high)` | Anthropic | high | **95.01** | 0.8840 | PURE-MAP |
| 8 | `GPT-6.2 Astra (high)` | OpenAI | high | **94.98** | 0.8457 | PURE-MAP |
| 9 | `Gemini 4 Carbon (high)` | Google | high | **94.08** | 0.8590 | PURE-MAP |
| 10 | `GPT-6.2 Sol (max)` | OpenAI | max | **93.66** | 0.8359 | PURE-MAP |
| 11 | `Gemini 4 Neon (medium)` | Google | medium | **92.26** | 0.8343 | PURE-MAP |
| 12 | `Gemini 4 Carbon (medium)` | Google | medium | **92.19** | 0.8505 | PURE-MAP |
| 13 | `Claude Opus 5.5 (max)` | Anthropic | max | **92.14** | 0.8529 | PURE-MAP |
| 14 | `GPT-6.2 Astra (medium)` | OpenAI | medium | **91.77** | 0.8042 | PURE-MAP |
| 15 | `GPT-6.2 Sol (xhigh)` | OpenAI | xhigh | **91.65** | 0.7889 | PURE-MAP |
| 16 | `Claude Fable 5.2 (medium)` | Anthropic | medium | **91.22** | 0.8523 | PURE-MAP |
| 17 | `Gemini 4 Hydrogen (xhigh)` | Google | xhigh | **91.04** | 0.8053 | PURE-MAP |
| 18 | `GPT-6.2 Sol (high)` | OpenAI | high | **90.97** | 0.7760 | PURE-MAP |
| 19 | `Claude Opus 5.5 (xhigh)` | Anthropic | xhigh | **90.04** | 0.8422 | PURE-MAP |
| 20 | `GPT-6.2 Sol (medium)` | OpenAI | medium | **89.44** | 0.7515 | PURE-MAP |
| 21 | `GPT-6.1 Sol (max)` | OpenAI | max | **89.40** | 0.8331 | PURE-MAP |
| 22 | `Claude Sonnet 5.5 (max)` | Anthropic | max | **89.32** | 0.8363 | PURE-MAP |
| 23 | `Claude Fable 5.2 (low)` | Anthropic | low | **89.20** | 0.8309 | PURE-MAP |
| 24 | `Gemini 4 Carbon (low)` | Google | low | **88.78** | 0.7867 | PURE-MAP |
| 25 | `Gemini 4 Hydrogen (high)` | Google | high | **88.75** | 0.7899 | PURE-MAP |
| 26 | `GPT-6 Astra (max)` | OpenAI | max | **87.70** | 0.8523 | PURE-MAP |
| 27 | `Claude Opus 5.5 (high)` | Anthropic | high | **86.41** | 0.7911 | PURE-MAP |
| 28 | `GPT-6.1 Sol (xhigh)` | OpenAI | xhigh | **86.28** | 0.8124 | PURE-MAP |
| 29 | `Muse Wonder Full (max)` | Meta | max | **85.85** | 0.8037 | PURE-MAP |
| 30 | `GPT-6.2 Astra (low)` | OpenAI | low | **85.78** | 0.7199 | PURE-MAP |

## Top Genuine Residual Data Inversions

| Higher Model | Lower Model | Score Higher | Score Lower | Diff | Reason |
|---|---|---|---|---|---|
| `GLM-5` | `GLM-5.4 (high)` | 0.5030 | 0.7369 | -0.2339 | Rule 1: Series [Z_AI - GLM] version [GLM-5] Tier 1 (Flagship / Pro) > Tier 2 (Turbo / Air) [matching thinking reasoning] |
| `GLM-5` | `GLM-5.4 (low)` | 0.5030 | 0.6805 | -0.1774 | Rule 1: Series [Z_AI - GLM] version [GLM-5] Tier 1 (Flagship / Pro) > Tier 2 (Turbo / Air) [unmatched L:low < H:reasoning] |
| `GLM-5.2 (non-reasoning)` | `GLM-5.1 (non-reasoning)` | 0.3646 | 0.4303 | -0.0657 | Rule 2: Series [Z_AI - GLM] tier [Tier 1 (Flagship / Pro)] GLM-5.2 > GLM-5.1 [matching thinking non-reasoning] |
| `Mistral Small 4 (non-reasoning)` | `Mistral Small 3.1` | 0.1609 | 0.2257 | -0.0647 | Rule 2: Series [Mistral - Mistral] tier [Tier 3 (Small / 7B)] Mistral v4 > Mistral v3.1 [matching thinking non-reasoning] |
| `Mistral Small 3.2` | `Mistral Small 3.1` | 0.1707 | 0.2257 | -0.0550 | Rule 2: Series [Mistral - Mistral] tier [Tier 3 (Small / 7B)] Mistral v3.2 > Mistral v3.1 [matching thinking standard] |
| `Muse Spark 1.1 (xhigh)` | `Muse Spark Open (xhigh)` | 0.5983 | 0.6492 | -0.0508 | Rule 2: Series [Meta - Muse] tier [Tier 2 (Spark)] Muse 1.1 > Muse 1.0 [matching thinking xhigh] |
| `Ling-3.2-air` | `Ling 3.1 Flash 1019` | 0.6572 | 0.6995 | -0.0423 | Rule 2: Series [InclusionAI - Ling] tier [Tier 3 (Flash)] 2025-01 > Ling 3.1 [matching thinking reasoning] |
| `Mixtral 8x7B` | `Mistral Small (Sep)` | 0.0384 | 0.0789 | -0.0404 | Rule 1: Series [Mistral - Mistral] version [Mistral v1] Tier 2 (Medium) > Tier 3 (Small / 7B) [matching thinking standard] |
| `DeepSeek V4 Pro (max)` | `DeepSeek V4 Flash 0731 (max)` | 0.5822 | 0.6204 | -0.0382 | Rule 1: Series [DeepSeek - DeepSeek-V] version [DeepSeek V4] Tier 1 (Pro / Full) > Tier 2 (Flash) [matching thinking max] |
| `Gemini 2.5 Flash (Apr) (non-reasoning)` | `Gemini 2.5 Flash-Lite (Sep) (non-reasoning)` | 0.1979 | 0.2352 | -0.0372 | Rule 1: Series [Google - Gemini] version [Gemini 2.5] Tier 3 (Flash) > Tier 4 (Flash-Lite / Nano) [matching thinking non-reasoning] |
| `Qwen4 35B A3B (xhigh)` | `Qwen3.8 2.4T A95B` | 0.6362 | 0.6697 | -0.0334 | Rule 2: Series [Alibaba - Qwen] tier [Tier 2 (Plus / Ultra MoE)] 2026-12 > Qwen 3.8 [unmatched H:xhigh > L:reasoning] |
| `Claude 4 Opus (non-reasoning)` | `Claude 4 Sonnet (non-reasoning)` | 0.2321 | 0.2650 | -0.0328 | Rule 1: Series [Anthropic - Claude] version [Claude 4] Tier 2 (Opus) > Tier 3 (Sonnet) [matching thinking non-reasoning] |
| `DeepSeek V3.2 Exp` | `DeepSeek V3.1 Terminus` | 0.3583 | 0.3882 | -0.0299 | Rule 2: Series [DeepSeek - DeepSeek-V] tier [Tier 1 (Pro / Full)] DeepSeek V3.2 > DeepSeek V3.1 Terminus [matching thinking reasoning] |
| `Nemotron 3 Nano (non-reasoning)` | `NVIDIA Nemotron Nano 9B V2 (non-reasoning)` | 0.1424 | 0.1698 | -0.0274 | Rule 2: Series [NVIDIA - Nemotron] tier [Tier 3 (Nano 9B / 3 Nano / Lightning)] Nemotron 3 > Nemotron 2 [matching thinking non-reasoning] |
| `Qwen4 35B A3B (xhigh)` | `Qwen3.8-Flash-Next` | 0.6362 | 0.6574 | -0.0212 | Rule 2: Series [Alibaba - Qwen] tier [Tier 2 (Plus / Ultra MoE)] 2026-12 > Qwen 3.8 [unmatched H:xhigh > L:reasoning] |
| `DeepSeek V4 Pro (max)` | `DeepSeek V4 Flash Vision (max)` | 0.5822 | 0.6029 | -0.0207 | Rule 1: Series [DeepSeek - DeepSeek-V] version [DeepSeek V4] Tier 1 (Pro / Full) > Tier 2 (Flash) [matching thinking max] |
| `Mistral Medium` | `Mistral Small (Sep)` | 0.0583 | 0.0789 | -0.0205 | Rule 1: Series [Mistral - Mistral] version [Mistral v1] Tier 2 (Medium) > Tier 3 (Small / 7B) [matching thinking standard] |
| `Qwen3 30B` | `Qwen3 14B` | 0.1894 | 0.2087 | -0.0194 | Rule 1: Series [Alibaba - Qwen] version [Qwen 3] Tier 5 (MoE Mid: 35B-30B A3B) > Tier 6 (Small: 14B-4B) [matching thinking reasoning] |
| `DeepSeek R1 Distill Llama 70B` | `DeepSeek R1 Distill Qwen 14B` | 0.1104 | 0.1298 | -0.0193 | Rule 1: Series [DeepSeek - DeepSeek-R] version [DeepSeek R1] Tier 2 (Distill 70B / 32B) > Tier 3 (Distill 14B / 8B / 1.5B) [matching thinking reasoning] |
| `Nova 2.0 Omni (medium)` | `Nova 2.0 Lite (medium)` | 0.2900 | 0.3079 | -0.0179 | Rule 1: Series [Amazon - Nova] version [Nova 2.0] Tier 1 (Omni / Pro / Premier) > Tier 2 (Lite) [matching thinking medium] |
| `Ling-3.2-air` | `Ling 3.1 Flash` | 0.6572 | 0.6741 | -0.0169 | Rule 2: Series [InclusionAI - Ling] tier [Tier 3 (Flash)] 2025-01 > Ling 3.1 [matching thinking reasoning] |
| `GPT-5.1 Codex (high)` | `GPT-5 Codex (high)` | 0.4478 | 0.4636 | -0.0158 | Rule 2: Series [OpenAI - GPT-Codex] tier [Tier 1 (Codex)] GPT-5.1 > GPT-5 [matching thinking high] |
| `Grok 4.3 (high)` | `Grok 4.20 0309 v2` | 0.5056 | 0.5211 | -0.0155 | Rule 2: Series [SpaceXAI - Grok] tier [Tier 1 (Full / Flagship)] Grok 4.3 > Grok 4.20 [matching thinking high] |
| `Gemini 1.5 Pro (May)` | `Gemini 1.5 Flash (Sep)` | 0.0964 | 0.1095 | -0.0131 | Rule 1: Series [Google - Gemini] version [Gemini 1.5] Tier 2 (Pro) > Tier 3 (Flash) [matching thinking standard] |
| `Mixtral 8x7B` | `Mistral Small (Feb)` | 0.0384 | 0.0513 | -0.0128 | Rule 1: Series [Mistral - Mistral] version [Mistral v1] Tier 2 (Medium) > Tier 3 (Small / 7B) [matching thinking standard] |
