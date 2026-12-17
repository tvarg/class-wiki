# Particle Swarm Optimization

**Summary**: A population-based evolutionary algorithm for global search. In building design it is mostly used through GenOpt, often combined with the Hooke–Jeeves direct search.

**Sources**: raw/buildingg_design_review.pdf

**Last updated**: 2026-12-17

---

- PSO is the most common of the "other" evolutionary algorithms (PSO, simulated annealing, ant colony) in building design. It is implemented in [[genopt]] (source: buildingg_design_review.pdf).
- Rapone & Saro used PSO to optimize curtain-wall façades of office buildings (source: buildingg_design_review.pdf).
- Hasan et al. combined PSO with Hooke–Jeeves to minimize the life-cycle cost of a detached house (source: buildingg_design_review.pdf).

## Performance

- In Wetter & Wright's comparison, the PSO + Hooke–Jeeves hybrid achieved the biggest cost reduction, but needed more simulations. PSO finds a near-optimal point globally, then Hooke–Jeeves refines it locally (source: buildingg_design_review.pdf).
- Tuhus-Dubrow & Krarti found PSO less efficient than the GA when there were more than ten parameters (source: buildingg_design_review.pdf).
- Kämpf et al. found PSO/HJ often converges to the global minimum for functions with one or two minima, while CMA-ES/HDE does best on highly multi-modal functions (source: buildingg_design_review.pdf).

## Related pages

- [[genetic-algorithms]]
- [[hybrid-optimization-algorithms]]
- [[direct-search-methods]]
- [[building-optimization-tools]]
- [[algorithms-for-optimization-of-building-design]]
- [[genopt]]
