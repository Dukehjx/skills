---
name: ingest
description: Maintain a project-root markdown knowledge base by fetching source material into immutable raw/ topic folders and compiling it into wiki/ topic articles. Use when Codex needs to ingest articles, papers, notes, transcripts, images, datasets, URLs, PDFs, or other sources; initialize the raw/ and wiki/ structure on the first ingest; merge or create wiki articles; update wiki/index.md; and append wiki/log.md.
---

# Ingest

## Project Structure

Use three layers under the user's project root:

- `raw/` - Immutable source material. Read after creation, never modify. Organize by topic subdirectories such as `raw/machine-learning/`.
- `wiki/` - Compiled knowledge articles owned by Codex. Organize one level deep only: `wiki/<topic>/<article>.md`.
- Skill instructions and templates - This skill defines workflow rules. Templates live in `references/` relative to this file; read them when exact formatting matters.

Special wiki files:

- `wiki/index.md` - Global index. One row per article, grouped by topic, with link, summary, and Updated date.
- `wiki/log.md` - Append-only operation log.

Use standard markdown and relative links. Inside `wiki/` files, links are relative to the current file. In conversation output, use project-root-relative paths such as `wiki/topic/article.md`.

## Initialization

On the first ingest only, check whether `raw/` and `wiki/` exist. Create only missing items; never overwrite existing files:

- `raw/` with `.gitkeep`
- `wiki/` with `.gitkeep`
- `wiki/index.md` with heading `# Knowledge Base Index` and an empty body
- `wiki/log.md` with heading `# Wiki Log` and an empty body

## Fetch Into raw/

Always fetch the source into `raw/` before compiling it into `wiki/`.

1. Get source content using available web, filesystem, OCR, PDF, transcript, or document tools. If nothing can reach the source, ask the user to paste it directly.
2. Pick a topic directory. Check existing `raw/` subdirectories first; reuse one if the topic is close enough. Create a new topic only for genuinely distinct topics.
3. Save as `raw/<topic>/YYYY-MM-DD-descriptive-slug.md`.
   - Slug from source title, kebab-case, max 60 characters.
   - If published date is unknown, omit the date prefix and set metadata `Published: Unknown`.
   - If a same-name file exists, append a numeric suffix such as `descriptive-slug-2.md`.
4. Include metadata header: source URL, collected date, and published date.
5. Preserve original text. Clean formatting noise, but do not rewrite opinions or alter the source's claims.

Read `references/raw-template.md` for the exact raw file format.

## Compile Into wiki/

After raw capture, compile the source into one or more wiki articles.

1. Read `wiki/index.md` first, then likely affected articles. Use targeted search before creating new articles.
2. Decide placement:
   - Same core thesis as an existing article: merge into that article, add the new source to `Sources` and `Raw`, and update affected sections.
   - New concept: create a new article in the most relevant `wiki/<topic>/` directory. Name the file after the concept, not the raw file.
   - Spans multiple topics: place the primary article in the most relevant topic directory and add See Also links to related articles elsewhere.
3. A single source may both update an existing article and create another article for a distinct concept.
4. Check factual conflicts. If the new source contradicts existing content, annotate the disagreement with source attribution. If conflicting content lives in separate articles, note it in both and cross-link them.
5. Refresh the `Updated` date on every article whose knowledge content changes.

Read `references/article-template.md` for the exact article format.

Key article metadata:

- `Sources`: author, organization, or publication name plus date; semicolon-separated.
- `Raw`: markdown links to raw files; semicolon-separated.
- From `wiki/<topic>/`, raw links use paths like `../../raw/<topic>/<file>.md`.

## Cascade Updates

After the primary article:

- Scan articles in the same topic directory for content affected by the new source.
- Scan `wiki/index.md` entries in other topics for related concepts.
- Update every materially affected article and refresh its `Updated` date.
- Never cascade-update archive pages; they are point-in-time snapshots.

## Post-Ingest

Update `wiki/index.md` for every touched article. When adding a topic section, include a one-line topic description. The Updated date reflects when the article's knowledge content changed, not the filesystem timestamp. Read `references/index-template.md` for exact format.

Append to `wiki/log.md`:

```markdown
## [YYYY-MM-DD] ingest | <primary article title>
- Updated: <cascade-updated article title>
- Updated: <another cascade-updated article title>
```

Omit `- Updated:` lines when no cascade updates occur.

## Completion Checklist

- Source was saved in `raw/` before wiki compilation.
- Raw source content was preserved and not rewritten.
- Relevant existing wiki articles were checked before creating new articles.
- Conflicts were annotated with source attribution.
- Touched articles link to raw source files with correct relative paths.
- `wiki/index.md` reflects every touched article.
- `wiki/log.md` records the ingest.
