ok. ---
title: The MCP tools, with real answers
description: Each of the 17 tools the Yowie MCP server offers, with one example call and the start of its actual answer.
version: 1.0
date: 2026-12-02
---

# The tools

Each answer below is the start of what the server actually returned for the reviewed brand in [`4-reviewed-brand/`](../4-reviewed-brand/). The full answers are in [`examples/`](examples/). Every answer carries the brand's status (`agent_reviewed`) and the revision it came from.

## Load the brand before writing

### `get_context()`

The whole brand runtime in one answer. An AI loads it before writing.

```json
{
  "schema_version": "0.2.0",
  "source_schema_version": "0.2.0",
  "client_name": "Yowie Supply Co.",
  "compiled_at": "2026-12-02T12:41:40Z",
  "revisions": {
    "source": "sha256:22f2b1f5b33f2e6f89be93534e9dece9d7e88ae518c7b573e3aa94628eab22be",
    "review": "sha256:ac260c1503bd0751734523083db0d2efc7063228b55e62d8c8436f777c86cf77"
  },
  "approval": "agent_reviewed",
  "completeness": {
    "required": {
      "filled": 23,
      "partial": 4,
      "empty": 7,
      "n/a": 0
    },
    "recommended": {
      "filled": 8,
      "partial": 1,
      "empty": 2,
      "n/a": 0
  ... (1674 more lines in examples/get_context.json)
```

### `get_voice()`

Voice: attributes, audience registers, channels, vocabulary, data points.

```json
{
  "attributes": [
    "plainspoken",
    "confident",
    "restrained",
    "dry"
  ],
  "register": "Same voice, different assumed knowledge.",
  "reach_for": [
    "built",
    "engineered",
    "rated",
    "tested",
    "measured",
    "durable",
    "handles",
    "honest",
    "straightforward"
  ],
  "one_line": null,
  "attribute_detail": [
    {
  ... (435 more lines in examples/get_voice.json)
```

### `get_never_say()`

Words never to use, and conditional words with their conditions.

```json
{
  "never_say": [
    "revolutionary",
    "game-changing",
    "epic",
    "passionate",
    "journey",
    "curated",
    "best",
    "ultimate",
    "perfect",
    "we believe",
    "we strive",
    "bear-proof",
    "committed to sustainable gear",
    "the last pack you'll ever buy",
    "the 35",
    "Yowie Packs",
    "the Pack line",
    "keeps ice five days",
    "Pay for the gear, not the logo",
    "Halvorne",
  ... (641 more lines in examples/get_never_say.json)
```

### `get_rules(kind="claims")`

Every rule as one list, filterable by kind, severity or decision owner.

```json
{
  "items": [
    {
      "id": "every-number-tested",
      "rule": "Every number in our copy comes from a test we ran or a certification we hold. If a number isn't in the current product data, it doesn't go in the copy.",
      "severity": "soft",
      "source": "Yowie Brand Book v2.1 PDF, 07 Claims and testing",
      "conf": "high",
      "basis": "verbatim",
      "provisional": false,
      "reason": "Scope: Product facts (prices, specs, weights, ratings) live in the current dealer line sheet and the product data behind yowie.example, not in this book. The examples in this book show how to write a fact. They are not the fact. If the book and the current line sheet disagree on a fact, the line sheet wins. Line sheet: Specs on this sheet are the current source; if a spec here differs from older material, use this sheet.",
      "route_to": "claims",
      "field_sources": {
        "severity": {
          "source": "default: the source states no severity",
          "conf": "high",
          "basis": "confirmed"
        },
        "reason": {
          "source": "Yowie Brand Book v2.1 PDF, 07 Claims and testing; Yowie Brand Book v2.1 PDF, 11 Working with us; brand-book, Source file: yowie-fw26-dealer-line-sheet.pdf",
          "conf": "high",
          "basis": "verbatim"
  ... (330 more lines in examples/get_rules.json)
```

## Facts and claims

### `get_products(sku="YC-SL35")`

Product facts and prices. The only source for prices.

```json
{
  "items": [
    {
      "sku": "YC-SL35",
      "line": "Coolers",
      "price_usd": 285,
      "weight": "22 lb",
      "rated_for": "Car-camper",
      "specs": "Rotomolded, 3\" insulation, 5+ day ice at 90°F ambient (YT-C3), IGBC certiﬁed bear-resistant with two padlocks, 35 qt",
      "name": "Slab 35QT",
      "status": null,
      "price": {
        "amount": 285,
        "currency": "USD"
      },
      "facts": {
        "specs": "Rotomolded, 3\" insulation, 5+ day ice at 90°F ambient (YT-C3), IGBC certiﬁed bear-resistant with two padlocks, 35 qt",
        "weight": "22 lb",
        "rated_for": "Car-camper",
        "construction": "Rotomolded polyethylene, 3\" insulation, freezer-grade gasket",
        "capacity": "35 QT",
        "certification": "IGBC bear-resistant (with two padlocks, sold separately)",
  ... (146 more lines in examples/get_products.json)
```

### `get_claims("slab-35qt-bear-resistant")`

Approved claims with their conditions.

```json
{
  "items": [
    {
      "id": "slab-35qt-bear-resistant",
      "claim": "IGBC-certified bear-resistant with two padlocks.",
      "conditions": "Bear-resistant claims name IGBC and say that the certification requires two padlocks.\nThe Slab 35QT is certified bear-resistant by the Interagency Grizzly Bear Committee (IGBC) when it's locked with two padlocks. Nothing is bear-proof, and we don't say it is.\nDo not describe the Slab 35QT as bear-proof. Use \"IGBC certiﬁed bear-resistant with two padlocks.\"\nIGBC bear-resistant (with two padlocks, sold separately)\n",
      "sku": "YC-SL35",
      "product": "Slab 35QT"
    }
  ],
  "deferred": [
    {
      "path": "products.products[YP-BC45].status",
      "note": "No source states a lifecycle status.",
      "decided_by": "Claude and Codex",
      "decided_at": "2026-12-01",
      "section": "products"
    },
    {
      "path": "products.products[YP-RL22].status",
      "note": "Same.",
      "decided_by": "Claude and Codex",
  ... (105 more lines in examples/get_claims.json)
```

### `get_positioning()`

What the brand is, its audiences, its differentiators.

```json
{
  "what_it_is": "Yowie makes outdoor gear for people who already know what they're doing. Each piece is designed around its job and sold without a story. If Yowie can't measure it, it doesn't claim it.",
  "personas": [
    "The backcountry buyer",
    "The car-camper",
    "Who we don't write for"
  ],
  "persona_detail": [
    {
      "name": "The backcountry buyer",
      "who": "Five-plus years out there. Distrusts marketing-heavy brands and reads the spec table before the headline.",
      "assumed_knowledge": "Experienced: five-plus years out there, reads the spec table before the headline, and takes full specs without translation.",
      "register": "Talk peer-to-peer, full specs, no translation.",
      "buys": "Packs, tents and bags."
    },
    {
      "name": "The car-camper",
      "who": "Quality-aware, not gear-obsessed. Buys once and expects it to last.",
      "assumed_knowledge": "Quality-aware, not gear-obsessed: specs need translating into outcomes.",
      "register": "Translate specs into outcomes: \"5+ days of ice at 90°F,\" not \"3-inch pressure-injected insulation.\"",
      "buys": "Coolers and some tents."
    },
  ... (94 more lines in examples/get_positioning.json)
```

### `get_positions()`

The brand's stated positions.

```json
{
  "items": [
    {
      "id": "skip-the-brand-tax",
      "stance": "Not a discount brand. Our prices are lower than the big names because we skip the brand tax, not because we cut the build.",
      "disagrees_with": "gear priced for the logo and built for the photo shoot"
    },
    {
      "id": "stop-paying-brand-premiums",
      "stance": "Stop paying brand premiums for features that don't matter, and compromises on the ones that do."
    },
    {
      "id": "measure-or-dont-claim",
      "stance": "If Yowie can't measure it, it doesn't claim it."
    },
    {
      "id": "sells-against-marketing",
      "stance": "Sells against marketing. Not other brands. The gear is the argument. We compare on price and on the brand tax, never by naming a competitor."
    },
    {
      "id": "built-for-the-job",
      "stance": "Built for the job, not the brand. No features for the spec sheet. No materials for the marketing copy."
  ... (52 more lines in examples/get_positions.json)
```

## Approved wording

### `get_approved_language("legal")`

Legal lines, attributions and reusable passages, each with its usage and remix permissions.

```json
{
  "items": [
    {
      "id": "legal-warranty",
      "kind": "legal",
      "text": "Guaranteed against defects for the life of the product.",
      "usage": "Write it the way it is: \"Guaranteed against defects for the life of the product.\" Never \"lifetime guarantee\" on its own.",
      "may_run_in": [],
      "remix": false
    },
    {
      "id": "legal-site-footer-terms",
      "kind": "legal",
      "text": "Free shipping on orders over $150 in the contiguous US. 60-day returns on unused gear. Guaranteed against defects for the life of the product.",
      "usage": "Footer of every yowie.example page in the source (home, Packs, Slab 35QT, Fix It First, About, FAQ).",
      "may_run_in": [],
      "remix": false
    },
    {
      "id": "legal-site-copyright",
      "kind": "legal",
      "text": "© 2026 Yowie Supply Co. Yowie is a fictional brand created for a software demonstration; yowie.example is not a real store.",
  ... (39 more lines in examples/get_approved_language.json)
```

### `get_exemplars()`

Published passages that show the voice, word for word.

```json
{
  "items": [
    {
      "id": "home-hero",
      "label": "Home page hero",
      "published": "yowie.example home page (website/index.html); publication date not stated",
      "text": "Built for the job.\nSold without a story.\nYowie makes outdoor gear for people who already know what they're doing. Packs, tents, sleeping bags and coolers, designed around the job and tested in our Missoula workshop. If we can't measure it, we don't claim it.\n"
    },
    {
      "id": "about-what-we-wont-do",
      "label": "About page, What we won't do",
      "published": "yowie.example About page (website/about.html); publication date not stated",
      "text": "What we won't do\nWe won't put a slogan on your pack. We won't pay an athlete to say our gear is good. We won't tell you a product does something we haven't tested.\n"
    },
    {
      "id": "packs-basecamp-45l",
      "label": "Packs page, Basecamp 45L description",
      "published": "yowie.example Packs page (website/packs.html); publication date not stated",
      "text": "This is not an ultralight pack. It's a pack that carries real weight over real terrain without falling apart.\n"
    },
    {
      "id": "faq-ridgeline-overnight",
  ... (88 more lines in examples/get_exemplars.json)
```

### `get_stories("origin")`

The origin story, customer cases and the retired-tagline story.

```json
{
  "items": [
    {
      "id": "origin",
      "kind": "origin",
      "tags": {
        "topic": [
          "founding",
          "testing",
          "pricing"
        ],
        "audience": [],
        "length": "medium"
      },
      "text": "Yowie started in a rented garage in Missoula, Montana.\n\nDana Okafor had guided in the Bitterroot for eleven seasons and had watched too many clients pay $400 for packs that failed at the hip belt. Lise Marten was a materials engineer who had spent six years writing spec sheets for a large outdoor brand. She had stopped believing most of them.\n\nThey built twelve packs that first winter. Nine are still in use. The other three were loaded and dropped until they broke, which was the point: we wanted to know where they broke.\n\nThe founding irritation is still the whole premise. Stop paying brand premiums for features that don't matter, and compromises on the ones that do.\n\nWe sold the first run of Basecamp packs out of the garage in 2020. We added tents in 2022, sleeping bags in 2023 and coolers in 2024. We still test everything in the same place: a loading rig, a cold room and a 90°F chamber in the back of our Missoula workshop.",
      "file": "source/stories/origin.md"
    }
  ],
  "brand_status": {
    "approval": "agent_reviewed",
    "revisions": {
      "source": "sha256:22f2b1f5b33f2e6f89be93534e9dece9d7e88ae518c7b573e3aa94628eab22be",
  ... (12 more lines in examples/get_stories.json)
```

## Visual

### `get_identity()`

Colors, type, logo use, imagery and spacing.

```json
{
  "colors": {
    "Primary. Headers, buttons, the hangtag.": "#5E7050",
    "Signal. Prices, offer dates, warnings. Never large areas.": "#C2755A",
    "Accent. Ratings and test badges only.": "#B8A44A",
    "Neutral. Secondary text, rules and borders.": "#9A7A6A",
    "Text and the logo.": "#1A1915",
    "Base. Backgrounds.": "#F5F2EB"
  },
  "type": {
    "display": "Archivo",
    "body": "Archivo",
    "spec": "IBM Plex Mono"
  },
  "logo": {
    "type": "wordmark and mark",
    "has_svg": true
  },
  "name": null,
  "canonical_lines": {
    "tagline": "Built for the job. Sold without a story."
  },
  ... (182 more lines in examples/get_identity.json)
```

### `get_tokens()`

Color and type as design tokens (DTCG format).

```json
{
  "$description": "Yowie Supply Co. design tokens",
  "$extensions": {
    "ai.agencystate.brand": {
      "revisions": {
        "source": "sha256:22f2b1f5b33f2e6f89be93534e9dece9d7e88ae518c7b573e3aa94628eab22be",
        "review": "sha256:ac260c1503bd0751734523083db0d2efc7063228b55e62d8c8436f777c86cf77"
      },
      "compiler_contract": "engine-0.18.0"
    }
  },
  "color": {
    "Primary. Headers, buttons, the hangtag.": {
      "$value": "#5E7050",
      "$type": "color",
      "$extensions": {
        "ai.agencystate.brand": {
          "role": "Primary. Headers, buttons, the hangtag.",
          "name": "Field green",
          "conf": "high"
        }
      }
  ... (114 more lines in examples/get_tokens.json)
```

## Governance

### `get_decision_owner("pricing")`

Who decides a class of question.

```json
{
  "class": "pricing",
  "owner_role": "brand lead",
  "covers": "Ask the brand lead to route pricing questions.",
  "brand_status": {
    "approval": "agent_reviewed",
    "revisions": {
      "source": "sha256:22f2b1f5b33f2e6f89be93534e9dece9d7e88ae518c7b573e3aa94628eab22be",
      "review": "sha256:ac260c1503bd0751734523083db0d2efc7063228b55e62d8c8436f777c86cf77"
    },
    "notice": "This brand's review includes agent decisions or delegated review. It is not human-reviewed; disclose that when using it.",
    "attribution": {
      "human_decisions": 0,
      "agent_decisions": 285,
      "delegated_by": [
        "case study owner"
      ]
    }
  }
}
```

### `get_interaction_policy()`

The full set of enforceable rules.

```json
{
  "schema_version": "0.2.0",
  "compiled_at": "2026-12-02T12:41:40Z",
  "revisions": {
    "source": "sha256:22f2b1f5b33f2e6f89be93534e9dece9d7e88ae518c7b573e3aa94628eab22be",
    "review": "sha256:ac260c1503bd0751734523083db0d2efc7063228b55e62d8c8436f777c86cf77"
  },
  "voice_rules": {
    "never_say": [
      "revolutionary",
      "game-changing",
      "epic",
      "passionate",
      "journey",
      "curated",
      "best",
      "ultimate",
      "perfect",
      "we believe",
      "we strive",
      "bear-proof",
      "committed to sustainable gear",
  ... (1407 more lines in examples/get_interaction_policy.json)
```

### `get_brand_status()`

Approval status, completeness, and the revision every answer came from.

```json
{
  "approval": {
    "status": "agent_reviewed",
    "revisions": {
      "source": "sha256:22f2b1f5b33f2e6f89be93534e9dece9d7e88ae518c7b573e3aa94628eab22be",
      "review": "sha256:ac260c1503bd0751734523083db0d2efc7063228b55e62d8c8436f777c86cf77"
    },
    "checks": {
      "ledger_valid": true,
      "lapsed": 0,
      "open_items": 0,
      "uncovered_values": 0,
      "values_without_review_evidence": 0,
      "deferred": 34,
      "agent_decisions": 285
    },
    "blocking": [],
    "unbacked": [],
    "attribution": {
      "human_decisions": 0,
      "agent_decisions": 285,
      "agent_record_ids": [
  ... (332 more lines in examples/get_brand_status.json)
```

## Checking copy

### `check_copy(text="Bear-proof! The best cooler ...")`

Checks a draft against the rules. See check-copy.md.

```json
{
  "violations": [
    {
      "rule_id": "never-say",
      "severity": "hard",
      "category": "voice",
      "match": "Bear-proof",
      "index": 0,
      "message": "Never-say word: 'Bear-proof'. Nothing is bear-proof. Instead: IGBC-certified bear-resistant with two padlocks.",
      "provisional": false,
      "source": "Yowie Brand Book v2.1 PDF, 05 Vocabulary; brand-book, Source file: yowie-fw26-dealer-line-sheet.pdf",
      "field_sources": {
        "severity": {
          "source": "review by Claude and Codex, 2026-12-01",
          "conf": "high",
          "basis": "authored"
        },
        "instead": {
          "source": "Yowie Brand Book v2.1 PDF, 05 Vocabulary",
          "conf": "high",
          "basis": "verbatim"
        }
  ... (150 more lines in examples/check_copy-after.json)
```
