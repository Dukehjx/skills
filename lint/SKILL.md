---
name: lint
description: Health-check a project-root wiki/ knowledge base backed by immutable raw/ sources. Use when Codex needs to inspect wiki/index.md consistency, article links, Raw references into raw/, See Also links, contradictions, stale claims, orphan pages, missing cross-topic references, archive freshness, and then auto-fix deterministic issues while appending wiki/log.md.
---

# Lint

## Structure Contract

Expect this project-root layout:

- `raw/` - Immutable source material, organized as `raw/<topic>/<source>.md`.
- `wiki/` - Compiled articles, one topic level only: `wiki/<topic>/<article>.md`.
- `wiki/index.md` - Global article index.
- `wiki/log.md` - Append-only operation log.

If the structure is missing, tell the user: `Run an ingest first to initialize the wiki.` Do not auto-create it.

Use standard markdown with relative links. Inside `wiki/` files, links are relative to the current file. `wiki/` supports one level of topic subdirectories only; no deeper nesting.

## Deterministic Checks

Auto-fix these when safe:

### Index Consistency

Compare `wiki/index.md` against actual `wiki/` files, excluding `wiki/index.md` and `wiki/log.md`.

- File exists but is missing from index: add an entry with `(no summary)` placeholder. For Updated, use the article metadata `Updated` date if present; otherwise use the file's last modified date.
- Index entry points to a nonexistent file: mark it as `[MISSING]` in the index. Do not delete it.

Read `references/index-template.md` when exact index formatting matters.

### Internal Links

For every markdown link in wiki article body text and `Sources` metadata, excluding `Raw` field links and excluding `index.md`/`log.md`:

- Target does not exist: search `wiki/` for a same-name file elsewhere.
- Exactly one match: fix the path.
- Zero or multiple matches: report to the user.

### Raw References

For every link in a `Raw` field:

- Target must point to an existing `raw/` file.
- If target does not exist, search `raw/` for a same-name file elsewhere.
- Exactly one match: fix the path.
- Zero or multiple matches: report to the user.

### See Also

Within each topic directory:

- Add obviously missing cross-references between closely related articles.
- Remove links to deleted files.

## Heuristic Checks

Report these without auto-fixing:

- Factual contradictions across articles.
- Outdated claims superseded by newer sources.
- Missing conflict annotations where sources disagree.
- Orphan pages with no inbound links from other wiki articles.
- Missing cross-topic references.
- Concepts frequently mentioned but lacking a dedicated page.
- Archive pages whose cited source articles have been substantially updated since archival.

## Post-Lint

Append to `wiki/log.md`:

```markdown
## [YYYY-MM-DD] lint | <N> issues found, <M> auto-fixed
```

Only update `wiki/index.md` when auto-fixing index entries or marking missing entries.

## Report Format

Use a concise markdown report:

```markdown
## Findings

- [Priority] Issue title - affected page(s). Evidence and recommended fix.

## Suggested Fix Order

1. Highest-impact maintenance action.
2. Next action.

## Follow-up Sources or Questions

- Source or question to investigate next.
```

## Completion Checklist

- Missing wiki structure was handled by instructing the user to run ingest first.
- Page inventory was compared with `wiki/index.md`.
- Internal links and `Raw` references were checked separately.
- Deterministic fixes were made when safe.
- Heuristic findings were reported without synthesis edits.
- `wiki/log.md` records the lint pass.
