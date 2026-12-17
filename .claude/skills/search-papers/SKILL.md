---
name: search-papers
description: Monday morning scan for new material related to this LLM wiki. Searches online for new papers, preprints, articles, webpages, GitHub repos and datasets on the wiki's topic, using one helper per category, and returns a 5–15 item digest — top 3 to look at first, then papers, code and data, and articles — with one line each on why it is relevant. Use when the user says "search-papers", "search papers", "Monday morning scan", or types /search-papers.
---

# search-papers

Find what is new online that matters to this wiki, and present it as a short digest the user can act on. The scan only suggests: it never writes to `wiki/` or `raw/`.

## 1. Build the context (you, not a helper)

1. Read the **Purpose** section of `AGENTS.md` for the topic. If it has a **Watch list** section, use it too.
2. Read `wiki/index.md`: collect every page name (the exact `[[...]]` names) and its one-line description.
3. Read `wiki/log.md` and collect:
   - **exclusions**: sources already ingested (titles, authors, DOIs, URLs);
   - **open threads**: every "Still open", "Flagged" and "possibly outdated" item.
4. Derive 6–10 search themes from the index sections and open threads (e.g. for a building-design wiki: surrogate models for building energy, NSGA-II/PSO comparisons, EnergyPlus optimization tools, AD—WO projects).
5. Note today's date. Search window: last 7 days. A helper may widen to ~4 weeks, then ~3 months, only if it finds fewer than 3 items, and must say so.

## 2. Run one helper per task, in parallel

Launch three `general-purpose` subagents **in one message**, each with `run_in_background: true`. Paste the full context from step 1 into every prompt (helpers start cold): topic, themes, page names, open threads, exclusions, date, window. Then add its own brief:

| Helper | Looks for | Must confirm |
|---|---|---|
| **Papers** | Peer-reviewed papers and preprints (journals such as Energy and Buildings, Building and Environment, Applied Energy, Automation in Construction, Journal of Building Performance Simulation; arXiv, SSRN, conference proceedings) | DOI or arXiv ID, and publication date |
| **Code and data** | GitHub repos, packages, tool releases, datasets, benchmarks | last release or commit date (check the repo page) |
| **Articles** | News, features, webpages, practitioner blogs, reports by agencies or organisations, architecture press | publication date |

Every helper must:
- run several web searches in parallel, then fetch each candidate page to confirm it exists and is in the window;
- never invent a title, link, DOI or date; drop anything it cannot confirm;
- skip anything on the exclusion list;
- return 3–6 items, best first, each with title, source, date, URL (plus DOI for papers), and **one line** on why it is relevant that names a wiki page from the list (exact name, as `[[page-name]]`) or an open thread;
- end with one line naming its strongest item and why.

Wait for all three notifications. Do not predict or report results before they arrive. If a helper fails, say so in the digest rather than filling its section yourself from memory.

## 3. Merge and present

1. Drop duplicates (a paper and a news story about it: keep the paper) and anything already in the wiki.
2. Keep **5–15 items** in total.
3. Pick the **Top 3 to look at first**: favour items that answer an open thread, update a page flagged as outdated, contradict a wiki claim, or would make a good new raw source.
4. Output in chat in this format:

```markdown
# search-papers — <date> (window: <window>)

## Top 3 to look at first
1. **[Title](url)** — source, date. Why: one line.
2. ...
3. ...

## Papers
- **[Title](url)** — first author et al., venue, date, DOI. Why: one line.

## Code and data
- **[Name](url)** — type, last update. Why: one line.

## Articles
- **[Title](url)** — outlet, date. Why: one line.
```

The top 3 also stay listed in their own sections. Every "why" is one line, tied to a wiki page or open thread.

## 4. Close

- Do not write to `wiki/`, `raw/`, `index.md` or `log.md`.
- End by asking which items the user wants to ingest. Ingesting follows the ingest workflow in `AGENTS.md` (the user adds the file to `raw/` first).
