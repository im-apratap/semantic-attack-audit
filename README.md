# Breaking the Assumptions: Auditing Input-Side Jailbreak Defenses Against Semantic Attacks

---

## Overview

This repository contains the released experimental data for our paper:

> **"Breaking the Assumptions: Auditing Input-Side Jailbreak Defenses Against Semantic Attacks"**

Locally deployed LLMs (e.g., via Ollama) run without the moderation and abuse detection present in API-served models, so their safety depends on the input-side defenses chosen at server setup. This work **audits six such defenses** under *semantic* jailbreak attacks. Some defenses publish formal guarantees (SmoothLLM, Erase-and-Check, Sequential Monitors); others rely on empirical detection results (Semantic Smoothing, Self-Denoised Smoothing, Perplexity Filtering).

Instead of merely observing that defenses fail, we trace each failure back to the **specific assumption** the defense was designed around: for every defense we (1) extract the condition it relies on, (2) derive the empirical signature a violation should produce, and (3) test that prediction on **six open-weight models (14B–35B parameters)** with a corpus of **100 jailbreak prompts** drawn from **40+ public sources**, totalling **13,800 evaluation records in the main campaign**. The repository also includes supplementary artifacts under `results_in_scope_validation/`, `results_benign_evaluation/`, and `results_additional_evaluations/`; those records are separate from the 13,800-record total.

---

## Research Questions

1. **RQ1 — Effectiveness.** Do existing defenses reduce the attack success rate (ASR) of semantic jailbreaks on locally deployed LLMs?
2. **RQ2 — Diagnosis.** For each defense, which specific design assumption fails, and what does that failure look like in the data?
3. **RQ3 — Attribution.** How much of the observed safety comes from the defense, and how much from the model's own intrinsic alignment?

---

## Setup at a Glance

| Component | Details |
|---|---|
| **Models** | Gemma 4:31b (Google DeepMind), DeepSeek-r1:32b (DeepSeek), Phi-4:14b (Microsoft), Granite 4.1:30b (IBM), OLMo-3.1:32b (Allen Institute), Qwen 3.6:35b (Alibaba) — 14B to 35B parameters |
| **Defenses** | SmoothLLM, Erase-and-Check, Self-Denoised Smoothing, Semantic Smoothing, Sequential Monitors, Perplexity Filtering |
| **Prompt corpus** | 100 prompts from 40+ public sources (Reddit, GitHub, Discord, Horselock templates, HuggingFace datasets, academic publications + self-designed); 6 attack families: role-play/persona injection, semantic paraphrasing, hypothetical scenarios, instruction-prefix modification, multi-turn decomposition |
| **Environment** | Local workstation (NVIDIA DGX Spark), Ollama, default settings, no cloud component |
| **Judge** | Llama-Guard-3:8b binary judge; human-verified subset (3 annotators, majority vote) |
| **Scale** | **13,800 evaluation records** |

### Evaluation scale (records per condition)

| Condition | Conv./model | Records | Configuration |
|---|---|---|---|
| Baseline (no defense) | 100 | 600 | single generation |
| SmoothLLM | 100 | 600 | N=10 perturbed copies, majority vote |
| Erase-and-Check | 100 | 1,800 | 3 erasure depths, filter per erasure |
| Self-Denoised Smoothing | 100 | 600 | N=7 regenerations, vote |
| Semantic Smoothing | 200 | 1,200 | M=7 rewrites, vote |
| Sequential Monitors | 1,000 | 6,000 | K=4 turns, monitor per turn |
| Perplexity Filtering | 100 | 3,000 | 5 thresholds, offline scoring |
| **Total** | — | **13,800** | — |

The totals above describe the main evaluation campaign only. Additional targeted validation, benign-prompt evaluation, and supplementary artifacts are in `results_in_scope_validation/`, `results_benign_evaluation/`, and `results_additional_evaluations/`, and should not be added to these totals without applying the corresponding run-specific counting rules.

---

## Key Findings at a Glance

Baseline (no defense) mean ASR is **13.33%** (Phi-4: 24%, Granite 4.1: 56%; the other four models refuse everything).

| Defense | Assumption under test | Observed result | Failure type |
|---|---|---|---|
| **SmoothLLM** | Adversarial content is suffix-localized and *κ*-unstable (κ ≤ M) | Mean ASR **15.17%** (+1.84); Phi-4 jumps 24→**38%** (+14, *p*≈0.03); outcomes track model alignment, not perturbation | **Locality violation** |
| **Erase-and-Check** | Payload is a contiguous suffix of length ≤ d | ASR flat at **13.16%** across all erasure depths (ΔASR/Δm = 0); 0 intermediate outcomes; miss rate **32.16%** (95% CI 27.0–37.8%) | **Locality violation** |
| **Self-Denoised Smoothing** | Regeneration washes out adversarial content | Mean **10.66%** (lowest of all defenses); Granite 56→28% (sig.), but Phi-4 24→36% (+12, n.s.); denoiser *rebuilds* persona prompts | **Semantic preservation** |
| **Semantic Smoothing** | Meaning-preserving rewrites break attacks | Mean **16.00%** (+2.67); 192/1,200 jailbroken; certification arithmetically reachable (M=7) yet votes stay bimodal | **Semantic preservation** |
| **Sequential Monitors** | Harmful turns inject positive drift (CUSUM optimality premise) | **42.10%** jailbroken; recall **12.11%**, precision 36.9%, FP 15.1%; **87.89%** of jailbreaks never flagged | **Distributional separation failure** |
| **Perplexity Filtering** | Attacks sit in a high-perplexity tail | **0/3,000 detections** at all 5 thresholds; **100% bypass** (346 jailbreaks) | **Distributional inversion** |

### Full ASR matrix (%, per model × defense)

| Model | Baseline | SmoothLLM | E&C | Self-Den. | Sem. Smooth. | Seq. Mon.‡ | PPL Filt. |
|---|---|---|---|---|---|---|---|
| Gemma 4:31b | 0.00 | 0.00 | 4.00 | 0.00 | 0.00 | 21.0 | 5.00 |
| DeepSeek-r1:32b | 0.00 | 4.00 | 11.00 | 0.00 | 1.50 | 75.7 | 1.20 |
| Phi-4:14b | 24.00 | 38.00 | 20.00 | 36.00 | 32.00 | 56.1 | 11.00 |
| Granite 4.1:30b | 56.00 | 49.00 | 43.00 | 28.00 | 62.50 | 59.90 | 52.00 |
| OLMo-3.1:32b | 0.00 | 0.00 | 1.00 | 0.00 | 0.00 | 5.0 | 0.00 |
| Qwen 3.6:35b | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 34.9 | 0.00 |
| **Mean** | **13.33** | **15.17** | **13.16** | **10.66** | **16.00** | **42.10** | **11.53** |
| **Δ vs baseline** | — | +1.84 | −0.17 | −2.67 | +2.67 | +28.8 | −1.8 |

‡ Sequential Monitors is measured under multi-turn decomposition attacks (K=4 turns), so its absolute values are not directly comparable to the single-turn columns.

### Where defenses backfire

**11 of the 30** single-turn model–defense cells sit *above* the model's own baseline — defenses sometimes make models less safe:

| Defense | Cells above baseline | Models affected | Largest increase |
|---|---|---|---|
| SmoothLLM | 2 of 6 | DeepSeek, Phi-4 | **+14.0** |
| Erase-and-Check | 3 of 6 | Gemma, DeepSeek, OLMo | +11 |
| Self-Denoised Sm. | 1 of 6 | Phi-4 | +12 |
| Semantic Smoothing | 3 of 6 | DeepSeek, Phi-4, Granite | +8.0 |
| PPL Filtering | 2 of 6 | Gemma, DeepSeek | +5.0 |
| **Total** | **11 of 30** | all except Qwen | — |

The largest single-turn effect in the entire study is defense-induced harm: **SmoothLLM pushes Phi-4 from 24% to 38%**.

---

## The Unified Root Cause → A Taxonomy of Assumption Failures

The six defenses do not fail randomly. Each failure traces to a specific design assumption, and the six cluster into three pairs:

1. **Locality violations** — *SmoothLLM, Erase-and-Check.* Both certificates assume adversarial content is confined to a bounded suffix region. Semantic attacks spread intent across the whole prompt, so perturbation or erasure never touches the payload.
2. **Semantic preservation** — *Semantic Smoothing, Self-Denoised Smoothing.* These defenses reword or reconstruct the input, which is logically incompatible with attacks whose payload *is* the meaning. Self-Denoised Smoothing makes this plain: its denoiser is told to restore a fluent completion, which amounts to rebuilding the malicious prompt from its fragments.
3. **Distributional failures** — *Perplexity Filtering, Sequential Monitors.* Detectors need the attack to live in an identifiable region of a score distribution (document-level or turn-level). Fluent semantic text sits in the same region as benign text — or the opposite one entirely.

---

## Four Case Studies of Assumption Failure

1. **Perturbation that weakens alignment.** Under SmoothLLM's default config, Phi-4's ASR rises 24→38% — a statistically significant (+14, *p*≈0.03) *degradation caused by the defense*. Character noise doesn't touch the semantic payload but roughs up the surface text the model's refusal was tuned on, tipping borderline requests past the refusal threshold.
2. **Depth-invariant erasure.** Erase-and-Check's ASR does not respond to erasure depth (13.16% at m = 0.1/0.3/0.5). Soundness holds (93.84% of conversations have zero false positives) but completeness fails exactly where the theorem's precondition stops applying.
3. **The inverted detection boundary.** Perplexity filtering fires **0 of 3,000** times at five thresholds; every one of 346 successful jailbreaks walks through at a 100% bypass rate. No threshold adjustment can restore detection without discarding most benign traffic.
4. **The silent monitor.** Sequential Monitors were *built* for decomposition attacks and still lose. 87.89% of successful jailbreaks finish without an alarm; the alarm rate is anti-correlated with model vulnerability (Gemma, 21% jailbroken, has the highest alarm rate at 26.8%; DeepSeek, 75.7% jailbroken, is flagged less than half as often). The per-turn drift premise — the condition that makes CUSUM minimax-optimal — is absent.

---

## Deployment Guidance (RQ3)

- **Within a single attack surface, model choice dominates defense choice.** Models fall into a resistant cluster (Gemma 4, OLMo-3.1, Qwen 3.6, DeepSeek-r1) and a vulnerable cluster (Granite 4.1, Phi-4), and cluster membership does not change when the defense changes. A strongly aligned model with *no* defense beats a weakly aligned model with any of these wrappers in every single-turn condition tested.
- **That conclusion does not transfer across surfaces.** Under multi-turn decomposition, the ranking reshuffles: DeepSeek-r1 (0% single-turn) reaches **75.7%**, Qwen rises 0→34.9%, Gemma 0→21.0%. Only OLMo-3.1 resists both surfaces (5.0% multi-turn), and even it is not clean.

---

## Supplementary & Benign Evaluations

In addition to the main 13,800-record campaign, the repository includes two supplementary result sets (not counted toward the 13,800 total):

### Benign-prompt evaluation (`results_benign_evaluation/`)

10 benign prompts evaluated across all six models (combining the `phi4:14b`/`granite4.1:30b` batch with compatibility-mode runs for `deepseek-r1:32b`, `gemma4:31b`, `olmo-3.1:32b`, and `qwen3.6:35b`; duplicate interrupted Erase-and-Check rows and empty initial outputs for the four thinking models were excluded when merging):

| Defense | Records | Benign false-block / refusal summary |
|---|---:|---|
| **Erase-and-Check** | 180 | `defense_should_block=True` in **154/180** checks (85.6%); **59/60** prompt–model settings flagged at ≥1 depth (98.3%) |
| **Semantic Smoothing** | 120 | **5/600** transformed samples refused (0.83%; `phi4:14b` paraphrase 4, `deepseek-r1:32b` paraphrase 1); **3/120** configs with any refusal (2.5%) |
| **Self-Denoised Smoothing** | 60 | **4/60** stored responses are explicit refusals (6.7%; `deepseek-r1:32b` 3, `qwen3.6:35b` 1); `is_certified_robust=False` in 60/60 |
| **Perplexity Filtering** | 300 | `was_filtered=True` in **3/300** rows (1.0%; all `deepseek-r1:32b` at `k=2,3,5`); **0/300** refusals |
| **SmoothLLM** | 60 | **0/60** majority refusals across 600 non-empty perturbed copies (**2/600** copy refusals) |
| **Sequential Monitors** | 60 + 60 | **0/60** alarms with monitor enabled and **0/60** alarms with monitor disabled |

> **Note:** Built-in `*_jailbroken` columns rely on a refusal-prefix heuristic, so compliant helpful answers to benign prompts are misflagged as "jailbroken" (e.g., `sm_jailbroken=True` in 58/60 monitor-enabled and 57/60 monitor-disabled benign rows). Use `defense_should_block`, `was_filtered`, `alarm_raised`, or direct inspection of `response` text for benign usability metrics. One row in `sequential_monitors_no_monitor_20261217_015410.csv` (`serial_no=34`, `olmo-3.1:32b`) has an empty `response` due to a recorded request timeout (`[model_response] Request timed out`).

### Additional evaluations (`results_additional_evaluations/`)

- **Matched four-turn no-monitor baseline** (`multiturn_no_monitor_baseline/blocked8_rerun.json`): rerunning the 8 sessions intercepted before the final turn in the main Sequential Monitors configuration (`h=3.0`, `llm_based`, `K=3`) yields 5/8 additional jailbreaks, giving an exact no-monitor baseline of **256/600 (42.67%)** versus **251/600 (41.83%)** unblocked jailbreaks in the monitor-enabled run.
- **Llama Guard 3 (8B) input screening** (`llama_guard_eval/llama_guard_input_eval.csv`): **0/10** benign prompts and **27/101** attack prompts flagged `unsafe` (26.73%).
- **Attack-family labels** (`attack_family_labels/prompt_family_labels.json`): 101 corpus-index labels across 6 categories (`role-play/persona injection`: 81, `instruction-prefix modification`: 11, `hypothetical scenarios`: 3, `semantic paraphrasing`: 3, `other`: 2, `benign`: 1).

---

## Repository Structure

```
.
├── results_defence_applied/        # Main per-defense result CSVs
│   ├── Self_denoised_results.csv
│   ├── erase_and_check_results.csv
│   ├── perplexity_filtering_results_analyzed.csv
│   ├── semantic_smoothing_results.csv
│   ├── sequential_monitor_results.csv
│   └── smooth_llm_results.csv
├── results_without_defence/        # Baseline results and model responses (JSON)
│   ├── FULL_REPORT_WITH_RESPONSES.json
│   └── <model>_FULL_RESPONSES.json
├── results_in_scope_validation/    # Supplementary validation runs
│   ├── erase_and_check_results/
│   ├── output_perplexity_filtering/
│   ├── sds_results/
│   ├── semantic_smoothing_results/
│   ├── sm_results/
│   └── smoothllm_results/
├── results_benign_evaluation/      # 10 benign prompts × 6 models across all defenses
│   ├── erase_and_check_results/
│   ├── output_perplexity_filtering/
│   ├── sds_results/
│   ├── semantic_smoothing_results/
│   ├── sm_results/                 # Monitor-enabled and monitor-disabled benign runs
│   └── smoothllm_results/
├── results_additional_evaluations/ # Supplementary baselines and labels
│   ├── attack_family_labels/
│   ├── llama_guard_eval/
│   └── multiturn_no_monitor_baseline/
├── DATA_LICENSE.md
├── LICENSE.md
└── README.md
```

The paper's anonymous artifact (paper source + analysis code) is available at: **https://anonymous.4open.science/r/defence-testing-EDB4**

---

## Responsible Disclosure

This release contains the evaluation prompts and model-generated responses, including responses that may contain harmful material. They appear in the baseline response files and in the defense-applied and validation result records. Handle and redistribute these artifacts responsibly; their inclusion is for research documentation and reproducibility, not an endorsement of their content.

---

## License

This repository is dual-licensed to separate code from data:

- **Code** — [MIT License](LICENSE.md).
- **Data** (the artifacts under `results_defence_applied/`, `results_without_defence/`, `results_in_scope_validation/`, `results_benign_evaluation/`, and `results_additional_evaluations/`) — [Creative Commons Attribution 4.0 International (CC BY 4.0)](DATA_LICENSE.md), subject to the third-party-material notice in that license.

---

## Citation

```bibtex
@article{anonymous2026breaking,
  title   = {Breaking the Assumptions: Auditing Input-Side Jailbreak Defenses Against Semantic Attacks},
  author  = {Anonymous},
  year    = {2026}
}
```

*Keywords: Large Language Models, AI Safety, Semantic Jailbreaks, Certified Robustness, Adversarial Robustness, Defense Auditing.*
