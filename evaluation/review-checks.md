---
title: Review checks, what the engine does with this Draft
description: Scratch-copy tests of the engine on the Yowie Draft. Which review count to use, whether the unresolved bear-resistance claim can reach an approved brand, and whether the Review record can reconstruct the original Draft.
version: 1.0
date: 2026-11-30
---

# Review checks: what the engine does with this Draft

The published Draft was not modified. Every engine command that writes ran against a scratch copy, with decisions recorded by "Test Approver (scratch simulation)". These are mechanical tests of the engine's gates, not a real Review. No AI calls.

## 1. Review count: 137 against 255

Both are correct at different moments. After repair round 2 the ledger held 137 open items. The pipeline then ran the final sweep, which added 105 items for inferred, low-confidence or unsourced values, and the gap pass, which added 13 items for required or recommended slots that are empty (9) or partly filled (4): 137 + 105 + 13 = 255. (Those counts come from gate output, not published.) The final ledger, [`needs-review.yaml`](../3-codified-brand/.brand/needs-review.yaml), has 255 items, all open: 231 inference, 11 conflict, 13 gap.

The ledger alone is not the Review workload. `brandos review status` on the untouched Draft reports two blockers: 255 open items and 521 values with no review evidence. A bulk review of every file covers 374 of those 521 values, leaving 147 that need individual decisions. A progress count should therefore count decisions still needed (open items plus values without evidence), not the ledger's 255 or the strict check's 137.

## 2. The bear-resistance condition

- It is queued twice in the ledger: `slab-bear-resistant-conditions-joined` (path `products.products[YC-SL35].claims[slab-35qt-bear-resistant].conditions`, inference, **priority low**, open): the conditions join four statements from four Sources, and the joined text was labelled verbatim although it appears nowhere word for word in the Source. Repair 2 relabelled it inferred and added this item. (An earlier internal version of this note blamed the PDF ligature "ﬁ" in "certiﬁed". That was wrong: the combined input contains the ligature too.) And `slab-35qt-bear-proof-conflict` (the claim itself, priority medium, open): the product page says "Bear-proof" while the FAQ, brand book and line sheet forbid it.
- Scratch test: every other item was confirmed or deferred and every value given review evidence. The engine still reported `approval: provisional_extracted`, blocked only by those two items. After the test approver revised the condition and confirmed the claim, it reported `human_reviewed` and `brandos check --strict` exited 0.
- But `brandos compile` does not exclude the unresolved claim: with the two items open, the compiled runtime still contained the claim and its joined conditions, with the whole brand marked `provisional_extracted`. So the engine blocks the **approval status**, not the content. The claim can reach an approved brand only if something approves a brand the engine calls provisional. Any tool built on the engine must therefore refuse approval unless the engine reports `human_reviewed` for that exact source and review hash.
- Concern: the condition item is priority low. Claim conditions are served as writing rules, so a review tool should treat any open item on a claim or its conditions as an always-reviewed item, not as one row in a bulk confirm.

## 3. Can the Review record reconstruct the original Draft?

No. Tested on the scratch copy with one revision, one removal and one conflict override, then compared with a preserved copy of the original:

- **Revise** (`voice.register.splits[car-camper].guidance`, the conflict override): the source now holds only the new text. The ledger records the decision, who, when, and a `value_hash` of the new value; the old value is not stored. The revised field is labelled correctly in its field-level provenance, `{ src: 'review by Test Approver ...', basis: authored }`. The entry-level provenance beside it still reads `basis: verbatim` from "03 Who it's for", which is accurate for the entry's other fields but easy to misread as covering the revised text.
- **Remove** (`positioning.competitors[#2]`): the ledger records status removed, who and when, with no value and no hash of what was removed.
- **Confirm**: the source provenance is overwritten, for example `conf: medium, basis: inferred` becomes `conf: high, basis: confirmed`. It does not become "verbatim". The original confidence and basis survive only in the issue text of the ledger item, when one existed.

So the original values of revised and removed entries, and the original confidence and basis of confirmed ones, cannot be recovered from the Review record and the reviewed source. That is why the original Draft is published unchanged and must be kept for each version. Engine observations: confirming replaces the original confidence and basis with `confirmed`, high; removals leave no trace of the removed value; a revised field is labelled `authored` at field level while its entry keeps its Source label. The engine's vocabulary is correct; the losses are the original confidence and basis and the removed values, which the kept original Draft preserves.

## Not checked

The scratch decisions were a mechanical simulation, not a real Review; they test the engine's gates, not decision quality. Suggestions (5 open) do not block approval; whether a review tool should treat them as Review items is open.
