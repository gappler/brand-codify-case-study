---
title: Methods, how the Draft was produced
description: The steps of the codify run that turned the combined input into the Draft, what each step checked, and how the engine fits around it.
version: 1.0
date: 2026-11-30
---

# Methods

The run took one document in and produced one Draft. It made 11 model calls (Claude Opus 5.5, high effort) and cost $11.39 in total, with no API errors. The prompt library and pipeline code are not published. This note describes what each step did.

## The run, step by step

1. **Combined input.** A script extracted the text of the ten text sources (two PDFs, the Word brief, the email and six web pages) into [`2-combined-input/combined-input.md`](2-combined-input/combined-input.md). Each file starts with a `## Source file:` heading. Two things did not make it into the text. Styling was dropped, which is why one evaluation case could never be detected (X2: in the web pages' CSS, a full-width banner in an accent color the brand book limits to small areas, and table borders in an off-palette color). The three logo files were not included either, so the review list asks which logo file is which (case X7).
2. **Cache warm-up (1 call).** The shared instructions and the combined input were sent once and cached, so every later call could read them at a lower price. This call produces no output by design.
3. **Seven lens calls (7 calls, run in parallel).** Each call read the whole combined input but wrote only its own part of the brand: voice, visual, positioning, architecture, rules, products, library (approved language, stories, decision rights). Each returned its files plus a report of what it inferred, what conflicted and what was missing.
4. **Synthesis (1 call).** One call read the seven drafts and their reports, settled overlaps between them, and wrote the first review list from the inferences, conflicts and gaps the lenses reported. Steps 5 and 6 added to it.
5. **Gate, with up to two repair rounds (2 calls).** Three deterministic checks ran on the files, with no model involved:
   - a structure check against the schema (passed);
   - `brandos verify`, which checks that cited text and values labelled verbatim appear in the combined input (0 findings);
   - `brandos check --strict`, which checks completeness and the review list.

   After each failing round, a repair call received the exact findings and returned only the files it changed. Both repairs changed how things were labelled, and that is how verify reached 0 findings:
   - Repair 1 rewrote brand book citations in a form that verify cannot match to a heading, because the PDF text extraction did not keep the headings. It logged this as review item `brand-book-citation-convention`. Verbatim text was still checked against the combined input.
   - Repair 2 cleared the last verify warning. The conditions on the Slab 35QT bear-resistance claim joined four statements from four sources and were labelled verbatim, though the joined text appears nowhere word for word. The repair relabelled them inferred and added review item `slab-bear-resistant-conditions-joined`.

   After two repairs, the limit, the strict check still failed on that one item, which needs a person to confirm or rewrite it. That is a Review decision, not a pipeline fault.
6. **Review sweep and gap list (no model).** The engine added a review item for every value labelled inferred, low-confidence or unsourced (105 items), and one for every required or recommended slot that is empty (9) or only partly filled (4), 13 items in all. The review list went from 137 items to 255.

## Completeness of the Draft

| Slot tier | Filled | Partial | Empty |
|---|---|---|---|
| Required | 23 | 4 | 7 |
| Recommended | 7 | 1 | 3 |
| Optional | 1 | 0 | 0 |

Empty slots are not errors. Some things the source material never states, such as a reading level, are left empty instead of invented. See [`3-codified-brand/.brand/completeness.json`](3-codified-brand/.brand/completeness.json).

## The engine around the run

The codify step is the only part that uses a model. Everything after it is deterministic: the same input always gives the same output. The engine code is not published.

```mermaid
flowchart LR
    subgraph prep["Before codifying"]
        I["intake<br/>extract and gate the<br/>combined input"]
    end
    subgraph llm["Codify (model calls)"]
        C["lenses, synthesis,<br/>repairs"]
    end
    subgraph det["Deterministic engine (no model)"]
        V["verify<br/>citations trace<br/>to the input"]
        K["check<br/>completeness and<br/>review list"]
        R["review<br/>people confirm, revise,<br/>remove, fill gaps"]
        P["compile<br/>runtime files stamped<br/>with the revision"]
        S["serve<br/>local MCP server<br/>for AI tools"]
        L["lint<br/>check a draft<br/>against the rules"]
    end
    SC[("schema<br/>slots and tiers")]
    I --> C --> V --> K --> R --> P
    P --> S
    P --> L
    SC -.-> C
    SC -.-> K
```

The engine gives a brand the status `human_reviewed` only when the review list is valid, nothing is open, every value has a source label, and every value has a recorded human decision or a bulk review of its file. Until then every output is marked `provisional_extracted`. [`evaluation/review-checks.md`](evaluation/review-checks.md) tests that rule on a scratch copy of this Draft.
