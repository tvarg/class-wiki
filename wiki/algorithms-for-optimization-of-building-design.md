# Algorithms for Optimization of Building Design: A Review

**Summary**: Summary of Machairas, Tsangrassoulis & Axarli (2014), a review of the optimization algorithms, tools, performance models, objectives and design variables used in simulation-based building design optimization.

**Sources**: raw/buildingg_design_review.pdf

**Last updated**: 2026-12-17

---

## Citation

Machairas, V., Tsangrassoulis, A., & Axarli, K. (2014). Algorithms for optimization of building design: A review. *Renewable and Sustainable Energy Reviews*, 31, 101–112. DOI: [10.1016/j.rser.2013.11.036](https://doi.org/10.1016/j.rser.2013.11.036)

```bibtex
@article{Machairas_2014, title={Algorithms for optimization of building design: A review}, volume={31}, ISSN={1364-0321}, url={http://dx.doi.org/10.1016/j.rser.2013.11.036}, DOI={10.1016/j.rser.2013.11.036}, journal={Renewable and Sustainable Energy Reviews}, publisher={Elsevier BV}, author={Machairas, Vasileios and Tsangrassoulis, Aris and Axarli, Kleo}, year={2014}, month=Mar, pages={101–112} }
```

BibTeX fetched from doi.org.

Note: the raw file name contains a typo ("buildingg"); it is kept as-is because `raw/` is immutable.

## Scope and method

- The review covers problems where the objective function (or part of it) is evaluated with whole-building performance simulation, usually on an annual basis. Structural design and building-controls optimization are excluded (source: buildingg_design_review.pdf).
- Literature was found through ScienceDirect: a search for "Optimization AND Building" returned 1585 papers up to 2012, cut to 300 by title, and 66% of those were then removed because they dealt with controls or structural design (source: buildingg_design_review.pdf).
- About 50% of the papers on these keywords appeared in the last 5 years before publication, so the field was young and growing (source: buildingg_design_review.pdf). **Possibly outdated**: this describes the field as of the 2014 review and needs checking against newer sources.

## Key takeaways

1. **Why optimize.** Brute-force parametric analysis with detailed simulation is too expensive. Optimization explores the solution space more efficiently, but cannot guarantee the true optimum (source: buildingg_design_review.pdf). See [[building-design-optimization]].
2. **Multiple objectives.** These are handled either with a weighted sum or with a Pareto front (source: buildingg_design_review.pdf). See [[multi-objective-optimization]].
3. **Algorithms.** Simulation outputs are non-linear and discontinuous, so derivative-free methods dominate: [[genetic-algorithms]] (most common), [[particle-swarm-optimization]], [[direct-search-methods]], and [[hybrid-optimization-algorithms]] (source: buildingg_design_review.pdf).
4. **Recommended approach.** Use an evolutionary algorithm for the global search, then a direct search method to refine the result (source: buildingg_design_review.pdf).
5. **Tools.** These fall into three groups: custom code, general packages (MATLAB, modeFRONTIER), and building-specific tools (GenOpt, BEopt and others) (source: buildingg_design_review.pdf). See [[building-optimization-tools]].
6. **Performance evaluation.** Options are simplified analytical models, [[surrogate-models]], and detailed [[building-performance-simulation]] (source: buildingg_design_review.pdf).
7. **Targets.** Common goals are energy, life-cycle cost, CO₂ and thermal comfort. Common variables are geometry, orientation, envelope, glazing, HVAC and shading (source: buildingg_design_review.pdf). See [[objective-functions]] and [[design-variables]].
8. **Reducing computing time.** [[sensitivity-analysis]] and uncertainty analysis can shrink the problem before optimizing (source: buildingg_design_review.pdf).
9. **Future.** The paper proposes a 6-step design framework and a wish list for future tools (source: buildingg_design_review.pdf). See [[optimization-in-the-design-process]].

## Reported results

Studies cited in the review report energy or cost improvements (source: buildingg_design_review.pdf):

| Study (as cited) | Result |
|---|---|
| Bambrook et al. | Up to 94% lower heating/cooling demand vs. the BASIX requirement (Sydney house) |
| Anderson et al. | 60% lower source energy (Sacramento home, BEopt) |
| Griego et al. | ~52% annual energy savings (Salamanca, Mexico) |
| Ihm & Krarti | 50% lower energy use vs. current practice (Tunisia) |
| Eisenhower et al. | 45% annual energy reduction and doubled thermal comfort |
| Hasan et al. | 23–49% lower space-heating energy (Finnish house) |
| Kämpf et al. | Up to 30% lower primary energy |

**Caution**: these come from different climates, baselines and objectives, so they should not be compared directly or averaged.

## Conclusions of the authors

- Research on building design optimization was still small compared with research on building-control optimization (source: buildingg_design_review.pdf). **Possibly outdated**: this describes the field as of the 2014 review and needs checking against newer sources.
- An optimization study coupled to whole-building simulation is computationally expensive, so choosing an efficient algorithm matters (source: buildingg_design_review.pdf).
- Optimization is used mostly in the preliminary design phase of new buildings and in retrofits (source: buildingg_design_review.pdf).
- Expert judgment can be used to simplify the problem and shrink the search space (source: buildingg_design_review.pdf).
- Offering a diversity of near-optimal solutions helps decision-making more than a single optimum does (source: buildingg_design_review.pdf).
- The cost of an optimization study can be paid back through energy and investment savings (source: buildingg_design_review.pdf).
- The paper closes by quoting Peippo et al.: optimization does not remove the subjective, creative nature of design. It reflects only the "state-of-the-art of readily quantifiable design options" (source: buildingg_design_review.pdf).

## Related pages

- [[building-design-optimization]]
- [[multi-objective-optimization]]
- [[genetic-algorithms]]
- [[particle-swarm-optimization]]
- [[direct-search-methods]]
- [[hybrid-optimization-algorithms]]
- [[surrogate-models]]
- [[building-performance-simulation]]
- [[building-optimization-tools]]
- [[objective-functions]]
- [[design-variables]]
- [[sensitivity-analysis]]
- [[optimization-in-the-design-process]]
- [[genopt]]
- [[life-cycle-cost]]
- [[thermal-comfort]]
- [[measurement-and-animism]]
