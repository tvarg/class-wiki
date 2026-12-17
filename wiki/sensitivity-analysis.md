# Sensitivity Analysis

**Summary**: Methods that find which design parameters most affect building performance (sensitivity) and how input variation spreads to outputs (uncertainty), used to shrink an optimization problem before running it.

**Sources**: raw/buildingg_design_review.pdf

**Last updated**: 2026-12-17

---

## Role in optimization

Running sensitivity and uncertainty analysis before optimizing is a good way to simplify problems with a large search space (source: buildingg_design_review.pdf).

- **Uncertainty analysis** shows how parameter variation affects the statistics of key outputs (source: buildingg_design_review.pdf).
- **Sensitivity analysis** finds the parameters that most influence the variation in outputs (source: buildingg_design_review.pdf).

Both definitions are from Eisenhower et al.

## Examples

- Heiselberg et al.: a sensitivity-analysis method for an office building (source: buildingg_design_review.pdf).
- Mechri et al.: analysis of variance (ANOVA) to find the design variables with the most impact on office energy performance (source: buildingg_design_review.pdf).
- Eisenhower et al.:
  - used uncertainty and sensitivity analysis to find the critical parameters
  - filtered out large discontinuities
  - built reduced-order meta-models for subsets of the feasible space
  - optimized with NOMAD
  - in a later study, used the gradient-based IPOPT optimizer on an analytic meta-model (source: buildingg_design_review.pdf)
- Gong et al.: an orthogonal array to assess the significance of seven parameters and how they interact (source: buildingg_design_review.pdf).
- Choudhary et al.: analytical target cascading (ATC), a multi-level framework that passes top-down performance targets to lower levels, applied to thermal and HVAC design (source: buildingg_design_review.pdf).

## Recommendations

- The review's conclusions say early sensitivity analysis can identify the most important parameters for building performance (source: buildingg_design_review.pdf).
- Future tools should include sensitivity and uncertainty analysis to guide the choice of variables and the search direction (source: buildingg_design_review.pdf).

## Related pages

- [[design-variables]]
- [[surrogate-models]]
- [[building-design-optimization]]
- [[algorithms-for-optimization-of-building-design]]
- [[optimization-in-the-design-process]]
