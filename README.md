# LLM Wiki Template

A ready-to-use starting point for a personal knowledge base that an LLM agent writes and maintains for you. You collect the sources and ask the questions. The agent reads the sources, writes linked markdown pages, keeps an index and a log, and checks the wiki for contradictions and gaps.

> **Inspired by Andrej Karpathy's [LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f).**
> His idea: instead of having an LLM rediscover knowledge from raw documents on every question (as with RAG), let it build and maintain a persistent, interlinked wiki that grows richer with every source you add. This repository turns that idea into a folder structure and agent instructions you can download and use straight away.

It works well with [Obsidian](https://obsidian.md) for reading and browsing (graph view, backlinks), and with [Claude Code](https://claude.com/claude-code) or any other coding agent that reads `AGENTS.md` (for example Codex) for maintenance.

## How it works

There are three layers:

| Layer | Folder / file | Who owns it |
|---|---|---|
| **Raw sources** | `raw/` | You. Papers, articles, web clippings, notes. The agent never changes them. |
| **Wiki** | `wiki/` | The agent. Summary pages for each source, concept pages, `index.md` and `log.md`. |
| **Schema** | `AGENTS.md` (and `CLAUDE.md`) | You and the agent together. The rules: page format, citation style, workflows. |

And three main operations:

- **Ingest**: drop a source into `raw/` and ask the agent to ingest it. It discusses the key points with you first, then writes a summary page, creates or updates concept pages, adds links, and updates the index and log.
- **Query**: ask a question. The agent reads the index, then the relevant pages, and answers with citations. Good answers can be saved back as new pages, so your questions add to the wiki too.
- **Lint**: ask the agent to audit the wiki for contradictions, orphan pages, missing concepts, outdated claims and format problems.

A bonus skill, **`/whats-new`**, scans the web for new papers, code, data and articles on your topic, and suggests what to ingest next.

## Folder structure

```
.
├── LICENSE                    # MIT
├── AGENTS.md                  # the schema: rules and workflows for the agent
├── CLAUDE.md                  # points Claude Code to AGENTS.md
├── raw/                       # your sources (immutable)
│   └── assets/                # images and attachments
├── wiki/                      # pages written by the agent
│   ├── index.md               # table of contents
│   └── log.md                 # append-only history of every change
├── templates/
│   └── wiki-page.md           # the standard page format
├── .claude/skills/whats-new/  # weekly "what's new" scan skill
└── .obsidian/                 # minimal Obsidian settings (attachments go to raw/assets)
```

## Getting started

1. **Get a copy.** Click **Use this template** on GitHub, or clone or download this repository and rename the folder to your topic.
2. **Set your topic.** Open `AGENTS.md`, fill in the **Purpose** section with your topic, and optionally the **Watch list** (journals, organisations, repos, keywords) used by `/whats-new`. Replace `<YOUR TOPIC>` in `wiki/index.md` too.
3. **Open it in Obsidian** (optional). Choose *Open folder as vault* and select this folder.
4. **Start your agent** in this folder, for example `claude` in a terminal.
5. **Add your first source** to `raw/` (a PDF, or a web page saved as markdown, for example with the Obsidian Web Clipper) and say:
   > Ingest `raw/<file name>`
6. **Keep going.** Ask questions, add more sources, and every so often ask:
   > Lint the wiki

## Tips

- **Discuss before writing.** The ingest workflow has the agent share its key takeaways before it writes anything. This is where you steer what matters.
- **Let the schema evolve.** When you find yourself repeating an instruction, add it to `AGENTS.md`. The schema is meant to grow with your wiki.
- **Use the log.** `wiki/log.md` records what changed, what was flagged and which questions are still open. The `/whats-new` scan uses those open questions to decide what to look for.
- **Copyright.** If your sources are copyrighted (most papers are), keep `raw/` out of a public repository. There are commented lines in `.gitignore` for that.
- **Other agents.** `CLAUDE.md` only imports `AGENTS.md`, so you maintain one file. Agents that read `AGENTS.md` directly will follow the same rules. The `whats-new` skill lives in `.claude/skills/`; other agents can be pointed to its `SKILL.md` by hand.

## Credits

- Concept: Andrej Karpathy, [LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) (2026).
- License: [MIT](LICENSE).
