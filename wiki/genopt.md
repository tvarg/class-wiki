# GenOpt

**Summary**: A generic optimization program by Michael Wetter (LBNL) that minimizes a cost function evaluated by an external building simulation program. It is the optimizer used most often in the reviewed literature.

**Sources**: raw/buildingg_design_review.pdf

**Last updated**: 2026-12-17

---

*Stub page: currently based only on the optimization review.*

## What it is

- A generic optimization program for minimizing a cost function evaluated by an external simulation program (source: buildingg_design_review.pdf).
- It is one of the most commonly used tools in the reviewed studies (source: buildingg_design_review.pdf). See [[building-optimization-tools]].

## Coupling

GenOpt works with any simulation program that reads its input from text files and writes its output to text files. Examples include EnergyPlus, TRNSYS, Dymola, IDA-ICE, DOE-2 and Radiance (source: buildingg_design_review.pdf). See [[building-performance-simulation]].

## Algorithms included

- Golden Section and Fibonacci, for one-dimensional problems (source: buildingg_design_review.pdf)
- Nelder–Mead simplex (source: buildingg_design_review.pdf)
- Discrete Armijo gradient (source: buildingg_design_review.pdf)
- Hooke–Jeeves and Coordinate Search, which are pattern-search methods (source: buildingg_design_review.pdf)
- [[particle-swarm-optimization]] (source: buildingg_design_review.pdf)
- Hybrid PSO + Hooke–Jeeves (source: buildingg_design_review.pdf)

The source code is open (Java), so users can add algorithms. The review's authors added a simple GA, NSGA-II, a synchronous parallel pattern search, and a hybrid version (source: buildingg_design_review.pdf). See [[genetic-algorithms]], [[direct-search-methods]] and [[hybrid-optimization-algorithms]].

## Other features

Parallel processing, filtering of already-evaluated designs, a mesh generator, and parametric runs (source: buildingg_design_review.pdf).

**Possibly outdated**: this describes GenOpt as of the 2014 review. Current versions and features need checking.

## Related pages

- [[building-optimization-tools]]
- [[particle-swarm-optimization]]
- [[direct-search-methods]]
- [[hybrid-optimization-algorithms]]
- [[building-performance-simulation]]
- [[algorithms-for-optimization-of-building-design]]
