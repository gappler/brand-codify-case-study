---
title: One claim, traced to its source
description: The Slab 35QT bear-resistance claim, from the server's answer back through the codified brand and the combined input to the pages it came from.
version: 1.0
date: 2026-12-02
---

# Traceability

Here is one claim, followed from the answer an AI receives back to the source material.

## 1. What the server answers

`get_claims("slab-35qt-bear-resistant")` ([full answer](examples/get_claims.json)):

```json
{
  "id": "slab-35qt-bear-resistant",
  "claim": "IGBC-certified bear-resistant with two padlocks.",
  "conditions": "Bear-resistant claims name IGBC and say that the certification requires two padlocks.\nThe Slab 35QT is certified bear-resistant by the Interagency Grizzly Bear Committee (IGBC) when it's locked with two padlocks. Nothing is bear-proof, and we don't say it is.\n...",
  "sku": "YC-SL35",
  "product": "Slab 35QT"
}
```

## 2. Where it sits in the brand

[`reviewed-brand/.brand/source/products.yaml`](../reviewed-brand/.brand/source/products.yaml), [lines 302 to 311](../reviewed-brand/.brand/source/products.yaml#L302-L311). The claim has its own source label, and the four conditions share one label for the whole field:

- the claim: brand book, 05 Vocabulary
- the conditions: brand book 07 Claims and testing; the FAQ page; the dealer line sheet; the Slab 35QT page

## 3. Where it is in the combined input

[`1-codify/combined-input/combined-input.md`](../../1-codify/combined-input/combined-input.md), the text the model read:

| Line | Text | From |
|---|---|---|
| [376 to 377](../../1-codify/combined-input/combined-input.md?plain=1#L376-L377) | "IGBC-certified bear-resistant with two padlocks." (the claim) | Brand book |
| [42](../../1-codify/combined-input/combined-input.md?plain=1#L42) | "The Slab 35QT is certified bear-resistant by the Interagency Grizzly Bear Committee (IGBC) when it's locked with two padlocks. Nothing is bear-proof, and we don't say it is." | FAQ page |
| [200](../../1-codify/combined-input/combined-input.md?plain=1#L200) | "IGBC bear-resistant (with two padlocks, sold separately)" | Slab 35QT page |
| [428](../../1-codify/combined-input/combined-input.md?plain=1#L428) | "Bear-resistant claims name IGBC and say that the certification requires two padlocks." | Brand book |
| [675 to 676](../../1-codify/combined-input/combined-input.md?plain=1#L675-L676) | "Do not describe the Slab 35QT as bear-proof. Use "IGBC certiﬁed bear-resistant with two padlocks."" | Dealer line sheet |
| [643](../../1-codify/combined-input/combined-input.md?plain=1#L643) | "IGBC certiﬁed bear-resistant with two padlocks, 35 qt" (the spec row, which agrees) | Dealer line sheet |

## 4. The original pages

- [Brand book](../../1-codify/source-material/yowie-brand-book-v2-1.pdf), page 7 (the claim wording) and page 9 (07 Claims and testing)
- [Dealer line sheet](../../1-codify/source-material/yowie-fw26-dealer-line-sheet.pdf), page 2 (the condition) and page 1 (the Slab 35QT spec row)
- [FAQ page](../../1-codify/source-material/website/faq.html), [line 45](../../1-codify/source-material/website/faq.html#L45)
- [Slab 35QT page](../../1-codify/source-material/website/slab-35qt.html), [line 45](../../1-codify/source-material/website/slab-35qt.html#L45)
