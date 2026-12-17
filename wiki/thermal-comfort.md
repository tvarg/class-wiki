# Thermal Comfort

**Summary**: How comfortable occupants are with the indoor thermal environment. In building design optimization it is usually measured with Fanger's predicted mean vote (PMV).

**Sources**: raw/buildingg_design_review.pdf

**Last updated**: 2026-12-17

---

*Stub page: currently based only on the optimization review. A dedicated source on thermal comfort would let this page explain the PMV model itself.*

## As an optimization objective

- An objective function often includes a part based on comfort criteria (source: buildingg_design_review.pdf). See [[objective-functions]].
- Fanger's predicted mean vote (PMV) is the most common comfort metric in the literature (source: buildingg_design_review.pdf).

## How studies have measured it

- **Magnier & Haghighat:** the mean absolute PMV over the year, with a penalty on the number of hours where |PMV| > 0.5 (source: buildingg_design_review.pdf).
- **Asadi et al.:** cumulative discomfort hours where |PMV| > 0.7 (source: buildingg_design_review.pdf).
- **Griego et al.:** also used PMV to evaluate discomfort (source: buildingg_design_review.pdf).
- **Bouchlaghem:** tested six custom comfort-based objective functions (source: buildingg_design_review.pdf).
- **Stavrakakis et al.:** evaluated four comfort measures to optimize window openings in naturally ventilated buildings (source: buildingg_design_review.pdf).
- **Eisenhower et al.:** reported 45% less annual energy use while doubling thermal comfort (source: buildingg_design_review.pdf).

## Trade-offs

Comfort often conflicts with energy use or cost, so it is commonly optimized as one objective in a Pareto front (source: buildingg_design_review.pdf). See [[multi-objective-optimization]].

## Related pages

- [[objective-functions]]
- [[multi-objective-optimization]]
- [[building-performance-simulation]]
- [[algorithms-for-optimization-of-building-design]]
