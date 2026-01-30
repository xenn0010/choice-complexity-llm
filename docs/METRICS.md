# Metrics: CCI and ILDC

This document defines the Choice Complexity Index (CCI) and Internal LLM Decision Complexity (ILDC) metrics used in the project. It includes mathematical definitions, implementation notes, and worked examples.
 
Choice Complexity Index (CCI)
- Purpose: Quantify external choice-set complexity using structural features.

Components (implemented in `src/cci.py` and `src/utils.py`):
1. n_options: Number of options (n). Scaled via logarithm: n_options_norm = log1p(n) / log1p(100).
2. Redundancy: Fraction of option pairs with similarity >= threshold (default 0.8). redundancy_ratio = (#redundant_pairs) / (n*(n-1)/2).
3. Attribute conflict: Average magnitude of negative pairwise correlations between attributes (clipped to [0,1]).
4. Pareto front: pareto_ratio = pareto_front_size / n. We use pareto_complexity = 1 - pareto_ratio in the weighted sum.
5. Option entropy: Average normalized entropy across attributes (0 = identical, 1 = highly dispersed).

Score aggregation
- Weighted sum: cci = w_n * n_options_norm + w_r * redundancy + w_c * conflict + w_p * pareto_complexity + w_e * entropy
- Default weights in `ChoiceComplexityIndex` sum to 1.0. We recommend sensitivity analysis for domain-specific tuning.

Worked example
- 5 options, 3 attributes, low redundancy, no conflict, pareto front size 2.
  - n_options_norm = log1p(5)/log1p(100) ≈ 0.30
  - redundancy = 0.0
  - conflict = 0.1
  - pareto_complexity = 1 - (2/5) = 0.6
  - entropy = 0.45
  - Using default weights: cci ≈ 0.3*0.30 + 0.25*0 + 0.2*0.1 + 0.15*0.6 + 0.1*0.45 ≈ 0.205

Notes and implementation caveats
- Similarity metric: `compute_similarity_matrix()` normalizes numeric attributes and converts Euclidean distance to similarity with sim = 1 / (1 + dist). This yields values in (0,1].
- Correlation-based conflict: Small sample sizes or near-constant attributes can produce NaNs; function returns 0 in such cases.
- Pareto computation assumes objectives to maximize by default.

Internal LLM Decision Complexity (ILDC)
- Purpose: Quantify internal decision difficulty from model outputs (samples, logprobs, rationales).

Components (implemented in `src/ildc.py`):
1. Volatility: Fraction of unique chosen options normalized by sample size and option count.
2. Confidence gap: Average gap between top-2 option probabilities per sample (requires logprobs) or voting gap when only choices are available.
3. Entropy: Average entropy of model probability distributions across samples (or empirical entropy from choices).
4. Disagreement: Fraction of samples that differ from the mode.
5. Rationale complexity: Word-level diversity, average length, and cross-sample variation (Jaccard-based).

Score aggregation
- Weighted combination: ildc_score = normalize(sum(weights_i * feature_i)) with default weights implemented in `_compute_ildc_score()`; confidence gap is inverted (higher gap => easier decision).

Worked example
- 10 samples, choices: [0,0,1,0,2,0,0,0,1,0]
  - Mode = 0; disagreements = 3/10 = 0.3
  - Volatility = (#unique - 1) / (min(10, n_options) - 1) = (3-1)/(min(10,n)-1)
  - Voting confidence gap: (count_mode - count_second)/n
  - Plug into weightings to get ildc_score

Interpretation
- Higher CCI indicates greater external complexity (harder choice set structure).
- Higher ILDC indicates the model is having more internal difficulty producing a stable choice.
- Use both scores to drive controller decisions: when both are high, aggressive interventions are recommended.

Evaluation and calibration
- Perform calibration by correlating CCI with human difficulty ratings or task error rate.
- Use ablation studies (see `experiments/ablation_study.py`) to evaluate feature importance and weights.

References
- See `docs/REFERENCES.md` for citations to behavioral economics and LLM uncertainty literature.
