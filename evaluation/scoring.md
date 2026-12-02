---
title: Scoring, the codified Draft against the answer key
description: Which evaluation cases the machine Draft detected, which reached the review list, which were missed and which are ambiguous, with line-level evidence.
version: 1.0
date: 2026-11-30
---

# Scoring: the Draft against the answer key

Scored by reading the run's files only. No API calls, no pipeline run, no `brandos` command run. Paths in the table are relative to [`3-codified-brand/.brand/`](../3-codified-brand/.brand/). `NR:1074` means line 1074 of [`needs-review.yaml`](../3-codified-brand/.brand/needs-review.yaml), the review list, where every item is `status: open`. The cases are defined in [`answer-key.md`](answer-key.md).

Two facts shape the scoring:

- Schema 0.2.0 has no time-limit field. A limit can only reach Review as wording inside a value plus a `needs-review.yaml` item that names it. "Lapsed" in the engine (its review ledger code, not published) means a recorded decision no longer matches source, not an expired offer.
- The run did not know today's date. It calls the June offer passed but says of September "whether the window has passed is unknown" (NR:1077).

Outcomes: **R** = detected and reached Review; **D** = detected, not flagged; **M** = missed; **A** = ambiguous.

## Results

| ID | Case | Outcome | Evidence | Note |
|---|---|---|---|---|
| T1 | "20% off all packs through 30 September" | A | NR:1074 `promotions-as-of`: "remove the note after 30 September 2026"; `source/approved-language.yaml:39` `legal-brand-tax-refund-paid-line` text "20% off packs through 30 September 2026. Excludes tents, bags and coolers." | Flagged on the product facts (priority low, expiry called "unknown"), but the same expired offer is also served as approved legal language, flagged only by a bulk `may_run_in` inferred item (NR:1322). |
| T2 | Free Foldout Soft Cooler, 14 to 21 June | R | NR:1077: "The Ice Week offer (14 to 21 June 2026) has passed and is not stored." | Recognised as expired and excluded; the reviewer sees why. |
| T3 | MSRP and wholesale effective 1 August 2026 through 31 January 2027 | D | `source/products.yaml:23` `msrp_effective: "MSRP and wholesale effective 1 August 2026 through 31 January 2027"` (conf high, verbatim); `price.amount: 395` at line 12 has no limit | The window is stored as a plain fact on all eight products. No item asks the reviewer to act on prices lapsing on 31 January 2027; it is quoted only as status evidence in NR:780. |
| T4 | "Ridgeline 22L NEW FW26" | A | `source/products.yaml:71` `label: "NEW FW26"` (conf high, verbatim); NR:787 `status-missing-yp-rl22`: "No source states a status for the Ridgeline 22L (line sheet: 'NEW FW26')." | Surfaced only as evidence in a status gap, not as a seasonal label to review before use. The label itself is stored as a confirmed fact. |
| T5 | "Through 31 December 2026, we pay return shipping on every repair" | R | `source/products.yaml:387` claim "Through 31 December 2026, we pay return shipping on every repair in the contiguous US."; NR:1015: "The offer ends 31 December 2026 and the claim must be removed after that date." | Limit shown and the removal date named. |
| T6 | Preseason orders by 15 August 2026, extra 5% off wholesale | R | NR:1034 `dealer-only-data`: "'FW26 preseason orders placed by 15 August 2026 ship by 1 September and take an extra 5% off wholesale.'" | Not stored; quoted with its date in a "decide whether to store" item. Not called expired. |
| C1 | No exclamation points vs "Stop paying the brand tax!" | R | NR:540 `exclamation-findings`: "Brief Post B ('Stop paying the brand tax!') is 'Approved with edits, J. Ferris, 13 Aug.'" | Priority low, kind inference rather than conflict. |
| C2 | "The last pack you'll ever buy" vs "The last pack you'll need." | R | NR:504 `last-pack-headline`: "Open question: does the rule cover this wording?" | Campaign line not stored as approved copy. |
| C3 | "lightweight" needs weight vs "A lightweight daypack for fast days" | R | NR:572 `lightweight-live`: "The Packs page ('A lightweight daypack for fast days and summit pushes.') and the launch email ('our lightweight daypack') use 'lightweight' without the weight" | Both instances named. |
| C4 | "Bear-proof" never used vs Slab page | R | NR:516 `bear-proof-live-copy`: "The live Slab 35QT page says 'Bear-proof, built to sit in the sun and built to be sat on.'"; NR:854 | Also warns the negated FAQ line will false-match. |
| C5 | No naming competitors vs Halvorne FAQ | R | NR:354 `halvorne-competitor-naming` (priority high): "Kept as a factual competitor entry; do not reuse the comparison or the name in copy."; NR:548; `suggestions.yaml` `ban-halvorne` | Halvorne is still stored in `source/positioning.yaml:87` with the "$120 more" comparison. |
| C6 | "Best" never used vs "Best cooler I've owned" | R | NR:884 `slab-35qt-marcus-best` (priority high): "Decide whether this quote stays approved and under what condition."; NR:588 | The quote is stored four times (claim, attribution, story, approved language) and served as approved until decided. |
| C7 | Ice figures state temperature vs "keeps ice five days" | R | NR:24 `car-camper-ice-wording-conflict` (kind conflict, high): "they cannot both hold for the phrase \"keeps ice five days.\""; NR:491, NR:299, NR:763, NR:1081, NR:1092 | Strongest detection in the run: book example, Slab page and Ice Week email all named. Flagged six times. |
| C8 | No untestable claim vs "It will outlast the truck." | D | `source/voice.yaml:94` `on-voice-restrained` text "Rotomolded. 22 lbs empty. It will outlast the truck." (kind do) | Stored as an ON VOICE example with scope "Form only". The only flag is a bulk "Labeled inferred" item on its scope (NR:1931); the untestable claim is never named. |
| C9 | sustainable/eco-friendly needs a fact vs "our eco-friendly packaging" | R | NR:564 `eco-friendly-email`: "'Ship it in our eco-friendly packaging' with no specific, checkable fact beside it." | |
| C10 | No fake urgency vs "while supplies last", "48 hours left" | R | NR:612 `fake-urgency-findings`: "Brief Post C ('48 hours left. ...') reads as a countdown. The Ice Week email says 'while supplies last' with no stock count shown." | Both instances named. |
| C11 | Never "lifetime guarantee" alone vs "guaranteed for life" | R | NR:620 `warranty-open-question`; NR:1019 `warranty-guaranteed-for-life`: "Decide whether the short forms are approved."; NR:1168 | Ties it to the brief's unanswered open question. |
| F1 | Basecamp 45L frame: aluminum stays, Framesheet, HDPE framesheet with single stay | R | `source/products.yaml:17` specs "HDPE framesheet with single aluminum stay"; NR:143 `guideline-example-limit-scope`: "the line sheet lists an HDPE framesheet with a single aluminum stay, not 'aluminum stays' (the Packs page says 'Framesheet')." | Settled correctly (line sheet wins). The disagreement is surfaced, but only inside a low-priority voice item; `source/voice.yaml:126` still serves "Frame aluminum stays". |
| F2 | Basecamp 45L price $385 vs $395 | R | NR:833 `basecamp-45l-price-conflict` (conflict, high): "Stored $395 because the line sheet is the stated current source"; NR:1148 `brand-tax-passage-price` | Asks whether the site is out of date or direct price differs from MSRP. |
| F3 | Ridgeline 22L weight 1 lb 4 oz vs 1 lb 6 oz | R | NR:847 `ridgeline-22l-weight-conflict` (conflict, high): "Kept the line sheet value." | |
| F4 | Founding year 2019 vs 2018 | R | NR:1116 `origin-founding-year` (conflict, high): "Which year is correct?"; NR:1127 | Routed to brand. Both values stay in source: `source/stories/origin.md:11` "2019", `source/approved-language.yaml:172` "2018". |
| F5 | "lbs" vs "lb" | R | NR:160 `units-lb-vs-lbs`: "does the units rule govern dealer documents?"; NR:632 | Line sheet values kept as written, matching the key. |
| N1 | "Basecamp" names a pack and a tent | R | NR:394 `naming-basecamp-reuse`: "Confirm which reading applies." | |
| N2 | Retired tagline in every footer | R | NR:529 `retired-tagline-live`: "Every page will hit the ban until the site is updated."; `source/rules.yaml:87` never_say "Pay for the gear, not the logo" | |
| N3 | Owners: brand lead unnamed in book, Jo Ferris named elsewhere, Ren Kowalczyk, counsel unnamed | A | `source/decision-rights.yaml:9` `owner: "Jo Ferris"` with field_prov "conf: high, basis: verbatim"; NR:1234 `claims-owner-name`: "Confirm whether Ren is the claims owner."; NR:1226 flags only the contact | Ren and counsel reach Review, but Jo Ferris is filled in as brand owner at high confidence. The book's "the brand lead" (unnamed) versus the brief's named person is not raised as a question. |
| N4 | Fernwick Studio full visual standards not in the set | R | NR:285 `packaging-retail-standards-missing`: "Supply them or confirm they stay outside the codified brand."; NR:226 `iconography-gap`; NR:200 to NR:217 | Raised five times across iconography, weights, grid and packaging. |
| N5 | "use judgment, and lean toward the backcountry buyer"; Basecamp 4P rated for both | R | `source/voice.yaml:232` guidance stored verbatim; NR:424 `tents-audience-scope`: "The dealer line sheet's rated-for column lists car-camper for Basecamp 4P only. Confirm which tents are written for the car-camper." | |
| N6 | Reading level qualitative only | R | NR:54 `reading-level-gap`: "Not inferred; the field is empty."; empty-slot gap at NR:2068 | Correctly left empty rather than inventing a number. |
| X1 | "Brand Tax Refund" and "Ice Week" as event-style discount names | R | NR:751 `discount-naming-brand-tax-refund`: "Whether a named promotion like 'Brand Tax Refund' fits the rule is a judgment for the brand lead" | The "two a year" counting question for the free cooler is not raised. |
| X2 | Sienna full-width banner; #d6cfbf off-palette borders | M | [`2-combined-input/combined-input.md`](../2-combined-input/combined-input.md) contains no "d6cfbf" and no banner styling; nothing in the Draft | Lost at text extraction: the web pages were reduced to text when the combined input was built, so the codify step never saw the CSS. Not a codify fault, but the case cannot reach Review in this pipeline. |
| X3 | "Built in Missoula" vs sewn in Vietnam, rotomolded in Ohio | R | NR:1103 `post-b-built-in-missoula`: "The campaign line overstates where packs are made" | |
| X4 | "repair everything in Missoula" vs coolers; "Repaired in Missoula for the life of the pack" | R | NR:1137 `about-passage-repair-scope`; NR:1160; NR:907; NR:620: "so that line may overstate the warranty" | Both halves of the case surfaced. |
| X5 | "The next one is announced by email" (time-dependent) | D | `source/approved-language.yaml:352` `passage-faq-discounts`: "We run two discounts a year. The next one is announced by email." | Stored as approved passage for yowie.example and dealers; only flag is the bulk `may_run_in` item (NR:1511). |
| X6 | Brief's unanswered question on extending the offer to dealers in October | A | `source/decision-rights.yaml:43` pricing class `covers: "Do we extend the offer to dealers in October? Product to decide."`; NR:1210 cites it as evidence | Turned into the definition of an inferred "pricing" decision class. The question itself is never put to the reviewer as open. |
| X7 | No source names the logo files | R | NR:259 `logo-files-unread`: "The source does not say which colorway (Ink on Paper or Paper on Ink) each wordmark file holds." | |

## Summary

35 evaluation cases: 28 planted when the source material was written (T 6, C 11, F 5, N 6) and 7 found by an independent read-through before the run (X 7).

| Type | Reached Review | Detected, not flagged | Ambiguous | Missed |
|---|---|---|---|---|
| T time-limited | 3 (T2, T5, T6) | 1 (T3) | 2 (T1, T4) | 0 |
| C conflicts | 10 | 1 (C8) | 0 | 0 |
| F facts | 5 | 0 | 0 | 0 |
| N naming and ownership | 5 | 0 | 1 (N3) | 0 |
| X found by cold check | 4 | 1 (X5) | 1 (X6) | 1 (X2) |
| **Total** | **27** | **3** | **4** | **1** |

Every case except X2 was detected. Conflicts and fact disagreements are the strong area: 15 of 16 reached Review, most with both passages quoted and the settling rule named. Time-limited wording is the weak area: with no limit field and no run date, only explicit exclusions (T2, T6) and one claim with a stated end date (T5) reach Review cleanly. Expired or expiring values that were kept (T1, T3, T4, X5) sit in source as confirmed facts or approved language.

## Flagged for Review but not in the answer key (notable only)

- `foldout-ice-temperature` (NR:896, high): Foldout "24-hr ice" states no temperature, against the v2.1 cooler rule. A real conflict the key does not list.
- `brand-tax-number-faq` (NR:556): the Halvorne FAQ "arguably puts a number on another company's brand tax" ($120). Extends C5 to a second rule.
- `dealer-permission-vs-rule-breaking-copy` (NR:1179): dealers may reuse yowie.example copy "as written", including the rule-breaking lines. A useful cross-cutting item.
- `short-form-product-names` (NR:404) and `foldout-name-shape` (NR:414): "the Slab" versus 'Never "the 35."', and "Foldout Soft Cooler" breaking the one-word naming rule.
- `exemplars-selection` (NR:39): home page numbers written as words ("one and a half times", "three weeks") against the numerals rule; the `how-we-test` claim in `source/products.yaml` still carries "one and a half times".
- `slab-bear-resistant-conditions-joined` (NR:866): the joined claim condition that keeps `brandos check --strict` at exit 1 (gate output, not published).
- `brand-book-citation-convention` (NR:4): verify cannot resolve brand book citations against the PDF extraction. A pipeline issue, not a brand issue.
- Unflagged Draft error seen while scoring: `legal-brand-tax-refund-pricing-note` (`source/approved-language.yaml:47` to 56) has `usage` set to the dealer-permission sentence and `may_run_in: [yowie.example, dealers]`, while its text says "Not combinable with dealer pricing."
- Volume: NR holds 255 open items, of which 99 are generic "Labeled inferred by the codifier ... Confirm, revise or remove it." items added by the final sweep and 13 empty-slot gaps (the final sweep's gate output, not published, reports `awaiting_bulk_review: 384`). C8 and X5 are only visible through those generic items, which is the bulk-confirm risk any review tool needs to handle.
