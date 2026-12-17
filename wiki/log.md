# Wiki Log

**Summary**: Append-only record of all operations on this wiki.

**Sources**: N/A

**Last updated**: 2026-12-17

---

<!-- New entries go at the bottom. Example entry:

## YYYY-MM-DD: Ingest "Source title" (Author et al. YYYY)

- Source: `raw/filename.pdf` (venue; DOI ...). BibTeX fetched from doi.org.
- Created source summary: source-page-name.
- Created concept pages: concept-a, concept-b.
- Updated: concept-c (what changed).
- Flagged: claims needing verification, contradictions, errors in the source.
- Still open: questions this source raised but did not answer.
-->

## 2026-12-17: Ingest "Algorithms for optimization of building design: A review" (Machairas et al. 2014)

- Source: `raw/buildingg_design_review.pdf` (Renewable and Sustainable Energy Reviews 31, 101–112; DOI 10.1016/j.rser.2013.11.036). BibTeX fetched from doi.org.
- Created source summary: [[algorithms-for-optimization-of-building-design]].
- Created concept pages: [[building-design-optimization]], [[multi-objective-optimization]], [[genetic-algorithms]], [[particle-swarm-optimization]], [[direct-search-methods]], [[hybrid-optimization-algorithms]], [[surrogate-models]], [[building-performance-simulation]], [[building-optimization-tools]], [[objective-functions]], [[design-variables]], [[sensitivity-analysis]], [[optimization-in-the-design-process]].
- Updated: [[index]] (replaced the topic placeholder with "building design" and added all pages in themed sections).
- Flagged: the raw file name has a typo ("buildingg"); it was left unchanged because `raw/` is immutable. The reported savings (23–94%) come from different studies and baselines and should not be compared directly. The source is from 2014, so its tool and literature counts may be out of date.
- Still open: no comparative algorithm study with IDA-ICE was found; the review gives no rules for choosing design variables and objectives; it is unclear whether later work (e.g. after 2014) changed the GA-vs-PSO-vs-hybrid picture.

## 2026-12-17: Ingest "Designing the Immeasurable: Inside AD—WO's Work on Land, Race, and Memory" (Gamal 2026, ArchDaily)

- Source: `raw/Designing the Immeasurable_ Inside AD—WO's Work on Land, Race, and Memory.md` (web clipping; https://www.archdaily.com/1190143/). Not a paper: no DOI, so no BibTeX fetched.
- Created source summary: [[designing-the-immeasurable]].
- Created concept pages: [[ad-wo]], [[measurement-and-animism]], [[public-land-survey-system]], [[ghebbi]], [[alternative-representation]], [[adaptive-reuse]].
- Updated: [[building-design-optimization]] (new "Limits of measurement" section linking to [[measurement-and-animism]]); [[index]] (new section "Architecture, land and memory").
- Flagged: the article is sponsored content (Buildner, the awards sponsor), so it is promotional, not critical. Project impacts are stated intentions, not outcomes. The links between the optimization review and AD—WO are wiki synthesis, labelled as such. The general definition on [[adaptive-reuse]] and the extra facts on [[public-land-survey-system]] need verification.
- Still open: the article gives few design details for Bole Rwanda, the Heinz Architectural Center or Albina Riverside (status, dates, built vs. proposed for the latter two).

## 2026-12-17: Lint and fixes

- Fixed: [[multi-objective-optimization]] overstated NSGA-II as "the most widely used" and had no citation; now "one of the most popular", with a citation, matching the source and [[genetic-algorithms]].
- Flagged as possibly outdated (2014 state of the field): [[algorithms-for-optimization-of-building-design]], [[building-optimization-tools]], [[surrogate-models]], [[genopt]].
- Made every "Related pages" link two-way, and linked concept pages to their source summaries.
- Created stub pages: [[thermal-comfort]], [[life-cycle-cost]], [[genopt]]; linked them from [[objective-functions]], [[building-optimization-tools]], [[particle-swarm-optimization]] and [[hybrid-optimization-algorithms]].
- Removed link brackets from the example placeholders at the top of this log, so they no longer appear as dangling nodes.
- Still open: no page yet for energyplus, pareto-front, bim, gunters-chain or emanuel-admassu; "needs verification" claims on [[adaptive-reuse]] and [[public-land-survey-system]] still lack a source; index and log are treated as exempt from the "Related pages" rule.
