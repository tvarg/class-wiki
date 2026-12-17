# Objective Functions

**Summary**: The quantity an optimization minimizes or maximizes. In building design it is typically energy use, cost (initial, operating or life-cycle), CO₂ emissions, thermal comfort or daylight.

**Sources**: raw/buildingg_design_review.pdf

**Last updated**: 2026-12-17

---

## Common targets

Designers usually try to minimize initial or operating cost, and sometimes life-cycle cost or environmental impact (source: buildingg_design_review.pdf). Russell & Arlani described thirteen investor motivations for starting a building project and stressed matching the objective function to the investor's goals (source: buildingg_design_review.pdf).

### Thermal comfort

See [[thermal-comfort]].

- Often based on Fanger's predicted mean vote (PMV), the most common comfort metric (source: buildingg_design_review.pdf).
- Magnier & Haghighat used the mean absolute PMV, with a penalty on the number of hours where |PMV| > 0.5 (source: buildingg_design_review.pdf).
- Asadi et al. used cumulative discomfort hours (|PMV| > 0.7). Griego et al. also used PMV (source: buildingg_design_review.pdf).
- Bouchlaghem tested six custom comfort-based objectives. Stavrakakis et al. evaluated four comfort measures for natural ventilation (source: buildingg_design_review.pdf).

### Life-cycle cost

See [[life-cycle-cost]].

Life-cycle cost covers the initial investment plus operation, maintenance and repair costs, multiplied by a discount-rate factor (source: buildingg_design_review.pdf). Wang et al. studied the trade-off between life-cycle cost and environmental impact (source: buildingg_design_review.pdf).

### CO₂ emissions

CO₂ was increasingly used as an objective (source: buildingg_design_review.pdf). Examples:

- Evins et al.; Fesanghary et al. (harmony search, life-cycle cost and CO₂-eq)
- Rapone & Saro (façade)
- Zemella et al. (cooling vs. lighting energy)
- Chantrelle et al. (cost, comfort, energy and CO₂)
- Hamdy et al. (CO₂-eq vs. investment cost)

### Other objectives

The review's examples show how varied the targets are (source: buildingg_design_review.pdf):

- land-use allocation objectives (Cao et al.)
- LEED credits (Castro-Lacouture et al.)
- ceiling daylight uniformity (Rakha & Nassar)
- thermal insulation vs. thermal inertia of walls (Sambou et al.)
- solar energy use (Kämpf et al.)
- solar absorption in winter vs. summer (Oliveira Panão et al.)
- layout accessways, lighting, heating and cooling (Michalek et al.)

## Single vs. multi-objective

Both single and multi-objective studies appear. Multiple objectives are combined either as a weighted sum or as a Pareto front (source: buildingg_design_review.pdf). See [[multi-objective-optimization]].

## Constraints

Usually no constraints are placed on the objective function. Magnier & Haghighat are an exception: they used quadratic penalty functions to enforce comfort (source: buildingg_design_review.pdf).

## Related pages

- [[multi-objective-optimization]]
- [[design-variables]]
- [[building-design-optimization]]
- [[algorithms-for-optimization-of-building-design]]
- [[building-performance-simulation]]
- [[life-cycle-cost]]
- [[measurement-and-animism]]
- [[thermal-comfort]]
