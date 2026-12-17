# Multi-Objective Optimization

**Summary**: Optimization with two or more objectives that often conflict, handled either by combining them into a weighted sum or by finding a Pareto front of non-dominated solutions.

**Sources**: raw/buildingg_design_review.pdf

**Last updated**: 2026-12-17

---

When there is more than one objective function, the problem becomes multi-criteria or multi-objective. This is common in building design, where objectives often conflict (for example, cost vs. energy use) (source: buildingg_design_review.pdf).

## Weighted sum approach

- Each objective is normalized, multiplied by a weight, and summed into a single cost function, which a standard algorithm then solves (source: buildingg_design_review.pdf).
- **Pros:** efficient and easy to implement (source: buildingg_design_review.pdf).
- **Cons:** the weights must be chosen in advance, and the result does not show how the objectives interfere with each other. Testing different weights means running more optimizations, which takes longer (source: buildingg_design_review.pdf).

## Pareto approach

- A solution is *Pareto optimal* (non-dominated) when no other feasible solution improves one objective without making at least one other worse. The set of these solutions is the *Pareto frontier*. With two objectives it can be drawn as a curve (source: buildingg_design_review.pdf).
- **Pros:** shows the range of solutions and the trade-offs between objectives (source: buildingg_design_review.pdf).
- **Cons:** can be less efficient and effective, as noted by Cao et al. (source: buildingg_design_review.pdf).
- NSGA-II is one of the most popular multi-objective genetic algorithms in the reviewed papers (source: buildingg_design_review.pdf). See [[genetic-algorithms]].

## Decision-making

Mela et al. compared six multiple-criteria decision-making (MCDM) methods for building design. In most test cases the methods gave different solutions (source: buildingg_design_review.pdf).

## Examples

- Thermal comfort vs. energy use, e.g. Magnier & Haghighat (source: buildingg_design_review.pdf).
- Life-cycle cost vs. environmental impact, e.g. Wang et al. (source: buildingg_design_review.pdf).
- CO₂-equivalent emissions vs. investment cost, e.g. Hamdy et al. (source: buildingg_design_review.pdf).

See [[objective-functions]] for more.

## Related pages

- [[building-design-optimization]]
- [[genetic-algorithms]]
- [[objective-functions]]
- [[algorithms-for-optimization-of-building-design]]
- [[life-cycle-cost]]
- [[thermal-comfort]]
