# Knowledge Wiki Skills

This repository packages four Codex skills for maintaining a markdown knowledge base backed by immutable raw sources.

## Skills

- `ingest/` - Fetch source material into `raw/` and compile durable knowledge into `wiki/`.
- `ingest-investment/` - Specialize ingestion for investment articles, author replies, and reusable investment thinking.
- `lint/` - Check and repair deterministic wiki issues such as index drift, broken links, and raw references.
- `query/` - Answer questions from compiled wiki articles and optionally archive answers back into `wiki/`.

## Layout

Each skill follows the standard Codex skill structure:

```text
skill-name/
  SKILL.md
  agents/openai.yaml
  references/
```

`SKILL.md` contains the trigger metadata and workflow. `agents/openai.yaml` provides UI metadata. `references/` contains templates or detailed rules that Codex loads only when needed.

## Install

Copy any skill directory into:

```text
$CODEX_HOME/skills/
```

For this bundle, copy all four directories if you want the full raw/wiki workflow.
