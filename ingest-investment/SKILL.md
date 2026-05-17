---
name: ingest-investment
description: Curate copied investment articles and comment threads into a project-root markdown knowledge base. Use when Codex needs to ingest Chinese or English investment takeaways, author essays, newsletter posts, reader Q&A, or raw txt article dumps into raw/ and wiki/ while preserving the original source but filtering reader noise, personal-life updates, short-term stock-price numbers, and non-durable market commentary so the wiki reflects the author's reusable investment thinking.
---

# Ingest Investment

## Overview

Use this skill as a specialization of the generic `ingest` workflow. Preserve source files in `raw/`, but compile only durable investment knowledge into `wiki/`: the author's investment principles, frameworks, risk controls, portfolio logic, valuation methods, behavioral lessons, and reusable life advice related to wealth or decision-making.

If the generic `ingest` skill is available, follow its project structure, raw/wiki templates, index update rules, and log update rules. This skill overrides only the content-selection and synthesis rules.

## Source Reading

1. Check encoding before analysis. For Chinese text files, try UTF-8 first and then GB18030/GBK if output is mojibake. Do not summarize or extract from garbled text.
2. Treat the main article body as the primary source.
3. Treat comment sections as a mixed source:
   - Author-labeled replies, such as replies where the Chinese word for "author" appears under the author's name, are secondary source material.
   - Reader comments are evidence only when they ask a useful question that makes the author's reply understandable.
   - Reader anecdotes, praise, complaints, personal trades, jokes, and arguments are normally discarded.
4. If the file is already inside `raw/`, do not rewrite or move it. Continue directly to wiki compilation and link to that raw file.

## Comment Thread Parsing

For WeChat-style copied articles, expect this shape after the article:

- Reader display name
- Location
- Date
- Like/comment count
- Reader comment
- Author name
- Author label
- Date/count
- Author reply

Extract the author reply only when it adds reusable investing judgment. Keep just enough of the reader question to frame the reply. Ignore metadata such as location, like counts, and repeated dates unless needed to identify source chronology.

## Keep

Compile material that would still be useful after the original market moment passes:

- Definitions and mental models: what counts as an asset, investment closure, cycles, trend, moat, valuation range, support/resistance, position management.
- Process rules: how the author sizes positions, stages entries/exits, handles drawdowns, uses hedges, rotates assets, or checks assumptions.
- Risk controls: capital preservation, diversification, avoiding leverage, keeping cash, matching strategy to one's own finances.
- Valuation frameworks: PE, PEG, PS, FCF, DCF, scenario analysis, historical comparison, peer comparison, growth and margin indicators.
- Behavioral lessons: patience, avoiding FOMO, not chasing highs, adapting to cycles, learning from practice, not blindly copying others.
- Author Q&A that clarifies a principle, such as "fit the method to your own capital," "bond/stock allocation can hedge risk," or "fund allocation is small relative to high-dividend stocks and bonds."
- Life advice only when it becomes general decision-making or wealth advice. Keep the principle, not the anecdote.

## Exclude

Do not compile these into knowledge claims:

- Pure personal-life updates: travel, family logistics, daily schedule, being on a plane, going out, platform moderation chores.
- Reader-only content: praise, thanks, personal portfolio reports, copied trade plans, emotional reactions, political or social chatter.
- Short-term stock levels, exact buy/sell trigger prices, current index levels, recent daily returns, temporary earnings reactions, or dated "today/last night" tactical calls.
- Specific holdings or trades as recommendations. If a holding illustrates a durable framework, translate it into the framework and mark the ticker as a time-bound example.
- Unsupported claims from readers, even if plausible.
- Author banter or replies that only encourage a reader without adding a general rule.

## Time-Bound Market Data

Use market numbers as historical context, not as standalone knowledge:

- Do not write "NVDA should be bought at X" or "NASDAQ is down Y%" as wiki knowledge.
- Prefer "The author uses staggered entry and exit levels to manage position risk" over copying exact levels.
- When a historical example is necessary, label it explicitly as source-period context and avoid making it sound current.
- Do not update old numbers with live market data during ingest unless the user explicitly asks for research or verification.

## Wiki Synthesis

When compiling into `wiki/`:

1. Read `wiki/index.md` and search for existing articles before creating new pages.
2. Organize by durable concept, not by source filename or ticker. Good article names include `position-management.md`, `valuation-of-growth-stocks.md`, `asset-cycles.md`, or `risk-control.md`.
3. Write in the author's thinking as a distilled model, with attribution in Sources/Raw. Avoid pretending temporary examples are universal rules.
4. Separate stable principles from source-period examples when both are needed.
5. Keep article claims concise and operational. Prefer "Rule / Rationale / Application / Caveat" structures for investment methods.
6. Refresh `Updated`, `Sources`, `Raw`, `wiki/index.md`, and `wiki/log.md` using the generic `ingest` conventions.

## Quality Check

Before finishing:

- Confirm the wiki article is not polluted by reader anecdotes or praise.
- Confirm personal-life details were omitted unless converted into general life advice.
- Confirm time-bound prices and market levels are not presented as current recommendations.
- Confirm author replies from comments were used only when they add reusable investment thinking.
- Confirm raw links point back to the preserved source files.
