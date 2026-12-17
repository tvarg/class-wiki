# Optimization in the Design Process

**Summary**: How optimization fits into the stages of architectural design, including the review's proposed 6-step framework, which moves from simple models early on to detailed ones and calibration later.

**Sources**: raw/buildingg_design_review.pdf

**Last updated**: 2026-12-17

---

## Historical context

Design moved from paper plans to computer-aided design. That allowed information to flow into building performance tools, and once those tools matured, optimization started to enter the design process (source: buildingg_design_review.pdf). Optimization was already used in both early and late design stages, and future workflows are expected to use it more (source: buildingg_design_review.pdf).

## Proposed 6-step framework (Fig. 3)

The authors propose this framework, with optimization as a decision aid. Run times assume a modern multi-core workstation (source: buildingg_design_review.pdf).

| Step | Activity | Expected runtime | Result |
|---|---|---|---|
| 1 | Preliminary design optimization with simple building models and calculation methods | A few minutes | Several near-optimal solutions |
| 2 | Analyze selected solutions with detailed performance programs | A few hours | The basic architectural form |
| 3 | Design a more detailed geometry model | — | A more detailed model |
| 4 | Optimize the detailed model with performance programs | A few hours | Better performance for the chosen form |
| 5 | Continue the usual design process and start construction-detail planning | — | — |
| 6 | Calibrate the building model with optimization methods (e.g. using measured data) | A few hours | A calibrated model for diagnostics and control |

## Role of the designer

- Designers can deliver good solutions without optimization, but their expertise is valuable for narrowing the search space (source: buildingg_design_review.pdf).
- The best tools let researchers use expert knowledge to shrink the problem or steer the search (source: buildingg_design_review.pdf).
- Rapone & Saro note that offering a variety of good solutions helps decision-making more than a single optimum does (source: buildingg_design_review.pdf).
- Peippo et al. (quoted with agreement) say optimization does not remove the subjective, creative nature of design. It reflects only the state of the art of quantifiable options, but it helps designers find sound low-energy solutions (source: buildingg_design_review.pdf).

## Cost-effectiveness

Energy-efficiency gains often pay for an optimization study, especially for large buildings. As tools get easier to use, optimization should become worthwhile for small projects too (source: buildingg_design_review.pdf).

## Related pages

- [[building-design-optimization]]
- [[building-optimization-tools]]
- [[surrogate-models]]
- [[sensitivity-analysis]]
- [[algorithms-for-optimization-of-building-design]]
