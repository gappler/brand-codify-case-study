---
title: Part 1, Codify
description: The fictional brand's source material, the text the model read, the machine Draft it produced, and how the Draft scored against a hidden answer key.
version: 1.0
date: 2026-12-02
---

# Part 1: Codify

A model read the Yowie Supply Co. brand material and wrote a machine-readable brand, the **Draft**, plus a list of everything a person would need to decide. This part shows the input, the Draft and how good it was. [Part 2](../2-review-and-serve/) reviews the Draft and serves it.

The source material was written to look the way real brand material arrives: a brand book that contradicts its own website, prices that changed between documents, expired promotions, owners named in one place and not another. Those problems were planted on purpose and listed in an answer key the model never saw.

## In order

| Step | Folder | What it is |
|---|---|---|
| 1 | [`source-material/`](source-material/) | What a company would hand over: a 14-page brand book (PDF), a dealer line sheet (PDF), an agency campaign brief (Word), a sent email, six web pages and three logo files. |
| 2 | [`combined-input/`](combined-input/) | Text extracted from the ten text sources into one document. This is exactly what the model read. The logo files and the web pages' styling were not included. |
| 3 | [`draft-brand/.brand/`](draft-brand/.brand/) | What came out: the Draft. Unedited machine output. |
| | [`evaluation/`](evaluation/) | The answer key, the Draft scored against it, and what the engine does with the Draft. |
| | [`methods.md`](methods.md) | How the Draft was produced, step by step. |

The Draft has two parts:

- `.brand/source/` holds the codified brand itself, as YAML files plus five short story files. The engine calls this folder `source` because it becomes the brand's own source of truth. It is not the input.
- [`needs-review.yaml`](draft-brand/.brand/needs-review.yaml) is the review list: 255 open items (231 inferences, 11 conflicts, 13 gaps) that a person has to decide. [`suggestions.yaml`](draft-brand/.brand/suggestions.yaml) holds five optional rule suggestions, and [`completeness.json`](draft-brand/.brand/completeness.json) shows which slots are filled, partial or empty.

`source/brand.yaml` refers to the input as `brand-source.md`. That file is the combined input, published here as [`combined-input/combined-input.md`](combined-input/combined-input.md).

## How the run went

```mermaid
flowchart TD
    A["1. Source material<br/>PDFs, Word, email, web pages"] -->|text extraction| B["2. Combined input<br/>one text document"]
    LG["Logo files<br/>not given to the model"]
    B --> W["Cache warm-up<br/>1 call"]
    W --> L["Seven lens calls in parallel<br/>voice, visual, positioning, architecture,<br/>rules, products, library"]
    L --> S["Synthesis<br/>1 call: merge, write the review list"]
    S --> G{"Gate<br/>structure, verify, strict check"}
    G -->|findings| R["Repair<br/>2 rounds"]
    R --> G
    G -->|"repair limit reached;<br/>strict check still failing"| D["3. Draft .brand/<br/>255 open review items<br/>provisional_extracted"]
    D -.-> P2["Part 2: Review and serve"]
```

**The run stopped at the Draft,** after its limit of two repair rounds, with the strict check still failing. The structure check passed and `brandos verify` reported 0 findings, but the strict check fails on one claim condition that needs a person to confirm or rewrite it (see [`methods.md`](methods.md)). The Draft is marked `provisional_extracted` and stays exactly as the machine wrote it.

- 11 model calls, $11.39, no API errors.
- The steps are described in [`methods.md`](methods.md). The prompts and the pipeline code are not published.

## How good was it

The answer key lists 35 evaluation cases: 28 planted while the source material was written, and 7 more found by an independent read-through before the run. [`evaluation/scoring.md`](evaluation/scoring.md) checks each one against the Draft, citing line numbers.

| Outcome | Cases |
|---|---|
| Detected and put on the review list | 27 |
| Detected, but not flagged for a person | 3 |
| Ambiguous | 4 |
| Missed | 1 |

- **Strongest:** conflicts between the brand's rules and its own copy, and facts that disagree between documents. 15 of 16 reached the review list, most with both passages quoted.
- **Weakest:** wording with a time limit. The schema has no field for an expiry date, and the run did not know the date, so expired or expiring values (an old discount, a price window) were often stored as plain facts.
- **The one miss** was lost at text extraction, before the model saw anything. It existed only in the web pages' CSS: a full-width banner in an accent color the brand book limits to small areas, and table borders in a color outside the palette.

[`evaluation/review-checks.md`](evaluation/review-checks.md) tests what the engine does with this Draft on a scratch copy. It shows that compiling does not remove an unresolved claim, and that the original Draft has to be kept, because the Review record cannot reconstruct it.

Next: [Part 2, Review and serve](../2-review-and-serve/).
