---
title: Brand codify case study
description: One fictional brand's source material, the text a model read, and the machine-readable brand it produced, scored against a hidden answer key.
version: 1.0
date: 2026-12-01
status: part 1 of 2 (source material to machine Draft); human Review, compile and serving to follow
---

# Brand codify case study

This repo shows one run of a brand codification pipeline from start to finish. The pipeline takes a company's brand material and turns it into a machine-readable brand that AI tools can follow. AI tools would read it through MCP (Model Context Protocol), a standard way for tools such as Claude or Cursor to ask a server for context. It is published to be read, not run.

The brand is **Yowie Supply Co.**, a fictional outdoor gear company (packs, tents, coolers) written for this test. It has no connection to any real company or product that uses the name Yowie. Every person, company, product, price and promotion in it is invented, and its web address `yowie.example` cannot resolve. Real materials, standards and places (such as Cordura and the IGBC bear-resistance standard) are named for realism only. No product was made or tested, and the certifications and test results in the material are fictional.

The source material was written to look the way real brand material arrives: a brand book that contradicts its own website, prices that changed between documents, expired promotions, owners named in one place and not another. Those problems were planted on purpose and listed in an answer key the model never saw.

## The three layers

| Folder | What it is |
|---|---|
| [`1-source-material/`](1-source-material/) | What a company would hand over: a 14-page brand book (PDF), a dealer line sheet (PDF), an agency campaign brief (Word), a sent email, six web pages and three logo files. |
| [`2-combined-input/`](2-combined-input/) | The text of all of that, extracted into one document. This is exactly what the model read. |
| [`3-codified-brand/.brand/`](3-codified-brand/.brand/) | What came out: the **Draft**. Unedited machine output. |

The Draft has two parts:

- `.brand/source/` holds the codified brand itself, as YAML files plus five short story files. The engine calls this folder `source` because it becomes the brand's own source of truth. It is not the input.
- [`needs-review.yaml`](3-codified-brand/.brand/needs-review.yaml) is the review list: 255 open items (231 inferences, 11 conflicts, 13 gaps) that a person has to decide. [`suggestions.yaml`](3-codified-brand/.brand/suggestions.yaml) holds five optional rule suggestions, and [`completeness.json`](3-codified-brand/.brand/completeness.json) shows which slots are filled, partial or empty.
- `source/brand.yaml` refers to the input as `brand-source.md`. That file is the combined input, published here as [`2-combined-input/combined-input.md`](2-combined-input/combined-input.md).

## How the run went

```mermaid
flowchart TD
    A["1. Source material<br/>PDFs, Word, email, web pages, logos"] -->|text extraction| B["2. Combined input<br/>one text document"]
    B --> W["Cache warm-up<br/>1 call"]
    W --> L["Seven lens calls in parallel<br/>voice, visual, positioning, architecture,<br/>rules, products, library"]
    L --> S["Synthesis<br/>1 call: merge, write the review list"]
    S --> G{"Gate<br/>structure, verify, strict check"}
    G -->|findings| R["Repair<br/>2 rounds"]
    R --> G
    G -->|"repair limit reached;<br/>strict check still failing"| D["3. Draft .brand/<br/>255 open review items<br/>provisional_extracted"]
    D -.->|"not done yet"| H["Human Review"]
    H -.-> C["Compile"]
    C -.-> M["Serve to AI tools over MCP"]

    classDef todo stroke-dasharray: 5 5
    class H,C,M todo
```

**The run stopped at the Draft,** after its limit of two repair rounds, with the strict check still failing. The structure check passed and `brandos verify` reported 0 findings, but the strict check fails on one claim condition that needs a person to confirm or rewrite it (see [`methods.md`](methods.md)). The Draft is marked `provisional_extracted`: nobody has reviewed or approved it.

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

## What comes next

Part 2 will add the human Review of this Draft, the compiled brand, and a test of serving it to AI tools over MCP. They will go into new folders beside these. The Draft in `3-codified-brand/` will stay exactly as the machine wrote it.

## Files

```
1-source-material/      the fictional company's brand material
2-combined-input/       the text the model read
3-codified-brand/.brand/  the machine Draft, unedited
evaluation/
  answer-key.md         what the material was built to test (never shown to the model)
  scoring.md            each case scored against the Draft
  review-checks.md      what the engine does with the Draft
methods.md              how the Draft was produced
```

No license is granted. You are welcome to read and inspect everything here.
