---
title: Review, how the Draft became the served brand
description: Who reviewed the Draft, how decisions are recorded and applied, what changed and why, and the engine limits met along the way.
version: 1.0
date: 2026-12-02
---

# Review

The machine Draft ([`1-codify/draft-brand/`](../../1-codify/draft-brand/)) had 255 open review items. A brand is only served as reviewed once every item has a decision.

## Who reviewed it

This is a proof of concept, so the case study owner delegated the Review to two AI agents, Claude and Codex. Codex wrote a first-pass brief, Claude drafted and applied the decisions, Codex reviewed the result and asked for further changes, and both agreed on the final set.

The engine records who decided. Every decision carries `reviewer_kind: agent` and `delegated_by: case study owner`, so the brand compiles as **`agent_reviewed`**, not `human_reviewed`. The server passes that status, with a notice, to every AI tool that connects, and the server's instructions tell the AI to disclose it. A brand for real use would have a person make these decisions.

## How decisions are recorded

Every decision is in [`decisions.yaml`](decisions.yaml), with its reason. Any open item the file does not name is confirmed as the machine wrote it. An unpublished script copied the untouched Draft, applied every decision through the engine, then ran the checks and compiled. The result is [`reviewed-brand/`](../reviewed-brand/).

To change the brand, edit `decisions.yaml` and rerun the script. The Draft never changes. [`served-brand/check-copy.md`](../served-brand/check-copy.md) shows how two severity decisions changed the served answer.

Final checks: 0 open items, 0 lapsed decisions, `brandos verify` 0 findings, `brandos check --strict` passes.

## Highlights of what changed, and why

| Draft | Reviewed | Reason |
|---|---|---|
| The car-camper register's model line: "keeps ice five days" | "5+ days of ice at 90°F" | The brand book's newer claims rule requires the temperature and names "keeps ice five days" as the wrong form. |
| Foldout claim: "24-hr ice (YT-C3)" | "24 hours of ice at 90°F (YT-C3)" | Same rule. Test YT-C3 runs in a 90°F chamber. |
| Competitor entry naming Halvorne, from the FAQ | The brand book's own comparison with "the big names" | "No naming competitors, even when it's true. Even when a customer asks." |
| September 20% offer stored as a product fact and in two legal lines | Removed | The offer ended 30 September 2026. |
| Home page passage quoting the Basecamp 45L at $385 | Removed | The line sheet sets $395 from 1 August 2026. |
| Founding year: 2019 (brand book), 2018 (About page) | No year | The sources disagree and none settles it. |
| "We design, test and repair everything in Missoula" | Repair limited to packs, tents and sleeping bags | Coolers are not repaired in the workshop; parts are sent instead. |
| Bear-resistant condition: "the certification is named (IGBC)" | Names IGBC and two padlocks | The certification requires two padlocks. |
| Customer quote "Best cooler I've owned" as a claim, attribution and story | Removed from claims and attributions, and withdrawn from reuse in the story (it remains in the records) | "Best" is a word the brand never uses, and the ice result gives no temperature. |
| "Sit on it. Stand on it." as a claim | Removed | No load figure is published, and the brand bars claims it cannot test. |
| Foldout made in: "Coolers are rotomolded in Ohio" | Removed | The Foldout is a soft cooler; that line describes the Slab. |
| Pricing questions owned by "product", covering an expired October question | Owned by the brand lead | No source names a pricing owner; the brand book says to ask the brand lead. |
| No channels recorded | Product page, email and social, each restated from the brand book | So copy can be written for a channel. |
| Refuse list and "bear-proof" severity: soft (the default) | Hard | "These are always out. Evidence does not bring them back." |

Left empty on purpose: 12 of the 13 gaps were deferred, including the gap covering the eight missing product lifecycle statuses (the others include mission, reading level and typeface weights). The 13th, channels, was filled. The source material does not state them, and inventing them would be worse than leaving them empty.

## Engine limits met on the way

- **List entries are tracked by position.** Removing the first competitor would have made the next one look like the removed value returning, so the Halvorne entry was rewritten instead of deleted.
- **Stories cannot be removed through the engine.** The customer quote was withdrawn inside its story file instead.
- **Two item paths did not resolve.** The model named typeface entries by family (`visual.type[Archivo]`), and the engine names them by position (`visual.type[#0]`). The paths were corrected before applying decisions, and two generic duplicates the mismatch had created were dropped. No brand content changed.
