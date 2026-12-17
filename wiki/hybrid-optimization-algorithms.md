# Hybrid Optimization Algorithms

**Summary**: Combining two or more optimization algorithms, usually a global search (e.g. GA or PSO) followed by a local search (e.g. Hooke–Jeeves). This is the approach the review recommends for building design.

**Sources**: raw/buildingg_design_review.pdf

**Last updated**: 2026-12-17

---

## Principle

The usual procedure is to run a global algorithm to find a near-optimal solution, then use that result as the starting point for a local optimizer (source: buildingg_design_review.pdf). The review's conclusion recommends using an evolutionary algorithm for the global search and a direct search to refine the solution (source: buildingg_design_review.pdf).

## Examples

- **PSO + Hooke–Jeeves** in [[genopt]], used by Hasan et al. for the life-cycle cost of a detached house (source: buildingg_design_review.pdf). See [[particle-swarm-optimization]].
- **A\* graph search + GA**, used by Juan et al. for renovation trade-offs (source: buildingg_design_review.pdf).
- **CMA-ES/HDE** (covariance matrix adaptation evolution strategy plus hybrid differential evolution), used by Kämpf & Robinson for solar energy use (source: buildingg_design_review.pdf).
- **Hamdy et al.:**
  - **PR_GA:** a deterministic algorithm prepares the GA's initial population, reducing randomness so fewer evaluations are needed.
  - **GA_RF:** a deterministic algorithm refines the GA's results, for when high-quality results are needed.
  - **PR-GA-RF:** the two combined (source: buildingg_design_review.pdf).
- **Omni-optimizer + Hooke–Jeeves** (Palonen et al.) (source: buildingg_design_review.pdf).

## Comparative findings

- Kämpf et al. compared CMA-ES/HDE with PSO/HJ on benchmark functions and on real building problems. On the building problems neither algorithm was clearly better, suggesting those problems were neither highly multi-modal nor had just one or two minima. Since the shape of the objective function can't be known in advance, Kämpf suggests CMA-ES/HDE (source: buildingg_design_review.pdf).
- Wetter & Wright found that PSO + Hooke–Jeeves gave the largest cost reduction but needed more simulations (source: buildingg_design_review.pdf).

## Related pages

- [[genetic-algorithms]]
- [[particle-swarm-optimization]]
- [[direct-search-methods]]
- [[building-optimization-tools]]
- [[algorithms-for-optimization-of-building-design]]
- [[genopt]]
- [[life-cycle-cost]]
