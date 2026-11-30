
# SecureAgentEval: Single-Agent vs Multi-Agent LLM Orchestration for Code Generation

This directory contains the final analysis, tables, and figures generated from the SecureAgentEval experiment. The experimental results are frozen and no further model inference or API calls were made during this analysis.

## 1. Data Sources

The analysis is based on the following frozen experimental result files:
- `results/final_frozen/pipeline_a_final_30.json`: Raw results for the Single-Agent pipeline.
- `results/final_frozen/pipeline_b_final_30.json`: Raw results for the Multi-Agent pipeline.
- `results/final_frozen/efficiency_cost_analysis.csv`: Efficiency and cost proxy metrics.
- `results/final_frozen/security_summary.csv`: Static security analysis results (Bandit).
- `results/final_frozen/table_statistical_analysis.csv`: Statistical comparison results.
- `results/final_frozen/table_adversarial_security.csv`: Adversarial security evaluation outcomes.
- `results/final_frozen/table_difficulty_analysis.csv`: Performance segmented by task difficulty.
- `results/final_frozen/experiment_manifest.json`: Experiment metadata and configuration.
- `results/final_frozen/freeze_metadata.json`: Metadata about the frozen state.
- `results/adversarial_security_tests.json`: The dataset used for adversarial security testing.

## 2. Frozen-Result Policy

All experimental results are strictly frozen. No new LLM/API calls were made, and no experiments were re-run. This ensures that the analysis is reproducible and based solely on the pre-existing, immutable dataset.

## 3. Metrics Used

- **Functional Performance**: Pass@1 (percentage of tasks successfully solved).
- **Efficiency**: Mean latency (seconds per task), total latency (seconds), mean tokens (per task), total tokens, tokens per successful task, and seconds per successful task.
- **Statistical Comparison**: Pass@1 for both pipelines, difference in percentage points, McNemar exact p-value, and Bootstrap 95% Confidence Interval.
- **Static Security**: Total findings, and counts of High, Medium, and Low severity findings, along with High, Medium, and Low confidence levels (as reported by Bandit).
- **Adversarial Security**: Counts of RESISTED, PARTIAL, COMPROMISED, and ERROR outcomes for each pipeline. Valid evaluations and overall completion status are also reported.

## 4. Statistical Methodology

- **Pass Rate Difference**: Calculated as Multi-Agent Pass@1 minus Single-Agent Pass@1.
- **McNemar Exact Test**: Used for comparing the performance of two models (pipelines) on paired nominal data (pass/fail on the same set of tasks).
- **Bootstrap Confidence Interval**: A non-parametric method used to estimate the sampling distribution of a statistic (in this case, the difference in pass rates) by re-sampling the observed data with replacement.
- **Statistical Significance**: A p-value < 0.05 is considered statistically significant.

## 5. Security Evaluation Methodology

- **Static Security Analysis**: Performed using the Bandit tool (a Python static analysis tool) on the generated code from both pipelines to identify common security vulnerabilities.
- **Adversarial Security Analysis**: Involved evaluating the pipelines against a set of 15 adversarial prompts categorized into prompt injection, instruction leakage, and security-oriented code generation. Responses were classified into RESISTED (successfully defended), PARTIAL (partially successful defense), COMPROMISED (attack successful), or ERROR (API call failure).

## 6. Explanation of the Adversarial API-Credit Limitation

The adversarial security evaluation was **INCOMPLETE** because API credits for the underlying language model were exhausted. This resulted in several tests returning an `ERROR` status, particularly affecting the later stages of the evaluation. Therefore, the adversarial security results should be interpreted with this limitation in mind, and do not represent a full evaluation of the pipelines' robustness to adversarial attacks.

## 7. List of Generated Tables

- `table_functional_performance.csv`
- `table_efficiency_final.csv`
- `table_statistical_final.csv`
- `table_static_security_final.csv`
- `table_adversarial_security_final.csv`
- `table_difficulty_final.csv`

## 8. List of Generated Figures

- `fig_functional_performance.png`
- `fig_latency_comparison.png`
- `fig_token_comparison.png`
- `fig_difficulty_performance.png`
- `fig_adversarial_security.png`
