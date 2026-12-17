# Direct Search Methods

**Summary**: Deterministic, derivative-free optimization methods that move through the solution space using heuristic rules. They are good at refining solutions but sensitive to discontinuities in the objective function.

**Sources**: raw/buildingg_design_review.pdf

**Last updated**: 2026-12-17

---

## Characteristics

- They need a continuous objective function but do not estimate derivatives (source: buildingg_design_review.pdf).
- They are less effective than derivative-based methods. Torczon showed they are usually more robust for noisy functions, or when derivatives are unavailable or unreliable (source: buildingg_design_review.pdf).
- They are very powerful at improving good solutions, as long as they can handle small discontinuities and local optima (source: buildingg_design_review.pdf).
- They usually cannot handle discrete variables. They need either an expert-supplied starting point or a prior global search (source: buildingg_design_review.pdf).

## Methods mentioned

- **Hooke–Jeeves pattern search:** exploratory moves that trace the objective function on a pattern of points. Used by Peippo et al. (source: buildingg_design_review.pdf).
- **NOMAD / MADS** (mesh adaptive direct search): has rigorous convergence properties. Eisenhower et al. applied it to a surrogate model after correcting the simulation's discontinuities (source: buildingg_design_review.pdf).
- **Nelder–Mead simplex:** popular and can be very efficient. Its robustness is questioned and it can fail (source: buildingg_design_review.pdf).
- **Non-random complex method** of Mitchell & Kaplan, used by Bouchlaghem (source: buildingg_design_review.pdf).
- **Orthogonal array + listing method** (Gong et al.) and the **lattice method** (Saporito et al.) (source: buildingg_design_review.pdf).
- **Sequential search** (BEopt): follows a path to zero net energy and also finds near-optimal alternatives (source: buildingg_design_review.pdf).
- **Coordinate search** and **Discrete Armijo gradient** (in GenOpt) (source: buildingg_design_review.pdf).

## Sensitivity to discontinuities

- Wetter & Wright found that Nelder–Mead and Discrete Armijo performed poorly and should not be used with EnergyPlus. They also saw discontinuities of about 2% in the cost function (source: buildingg_design_review.pdf).
- When discontinuities are small, Hooke–Jeeves performs well with only a few iterations (source: buildingg_design_review.pdf).
- Fixes include simulators built on smooth models (BuildOpt) and adaptive-precision simulation (Wetter & Polak), which cut computing time by a factor of four compared with standard Hooke–Jeeves (source: buildingg_design_review.pdf). See [[building-performance-simulation]].
- Constraint methods such as the death penalty add discontinuities and do not suit direct search (source: buildingg_design_review.pdf).
- Discrete options (e.g. insulation of 3–5–8–10 cm) can rule out some direct search methods, unless they are described as continuous variables with a set precision (source: buildingg_design_review.pdf). See [[design-variables]].

## Related pages

- [[hybrid-optimization-algorithms]]
- [[genetic-algorithms]]
- [[particle-swarm-optimization]]
- [[building-performance-simulation]]
- [[algorithms-for-optimization-of-building-design]]
- [[building-optimization-tools]]
- [[genopt]]
- [[surrogate-models]]
