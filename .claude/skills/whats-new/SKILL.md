---
name: whats-new
description: Weekly scan for new material related to this LLM wiki. Searches online for new papers, preprints, GitHub repos, datasets, articles and reports on the wiki's topic, and returns a 5–15 item digest with a top 3, then papers, code and data, and articles, each with one line on why it is relevant. Use when the user says "what's new", "weekly scan", "Monday morning", "what's new for the wiki", or types /whats-new.
---

# What's new scan

Find what is new online that matters to this wiki, and present it as a short digest the user can act on.

## 1. Build the context (you, not a helper)

1. Read the **Purpose** and **Watch list** sections of `AGENTS.md` to learn the topic and the venues, organisations, repos and keywords worth watching.
2. Read `wiki/index.md` to get the current topic list (page names and one-line descriptions).
3. Read the latest entries in `wiki/log.md` and collect:
   - sources already ingested (titles, authors, DOIs), so helpers can exclude them;
   - "Still open", "Open questions" and "Flagged" items, so helpers can prioritise material that answers them.
4. Note today's date. The search window is the last 7 days; helpers may widen to ~4 weeks, then ~3 months, only if they find too few items.

If the wiki is still empty, rely on the Purpose and Watch list alone.

## 2. Run one helper per task, in parallel

Launch three `general-purpose` subagents in a single message, with `run_in_background: true`. Give each one the topic, the watch list, the page list, the open questions, the exclusion list and the date from step 1, plus its own brief:

| Helper | Looks for |
|---|---|
| **Papers** | Peer-reviewed papers and preprints in the journals and preprint servers that matter for the topic (start from the watch list). Must confirm DOI or arXiv ID. |
| **Code and data** | GitHub repos, packages, datasets, model or tool releases relevant to the topic. Must confirm last release or commit date. |
| **Articles** | News and features, government and organisation reports, policy changes, practitioner posts. Must confirm publication date. |

Every helper must:
- use several web searches in parallel and fetch each page to confirm it exists;
- never invent a title, link, DOI or date, and drop anything it cannot confirm;
- return 3–6 items, best first, each with title, source, date, URL (and DOI for papers), and one line on why it is relevant, naming the wiki page or open question it touches (e.g. `[[some-concept]]`), using only exact page names from the index (pass the list of names to each helper);
- end with one line naming its strongest item.

Wait for all three notifications. Do not predict or report results before they arrive.

## 3. Merge and present

1. Drop duplicates (the same study as a paper and a news story: keep the paper, mention the story only if it adds something) and anything already in the wiki.
2. Keep 5–15 items in total.
3. Pick the **Top 3 to look at first**: favour items that answer an open question, could become a new raw source, or contradict a claim in the wiki.
4. Output in chat, in this format:

```markdown
# What's new — <date>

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

The Top 3 items also stay listed in their own section. Keep every "why" to one line and tie it to a wiki page where possible.

## 4. Close

- Do not write to `wiki/` or `raw/`. The scan only suggests.
- End by asking which items the user wants to ingest. Ingesting follows the ingest workflow in `AGENTS.md` (the user adds the file to `raw/` first).
