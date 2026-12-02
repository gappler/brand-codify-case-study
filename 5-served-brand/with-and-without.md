---
title: The same request, with and without the brand
description: One product-description request run twice on the same model, once with no tools and once with only the Yowie MCP server.
version: 1.0
date: 2026-12-02
---

# With and without the brand

The same request ran twice on the same model (Claude Sonnet 5.5) in Claude Code's headless mode, with no user settings and no built-in tools. The second run added only the Yowie MCP server. The full record is in [`examples/with-and-without.json`](examples/with-and-without.json).

> Write a product description of about 60 words for the Yowie Supply Co. Slab 35QT cooler, for the product page on the Yowie website. Return only the description.

## Without the brand

No tool calls.

> Keep it cold from first cast to last call with the Yowie Supply Co. Slab 35QT cooler. Its 35-quart capacity gives you room for drinks, food and the day's essentials, while the Slab's no-nonsense design is made for truck beds, campsites, boat decks and backyard hangs. Pack it, haul it and get outside. Yowie's Slab is ready when you are.

It reads well and says almost nothing: no ice figure, no construction, no certification. It is lifestyle copy, which the Yowie brand book rules out.

## With the brand

The model called `get_voice`, `get_never_say`, `get_rules`, `get_products`, `get_claims`, `get_approved_language`, `get_brand_status` and `check_copy`, in that order.

> **Slab 35QT**
> 35 QT. 22 lbs empty. Rotomolded polyethylene, 3" insulation, freezer-grade gasket.
>
> 5+ days of ice at 90°F.\* IGBC-certified bear-resistant with two padlocks (sold separately). The lid latches seal flat and the handles fold in, so it packs tight in the back of your car. If a latch or hinge fails, we send you the part. Guaranteed against defects for the life of the product.
>
> \*Yowie test YT-C3: 90°F chamber, 2:1 ice to contents by weight, lid closed, measured until 50% of the ice is gone. Your results will vary with how often you open it.
>
> ---
>
> Before publishing: link the ice figure to the YT-C3 test note on the page. The brand guidance used here was agent-reviewed, not human-reviewed.

Every fact in it comes from the brand: the specs and construction from the product record, the bear-resistance wording from the approved claim and its conditions, the warranty line and the test footnote from approved language. The ice figure states its temperature, the certification names IGBC and two padlocks, and there are no exclamation points. It is longer than asked: 97 words before the separator. After the separator it adds a note for the publisher, asking them to add the link to the YT-C3 test note that the brand requires on product pages, and disclosing that the brand was reviewed by AI agents.

One run per condition. Recorded cost: $0.0112 without the brand, $0.1987 with it.
