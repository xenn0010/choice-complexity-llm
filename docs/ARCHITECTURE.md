# System Architecture

This document describes the system design and module interactions for the two-tier Decision-Theoretic Choice Complexity framework.

Overview
- Two-tier architecture:
  - Tier A (External): Choice Complexity Index (CCI) — analyzes the option set structure.
  - Tier B (Internal): Internal LLM Decision Complexity (ILDC) — analyzes the model's internal signals (choices, logprobs, rationales).
  - Controller: Combines CCI and ILDC to apply inference-time interventions (prune, cluster, satisficing, clarify, hierarchical).
  - LLM Adapter: Abstracts backend (mock / OpenAI / local) and provides unified choice APIs.
  - Datasets: Synthetic and consumer-choice generators for reproducible experiments.

Module responsibilities
- src/cci.py
  - Computes CCI features (option count, redundancy, attribute conflict, Pareto structure, option entropy).
  - Returns a normalized CCI score and a feature dict (CCIFeatures).

- src/ildc.py
  - Computes ILDC features from repeated model samples or logprob traces (volatility, confidence gap, entropy, disagreement, rationale complexity).
  - Provides batch APIs for evaluation.

- src/llm_adapter.py
  - Provides `LLMAdapter` with a unified `choose()` interface for different backends.
  - Produces choices, rationales, confidence proxies and latency/tokens metadata.

- src/controller.py
  - Implements `ChoiceComplexityController` that decides and applies interventions based on thresholds and features.
  - Implements pruning (top-k / diverse / pareto), clustering (hierarchical), satisficing and clarifying question generation.

- src/datasets.py
  - SyntheticChoiceGenerator and ConsumerChoiceGenerator to produce reproducible choice sets with controlled redundancy, conflict, decoys and Pareto structure.

High-level data flow

```
                   Decision Problem (options with attributes)
                                 │
                 ┌───────────────┴───────────────┐
                 │                               │
             CCI Calculator                  LLM Adapter
             (src/cci.py)                   (src/llm_adapter.py)
                 │                               │
         cci_score + features           model choices / logprobs
                 │                               │
                 └──────────────┬────────────────┘
                                │
                            ILDC Module
                            (src/ildc.py)
                                │
                        ildc_score + features
                                │
                           Controller
                         (src/controller.py)
                                │
               intervention (prune / cluster / clarify)
                                │
                             Output
```

Design notes
- Decoupling: CCI operates solely on option set features; ILDC uses model outputs. This separation allows offline diagnostics and online control.
- Extensibility: Controller strategies are configurable (thresholds, max options, pruning strategy). New metrics can be added to CCI/ILDC without changing controller logic.
- Backend-agnostic LLMs: `LLMAdapter` isolates API-specific code (OpenAI, local models, or mock) so experiments are reproducible without paid APIs.

Reproducibility guidance
- Use the dataset generators in `src/datasets.py` with a fixed seed to reproduce experiments.
- Store experimental configs in `configs/*.yaml` and results in `results/*` so runs can be replicated exactly.
