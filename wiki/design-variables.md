# Design Variables

**Summary**: The parameters an optimization is allowed to change, such as orientation, shape, insulation, glazing, HVAC and shading. Their number and resolution strongly affect computing time.

**Sources**: raw/buildingg_design_review.pdf

**Last updated**: 2026-12-17

---

## Typical variables

- **New buildings:** geometry and construction can both change. **Retrofits:** only construction options can change (source: buildingg_design_review.pdf).
- **Common variables** (source: buildingg_design_review.pdf):
  - orientation
  - building shape
  - wall dimensions
  - wall and roof thickness and materials
  - glazing type
  - window-to-wall ratio
  - thermal mass
  - air tightness
  - light intensity
  - HVAC size and options
  - shading
- The review's conclusions name construction materials, geometry and orientation, HVAC design and shading as the typical variables (source: buildingg_design_review.pdf).

## Types and bounds

- Variables are continuous or discrete and usually have simple lower and upper bounds ("box" constraints) (source: buildingg_design_review.pdf).
- Discrete variables usually have 2–10 options. Continuous variables are given a set precision, which gives a similar number of options (source: buildingg_design_review.pdf).
- Purely discrete options (e.g. insulation of 3–5–8–10 cm) can rule out some direct search methods, unless they are described as continuous with a set precision (source: buildingg_design_review.pdf). See [[direct-search-methods]].

## Problem size vs. run time

- More variables means fewer options per variable if the study is to converge within a couple of thousand simulations. Run time depends heavily on this balance (source: buildingg_design_review.pdf).
- For large problems a computer cluster may help (Turrin et al.) (source: buildingg_design_review.pdf).
- Expert knowledge, local building codes, material costs and local contractor experience can all narrow the options (source: buildingg_design_review.pdf).
- No rules for choosing variables and objectives could be drawn from the literature (source: buildingg_design_review.pdf).
- [[sensitivity-analysis]] can identify the most influential variables in advance (source: buildingg_design_review.pdf).

## Related pages

- [[objective-functions]]
- [[sensitivity-analysis]]
- [[building-design-optimization]]
- [[algorithms-for-optimization-of-building-design]]
