# Surrogate Models

**Summary**: Statistical or machine-learning models (meta-models) trained on simulation results to approximate an expensive building simulation, giving very fast evaluations during optimization.

**Sources**: raw/buildingg_design_review.pdf

**Last updated**: 2026-12-17

---

## Definition

Surrogate models, or meta-models, are statistical models built to approximate computationally expensive simulation codes. Models created through machine learning count as surrogate models (source: buildingg_design_review.pdf). They are one of three ways to evaluate building performance, alongside simplified analytical models and detailed [[building-performance-simulation]] (source: buildingg_design_review.pdf).

## Procedure

Building a surrogate model takes three steps (source: buildingg_design_review.pdf):

1. Build a detailed simulation model, e.g. a thermal model.
2. Run it for many cases to build a database of results.
3. Use those results to train and test the meta-model.

## Techniques

The review names artificial neural networks (ANN), genetic programming, Bayesian networks and support vector machines (SVM) (source: buildingg_design_review.pdf). They can approximate non-linear building behaviour well and allow fast cost-function evaluations (source: buildingg_design_review.pdf).

## Examples

- **Magnier & Haghighat:** an ANN trained on TRNSYS results, combined with NSGA-II (source: buildingg_design_review.pdf).
- **Stavrakakis et al.:** an ANN trained with CFD and optimized with sequential quadratic programming for window design (source: buildingg_design_review.pdf).
- **Wong et al.:** an ANN trained on EnergyPlus for office buildings with daylighting (source: buildingg_design_review.pdf).
- **Zemella et al.:** Evolutionary Neural Network Design (ENN-Design) for façades (source: buildingg_design_review.pdf).
- **Eisenhower et al.:** support vector regression (SVR) meta-models. SVR has one global solution, while an ANN can have many local optima (source: buildingg_design_review.pdf).

## Trade-offs

- Training needs a detailed model run repeatedly. The number of evaluations is probably as large as, or larger than, coupling the optimizer directly to a simulator (source: buildingg_design_review.pdf).
- Expert knowledge of AI is needed, so the approach was still uncommon among practising designers (source: buildingg_design_review.pdf). **Possibly outdated**: this describes the field as of the 2014 review and needs checking against newer sources.
- Useful for building-control problems, where an immediate result is needed, and for large design problems with many local minima (source: buildingg_design_review.pdf).
- The authors judge it is probably faster to optimize directly on the detailed model, which is expected to be available anyway in the later design stages (source: buildingg_design_review.pdf).
- Future tools should be able to create and train surrogate models (source: buildingg_design_review.pdf).

## Related pages

- [[building-performance-simulation]]
- [[building-design-optimization]]
- [[direct-search-methods]]
- [[algorithms-for-optimization-of-building-design]]
- [[building-optimization-tools]]
- [[optimization-in-the-design-process]]
- [[sensitivity-analysis]]
