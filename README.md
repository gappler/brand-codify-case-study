---
title: Brand codify case study
description: One fictional brand's source material, the text a model read, the machine-readable brand it produced (scored against a hidden answer key), and the reviewed brand served to AI tools over MCP.
version: 2.0
date: 2026-12-02
status: complete; the hosted server address is pending
---

# Brand codify case study

This repo shows one run of a brand codification pipeline from start to finish. The pipeline takes a company's brand material and turns it into a machine-readable brand that AI tools can follow. AI tools would read it through MCP (Model Context Protocol), a standard way for tools such as Claude or Cursor to ask a server for context. The reviewed brand is served that way: [`5-served-brand/`](5-served-brand/) shows real answers from the server. Public connection instructions will follow when the server is live.

The brand is **Yowie Supply Co.**, a fictional outdoor gear company (packs, tents, coolers) written for this test. It has no connection to any real company or product that uses the name Yowie. Every person, company, product, price and promotion in it is invented, and its web address `yowie.example` cannot resolve. Real materials, standards and places (such as Cordura and the IGBC bear-resistance standard) are named for realism only. No product was made or tested, and the certifications and test results in the material are fictional.

The source material was written to look the way real brand material arrives: a brand book that contradicts its own website, prices that changed between documents, expired promotions, owners named in one place and not another. Those problems were planted on purpose and listed in an answer key the model never saw.

## The layers

| Folder | What it is |
|---|---|
| [`1-source-material/`](1-source-material/) | What a company would hand over: a 14-page brand book (PDF), a dealer line sheet (PDF), an agency campaign brief (Word), a sent email, six web pages and three logo files. |
| [`2-combined-input/`](2-combined-input/) | The text of all of that, extracted into one document. This is exactly what the model read. |
| [`3-codified-brand/.brand/`](3-codified-brand/.brand/) | What came out: the **Draft**. Unedited machine output. |
| [`review/`](review/) | Every Review decision, with its reason. |
| [`4-reviewed-brand/.brand/`](4-reviewed-brand/.brand/) | The Draft after Review, compiled into the files the server reads. |
| [`5-served-brand/`](5-served-brand/) | What the server gives an AI tool, and real answers from it. |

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
    D --> H["Review<br/>by AI agents, delegated by<br/>the case study owner"]
    H --> C["4. Reviewed brand<br/>0 open items, compiled<br/>agent_reviewed"]
    C --> M["5. Served over MCP<br/>17 tools, 4 prompts"]
```

**The run stopped at the Draft,** after its limit of two repair rounds, with the strict check still failing. The structure check passed and `brandos verify` reported 0 findings, but the strict check fails on one claim condition that needs a person to confirm or rewrite it (see [`methods.md`](methods.md)). The Draft is marked `provisional_extracted` and stays exactly as the machine wrote it. The reviewed copy is in [`4-reviewed-brand/`](4-reviewed-brand/).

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

## Review

The Draft had 255 open items. This is a proof of concept, so the case study owner delegated the Review to two AI agents, Claude and Codex, who agreed on every decision. The engine records that: every decision is marked as an agent decision, so the brand compiles as `agent_reviewed`, never `human_reviewed`, and any AI using it is told so.

Highlights of what the Review changed: ice figures without a temperature, a named competitor, an expired offer still on sale, an old price, a founding year the sources disagree on, a repair promise that coolers do not get, and a banned superlative in a customer quote. [`review/README.md`](review/README.md) highlights changes and explains why. Every decision lives in one file, [`review/decisions.yaml`](review/decisions.yaml). An unpublished script rebuilt the reviewed copy from the untouched Draft, so changing the brand means editing that file and rerunning it.

## The served brand

Captured answers from the server are in [`5-served-brand/`](5-served-brand/). Public connection instructions will follow when the server is live. Start here:

- [The same request with and without the brand](5-served-brand/with-and-without.md)
- [A bad draft, checked, and two decisions changing the result](5-served-brand/check-copy.md)
- [One claim traced back to the page it came from](5-served-brand/traceability.md)
- [Every tool, with a real answer](5-served-brand/tools.md)

## Limits

- The brand and everything in it is fictional.
- It was reviewed by AI agents, not by a person.
- `check_copy` checks banned and conditional words, recognized formatting rules and, in HTML or CSS, colors and fonts. It lists the rules it could not check, such as numerals and headline case, and those still need judgment.
- Some slots are empty on purpose, such as the mission and the reading level, because the source material does not state them.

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
review/
  README.md             how the Review was done, and what changed
  decisions.yaml        every Review decision, with its reason
4-reviewed-brand/       the reviewed brand: source, review record and compiled files
5-served-brand/
  README.md             what the server gives an AI tool
  with-and-without.md   the same request with and without the brand
  check-copy.md         checking a draft; two decisions changing the result
  traceability.md       one claim traced to its source
  tools.md              the 17 tools, with real answers
  examples/             the full answers
```

No license is granted. You are welcome to read and inspect everything here.
