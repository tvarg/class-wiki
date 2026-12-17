# Wiki Log

**Summary**: Append-only record of all operations on this wiki.

**Sources**: N/A

**Last updated**: 2026-12-17

---

<!-- New entries go at the bottom. Example entry:

## YYYY-MM-DD: Ingest "Source title" (Author et al. YYYY)

- Source: `raw/filename.pdf` (venue; DOI ...). BibTeX fetched from doi.org.
- Created source summary: [[source-page-name]].
- Created concept pages: [[concept-a]], [[concept-b]].
- Updated: [[concept-c]] (what changed).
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
