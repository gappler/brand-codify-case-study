---
title: Part 2, Review and serve
description: How the machine Draft was reviewed, compiled into the files the server reads, and served to AI tools over MCP, with captured answers.
version: 1.1
date: 2026-12-02
---

# Part 2: Review and serve

[Part 1](../1-codify/) ended with the machine Draft: 255 open review items. This part reviews it, compiles it and serves it.

## In order

| Step | Folder | What it is |
|---|---|---|
| 4 | [`review/`](review/) | Every Review decision, with its reason, and how the decisions were applied. |
| 5 | [`reviewed-brand/.brand/`](reviewed-brand/.brand/) | The Draft after Review, compiled into the files the server reads. |
| 6 | [`served-brand/`](served-brand/) | What the server gives an AI tool, and real answers from it. |

```mermaid
flowchart TD
    D["3. Draft .brand/<br/>255 open review items<br/>provisional_extracted"] --> H["4. Review<br/>by AI agents, delegated by<br/>the case study owner"]
    H --> C["5. Reviewed brand<br/>0 open items, compiled<br/>agent_reviewed"]
    C --> M["6. Served over MCP<br/>17 tools, 4 prompts"]
```

## Review

This is a proof of concept, so the case study owner delegated the Review to two AI agents, Claude and Codex, who agreed on every decision. The engine records that: every decision is marked as an agent decision, so the brand compiles as `agent_reviewed`, never `human_reviewed`, and any AI using it is told so.

Highlights of what the Review changed: ice figures without a temperature, a named competitor, an expired offer still on sale, an old price, a founding year the sources disagree on, a repair promise that coolers do not get, and a banned superlative in a customer quote. [`review/README.md`](review/README.md) highlights changes and explains why. Every decision lives in one file, [`review/decisions.yaml`](review/decisions.yaml). An unpublished script rebuilt the reviewed copy from the untouched Draft, so changing the brand means editing that file and rerunning it.

`reviewed-brand/` also holds `brand-source.md`, a copy of the combined input, because the brand's settings name that file.

## The served brand

[`served-brand/README.md`](served-brand/README.md) explains what the server gives an AI tool and how to connect to it at `https://yowie-brand-mcp.up.railway.app/mcp`. The pages:

- [The same request with and without the brand](served-brand/with-and-without.md)
- [A bad draft, checked, and two decisions changing the result](served-brand/check-copy.md)
- [One claim traced back to the page it came from](served-brand/traceability.md)
- [Every tool, with a real answer](served-brand/tools.md)
