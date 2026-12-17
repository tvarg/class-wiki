# Building Optimization Tools

**Summary**: The software used to run building design optimization: custom code, general-purpose packages like MATLAB and modeFRONTIER, and building-specific tools like GenOpt and BEopt.

**Sources**: raw/buildingg_design_review.pdf

**Last updated**: 2026-12-17

---

## Three categories

The review sorts tools into three categories (source: buildingg_design_review.pdf).

### 1. Custom programmed algorithms

These are flexible but need advanced programming skills. Implementation details are rarely reported, so they are hard to assess (source: buildingg_design_review.pdf).

### 2. General optimization packages

- **modeFRONTIER** (source: buildingg_design_review.pdf).
- **MATLAB.** Common for both controls and design. It offers many algorithms, post-processing, a GUI, Excel links, databases and custom features (source: buildingg_design_review.pdf).

### 3. Special tools for building design

- **[[genopt]]** (LBNL, Wetter) is a generic optimizer coupled with any simulator that uses text input and output (EnergyPlus, TRNSYS, Dymola, IDA-ICE, DOE-2, Radiance) (source: buildingg_design_review.pdf).
  - Built-in algorithms: Golden Section, Fibonacci, Nelder–Mead, Discrete Armijo, Hooke–Jeeves, Coordinate Search, PSO, and hybrid PSO + Hooke–Jeeves (source: buildingg_design_review.pdf).
  - Written in Java and extensible. The review's authors added a simple GA, NSGA-II and a parallel pattern search (source: buildingg_design_review.pdf).
  - Supports parallel processing, filtering of duplicate evaluations, a mesh generator and parametric runs (source: buildingg_design_review.pdf).
- **BEopt** (NREL) uses sequential search with DOE-2.2 or EnergyPlus for residential zero-net-energy design. It has an easy GUI, multithreading, training videos, and finds multiple near-optimal designs (source: buildingg_design_review.pdf).
- **MultiOpt** (Chantrelle et al.) uses NSGA-II with TRNSYS for renovation, linked to financial and environmental databases (source: buildingg_design_review.pdf).
- **GENE_ARCH** (Caldas) is a micro-GA and Pareto-GA generative design system using DOE-2 (source: buildingg_design_review.pdf).
- **ParaGen** (Turrin et al.) combines parametric modelling, simulation and a GA to explore design alternatives (source: buildingg_design_review.pdf).
- Others: Charron & Athienitis (GA with TRNSYS), Tuhus-Dubrow & Krarti (MATLAB GA with DOE-2), Lee (CFD with a multi-island GA) (source: buildingg_design_review.pdf).
- **Commercial:** IES and DesignBuilder had recently added optimizers, with no implementation details published (source: buildingg_design_review.pdf). **Possibly outdated**: this describes the field as of the 2014 review and needs checking against newer sources.

Most tools in category 3 are GAs coupled to a whole-building simulation program (source: buildingg_design_review.pdf).

## What a practical tool needs

For everyday use by a design team (source: buildingg_design_review.pdf):

- satisfactory performance
- a graphical user interface
- the ability to find multiple solutions with similar performance
- parallel processing
- hybrid operation

## Future wish list

The review lists features for future tools (source: buildingg_design_review.pdf). **Possibly outdated**: this describes the field as of the 2014 review and needs checking against newer sources. Some of these features may now exist in current tools.


- **Algorithms:**
  - many algorithm types plus multi-objective options
  - user-defined solutions in the initial population
  - grid search
  - adaptive precision
  - discrete and continuous variables
  - penalty and barrier constraints
- **Performance:** parallel processing (multi-core and cluster), filtering of duplicate evaluations, and pause/resume.
- **Results and interface:** a results database, and a GUI showing the 3D model for each solution.
- **Libraries:**
  - objective functions, including custom ones
  - simple geometries and materials with cost and environmental data
- **Advanced features:**
  - multi-disciplinary hierarchical optimization
  - surrogate model training
  - calibration from measured data
  - BIM import
  - links to building-automation hardware
  - sensitivity and uncertainty analysis

## Related pages

- [[building-performance-simulation]]
- [[genetic-algorithms]]
- [[particle-swarm-optimization]]
- [[direct-search-methods]]
- [[hybrid-optimization-algorithms]]
- [[surrogate-models]]
- [[algorithms-for-optimization-of-building-design]]
- [[building-design-optimization]]
- [[genopt]]
- [[optimization-in-the-design-process]]
