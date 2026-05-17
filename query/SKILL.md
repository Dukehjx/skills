---
name: query
description: Answer questions from a project-root wiki/ knowledge base backed by immutable raw/ sources. Use when Codex needs to search wiki/index.md, read compiled wiki articles, synthesize answers with markdown citations, compare concepts from the wiki, summarize what the user knows, or explicitly archive a query answer back into wiki/ while updating wiki/index.md and wiki/log.md.
---

# Query

## Structure Contract

Expect this project-root layout:

- `raw/` - Immutable source material, organized as `raw/<topic>/<source>.md`.
- `wiki/` - Compiled articles, one topic level only: `wiki/<topic>/<article>.md`.
- `wiki/index.md` - Global article index.
- `wiki/log.md` - Append-only operation log.

If the structure is missing, tell the user: `Run an ingest first to initialize the wiki.` Do not auto-create it.

Templates live in `references/` relative to this file. Read them when exact archive or index formatting matters.

## Query Workflow

1. Read `wiki/index.md` to locate relevant articles.
2. Use targeted search across `wiki/` for names, aliases, dates, and phrases from the question.
3. Read the strongest candidate articles. Prefer compiled wiki content over raw sources and over model training knowledge.
4. Synthesize an answer in the conversation. Do not write files unless the user asks to archive, save, or file the answer.
5. Cite sources with markdown links to wiki articles using project-root-relative paths, such as `[Article Title](wiki/topic/article.md)`.
6. State gaps and contradictions when the wiki does not contain enough evidence or when articles disagree.

Plain queries do not modify files.

## Archiving

Archive only when the user explicitly asks to archive, save, or file the answer to the wiki.

When archiving:

1. Write the answer as a new wiki page using `references/archive-template.md`.
2. Always create a new page. Never merge an archive into an existing article because archive content is a point-in-time synthesized answer.
3. Place it in the most relevant topic directory.
4. Name the file after the query topic, for example `transformer-architectures-overview.md`.
5. Use `Sources` links to the wiki articles cited in the answer. Do not include a `Raw` field.
6. Rewrite conversation citations from project-root-relative paths to paths relative to the archive page, such as `../topic/article.md` or `article.md` for same-directory links.
7. Update `wiki/index.md`. Prefix the Summary with `[Archived]`.
8. Append to `wiki/log.md`:

```markdown
## [YYYY-MM-DD] query | Archived: <page title>
```

Read `references/index-template.md` for exact index format.

## Citation Rules

- In conversation output, cite with project-root-relative paths: `[Article Title](wiki/topic/article.md)`.
- Inside wiki files, cite with paths relative to the current file.
- Prefer article citations over raw citations unless the user asks to inspect raw source text.
- Preserve uncertainty and disagreements instead of smoothing them over.

## Completion Checklist

- `wiki/index.md` was used to find relevant pages.
- Important relevant articles were read before synthesis.
- The answer cites wiki articles with project-root-relative links.
- The answer identifies gaps, contradictions, or confidence limits where relevant.
- If archived, a new archive page was created, indexed, and logged.
