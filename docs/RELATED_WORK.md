# Related Work

This file expands the literature review and situates this work relative to adjacent work in behavioral economics, LLM uncertainty, RAG, and decision-making.

See `docs/REFERENCES.md` for full citations and BibTeX entries.

Key areas covered
- Behavioral economics and choice overload
- Bounded rationality and satisficing
- LLM uncertainty quantification and self-consistency
- Retrieval-Augmented Generation (RAG) and tool selection as choice problems
- Human evaluation and experimental methods in AI

Added discussion points
- Compare to SITAlign (Chehade et al., 2025): SITAlign focuses on aligning generation via satisficing thresholds in decoding, whereas our work focuses on option-set complexity and model deliberation signals to decide when and how to apply satisficing.
- Contrast with CLAI (Zhang et al., 2025): CLAI adapts token budgets to cognitive load. Our ILDC measures internal decision difficulty (volatility, confidence) instead of token-based cost. The two approaches are complementary: CLAI could inform ILDC thresholds.
- RAG implications: Retrieval systems returning top-K documents create natural choice sets (which answer to synthesize). CCI can be applied to determine when to prune or cluster retrieved items; controller policies can limit retrieval depth dynamically.
- Human studies: Emphasize need for within-subjects designs to compare controller strategies with human participants. Recommend Likert scales for perceived cognitive load and forced-choice preference tasks.

Open gaps and potential collaborations
- Cognitive modelling: linking ILDC signals to process-tracing measures (response time, mouse-tracking) in human experiments.
- Tooling: integrate with LangChain/LlamaIndex to apply controller policies in retrieval pipelines.
- Theoretical analysis: provide PAC-style bounds for when two-tier control improves decision accuracy under noisy preference signals.
