# Genetic Algorithms

**Summary**: Population-based evolutionary algorithms that "evolve" candidate solutions by natural selection. They are the most popular optimization method in the building design literature reviewed.

**Sources**: raw/buildingg_design_review.pdf

**Last updated**: 2026-12-17

---

## How they work

A genetic algorithm (GA) uses the principle of natural selection to evolve a set of solutions towards an optimum (source: buildingg_design_review.pdf). GAs are population-based and handle non-linear problems with discontinuities and many local minima efficiently (source: buildingg_design_review.pdf). They are probabilistic (stochastic), not deterministic (source: buildingg_design_review.pdf).

## Uses in building design

The review cites many applications (source: buildingg_design_review.pdf):

- fabric construction, HVAC system size and control strategy at the same time (Wright & Farmani)
- minimizing annual energy use (Coley & Schukat)
- Mediterranean buildings (Znouda et al.)
- urban building energy-efficiency potential (Oliveira Panão et al.)
- ceiling form for uniform daylight (Rakha & Nassar)
- refurbishment (Pernodet et al.)
- building form (Yi & Malkawi)
- envelope design (Tuhus-Dubrow & Krarti)

## Variants

- **NSGA-II** (Non-dominated Sorting Genetic Algorithm II, by Deb) is one of the most popular multi-objective GAs. It was used by Magnier & Haghighat, Chantrelle et al. (the MultiOpt tool), Evins et al. and Palonen et al. (source: buildingg_design_review.pdf). See [[multi-objective-optimization]].
- **Omni-optimizer**, and a hybrid of it with Hooke–Jeeves (Palonen et al.) (source: buildingg_design_review.pdf).
- **Micro-GA**, used in GENE_ARCH by Caldas & Norford (source: buildingg_design_review.pdf).
- **Boundary-based fast GA** for land use (Cao et al.) and a **multi-island GA** with CFD (Lee) (source: buildingg_design_review.pdf).

## Performance

- Tuhus-Dubrow & Krarti found the GA more efficient than PSO and sequential search when more than ten parameters were optimized. It found the optimum to within 0.5% using less than 50% of the iterations the others needed (source: buildingg_design_review.pdf).
- Bichiou & Krarti found the GA gave the best performance, with time savings of up to 70% vs. sequential search (source: buildingg_design_review.pdf).
- Wright & Alajmi found the GA insensitive to its control-parameter settings (source: buildingg_design_review.pdf).
- In Wetter & Wright's comparison, the GA got close to a solution with few simulations (source: buildingg_design_review.pdf).
- **Limitation:** a random initial population plus stochastic operators cannot guarantee a better solution than common practice would suggest. Seeding the initial population with user-defined cases helps (source: buildingg_design_review.pdf).

## Other evolutionary methods

[[particle-swarm-optimization]], simulated annealing (SA) and ant colony optimization are popular in general but rare in building design papers (source: buildingg_design_review.pdf). Michalek et al. used GA and SA for architectural layout (source: buildingg_design_review.pdf). CMA-ES and harmony search also appear (source: buildingg_design_review.pdf). See [[hybrid-optimization-algorithms]].

## Related pages

- [[building-design-optimization]]
- [[multi-objective-optimization]]
- [[hybrid-optimization-algorithms]]
- [[direct-search-methods]]
- [[building-optimization-tools]]
- [[algorithms-for-optimization-of-building-design]]
- [[particle-swarm-optimization]]
