# Building Performance Simulation

**Summary**: Detailed software models (e.g. EnergyPlus, TRNSYS, IDA-ICE) that calculate a building's energy use, comfort, daylight and emissions. They are the usual way to evaluate the objective function in building design optimization.

**Sources**: raw/buildingg_design_review.pdf

**Last updated**: 2026-12-17

---

## Three ways to evaluate performance

The review groups methods into three types (source: buildingg_design_review.pdf):

1. **Simplified analytical models.** Only suitable for simple problems. They allow the true optimum to be found, e.g. by brute force, and give results almost instantly. Their results can seed a detailed analysis. Examples include Adamski, Marks, D'Cruz & Radford, Jedrzejuk & Marks, and Castro-Lacouture et al. (source: buildingg_design_review.pdf).
2. **[[surrogate-models]]**.
3. **Detailed building simulation models.** These are the state of the art and the focus of the review (source: buildingg_design_review.pdf).

## Programs mentioned

- **TRNSYS, IDA-ICE, DOE-2, EnergyPlus, APACHE, Ecotect, Radiance** and CFD tools are the most used (source: buildingg_design_review.pdf).
- **BuildOpt** is built on smooth models, which makes it suited to optimization (Wetter & Polak) (source: buildingg_design_review.pdf).
- **IDA-ICE** generates a differential-algebraic equation (DAE) system and solves it all at once, which may suit direct search. No comparative study of algorithms with IDA-ICE was found (source: buildingg_design_review.pdf).
- The **Modelica "Buildings" library** can compute differentiable objective functions (source: buildingg_design_review.pdf).
- **BCVTB** (Building Controls Virtual Test Bed) couples EnergyPlus, ESP-r, Radiance, MATLAB and Modelica for co-simulation. It is mainly used for controls (source: buildingg_design_review.pdf).

## Inputs and outputs

- **Inputs:** climate data, geometry, materials, occupancy and other schedules, and HVAC description and operation (source: buildingg_design_review.pdf).
- **Outputs:** energy use, thermal and visual comfort, daylight use, and environmental data such as CO₂-equivalent emissions (source: buildingg_design_review.pdf).
- These tools are considered mature. Standards such as ASHRAE 140-2001 and BESTEST exist to validate them (source: buildingg_design_review.pdf).

## Issues for optimization

- **Discontinuities.** Wetter & Wright found that simulation programs often contain code features that cause discontinuities in the cost function. Algorithms that need smoothness may then fail (source: buildingg_design_review.pdf). See [[direct-search-methods]].
- **Run time.** One detailed simulation takes seconds to hours. A study needs a few hundred to several thousand evaluations, so total run time is often several hours (source: buildingg_design_review.pdf).
- **Wish list for future programs** (source: buildingg_design_review.pdf):
  - save the building's warm-up state to a file, to cut run time
  - easily adjustable precision (coarse for global search)
  - smooth simulation methods
  - an option to turn off multithreading, so parallel runs don't compete for cores
  - direct programming interfaces instead of text-file input and output, which causes heavy disk traffic
- Adopting BIM made it easier to transfer models from architectural tools to performance tools (source: buildingg_design_review.pdf).

## Related pages

- [[surrogate-models]]
- [[building-optimization-tools]]
- [[building-design-optimization]]
- [[objective-functions]]
- [[algorithms-for-optimization-of-building-design]]
- [[direct-search-methods]]
- [[genopt]]
- [[thermal-comfort]]
