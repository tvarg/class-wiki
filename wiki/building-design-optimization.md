# Building Design Optimization

**Summary**: Using mathematical optimization, usually coupled to building performance simulation, to search for building designs that best meet goals such as low energy use, low cost and good comfort.

**Sources**: raw/buildingg_design_review.pdf; raw/Designing the Immeasurable_ Inside AD—WO's Work on Land, Race, and Memory.md

**Last updated**: 2026-12-17

---

## Definition

Optimization is the process of finding the minimum or maximum of a function (the *cost*, *fitness* or *objective function*) by choosing a set of variables, subject to constraints (source: buildingg_design_review.pdf). Formally:

min f(x) over x ∈ X, where x is the vector of design variables, f is the objective function, and X ⊂ ℝⁿ is the constraint set (source: buildingg_design_review.pdf).

In building design, f is usually calculated with a [[building-performance-simulation]] program (source: buildingg_design_review.pdf).

## Why it is used

- Building design must balance conflicting parameters under many constraints (source: buildingg_design_review.pdf).
- Parametric studies with detailed simulation are expensive, and brute-force evaluation of every option is not practical. Optimization was adopted to explore the solution space more efficiently (source: buildingg_design_review.pdf).
- Building energy codes in Europe were revised to use more advanced computational approaches. However, compliance with codes does not guarantee an optimal design (source: buildingg_design_review.pdf).
- Application areas include massing, orientation, façade design, thermal comfort, daylighting, life-cycle analysis, structural design, energy and cost (source: buildingg_design_review.pdf).

## Barriers to adoption

Optimization only entered the architectural design process in the decade before 2014 (source: buildingg_design_review.pdf). Reasons given:

- the tools are hard to use
- users need new skills
- the tools are costly
- the results are uncertain
- designers feel limited by what the tools can do

## Limitations

- Turning a real design problem into a mathematical one has limits. Common algorithms cannot guarantee that the true optimum is found, but they usually still beat no optimization at all (source: buildingg_design_review.pdf).
- Simulation code can produce non-linear, discontinuous outputs, which is why derivative-free methods are needed (source: buildingg_design_review.pdf). See [[direct-search-methods]] and [[genetic-algorithms]].
- When the problem is small and evaluation is fast, the whole space can be searched, or an analytical solution can be found (source: buildingg_design_review.pdf).

## Limits of measurement

Optimization only captures what can be quantified. The review itself quotes Peippo et al.: optimization reflects "the state-of-the-art of readily quantifiable design options" and does not remove the subjective, creative side of design (source: buildingg_design_review.pdf).

A stronger critique comes from [[ad-wo]], who argue that architecture's drive to make things measurable and legible is extractive and hides memory, history and lived experience (source: Designing the Immeasurable_ Inside AD—WO's Work on Land, Race, and Memory.md). The link between these two views is the wiki's own synthesis; see [[measurement-and-animism]].

## Typical workflow

A building design optimization has at least four steps (source: buildingg_design_review.pdf):

1. Identify the [[design-variables]] and their constraints.
2. Choose a simulation tool and build a building model ([[building-performance-simulation]]).
3. Choose an objective function ([[objective-functions]]).
4. Choose an optimization algorithm (see [[genetic-algorithms]], [[particle-swarm-optimization]], [[direct-search-methods]] and [[hybrid-optimization-algorithms]]).

## Related pages

- [[algorithms-for-optimization-of-building-design]]
- [[multi-objective-optimization]]
- [[building-optimization-tools]]
- [[surrogate-models]]
- [[sensitivity-analysis]]
- [[optimization-in-the-design-process]]
- [[measurement-and-animism]]
- [[building-performance-simulation]]
- [[design-variables]]
- [[designing-the-immeasurable]]
- [[genetic-algorithms]]
- [[objective-functions]]
