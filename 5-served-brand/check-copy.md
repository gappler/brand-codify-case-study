---
title: check_copy, and how two decisions change it
description: A deliberately bad draft, what check_copy catches and what it cannot check, and the same check before and after two review decisions changed.
version: 1.0
date: 2026-12-02
---

# check_copy

A deliberately bad draft:

> Bear-proof! The best cooler you'll ever own. The Slab 35QT keeps ice five days. Only a few left, so grab yours before the event ends.

## What it catches

| Found | Rule | Severity |
|---|---|---|
| "Bear-proof" | Never said. "Nothing is bear-proof." Instead: IGBC-certified bear-resistant with two padlocks. | hard |
| "!" | No exclamation points, the brand book's one hard formatting rule | hard |
| "best" | On the Refuse list: "These are always out. Evidence does not bring them back." | hard |
| "keeps ice five days" | Any ice figure states its temperature. Instead: 5+ days of ice at 90°F | soft |
| "Only a few left" | Only when the stock is real and shown | soft |
| "event" | Never as the name for a discount | soft |

Result: `passes: false`, 3 hard and 3 soft findings. Each finding names the brand book section or source file it comes from. Full answer: [`examples/check_copy-after.json`](examples/check_copy-after.json).

## What it cannot check

The answer also lists the rules it did not check, so nobody mistakes a clean result for a full review: numerals, units, sentence-case headlines and product names keeping their size. Those still need a person or the AI's own judgment. The `review-draft` prompt runs the check and then lists these judgment calls.

## Two severity decisions changed

The machine Draft gave every never-say word the default severity, soft, because the brand book labels none of them hard or soft. The first review confirmed that default. On a second look, the brand book's own wording is plain: the Refuse list is "always out", and "'Bear-proof' is never used." So two decisions were added to [`review/decisions.yaml`](../review/decisions.yaml):

```yaml
- action: revise
  path: rules.never_say[#0].severity
  value: hard
- action: revise
  path: rules.never_say[bear-proof].severity
  value: hard
```

The brand was rebuilt from the Draft with the same script, and the same draft was checked again:

| | Before | After |
|---|---|---|
| "Bear-proof" | soft | **hard** |
| "best" | soft | **hard** |
| Hard findings | 1 | 3 |
| Source revision | `sha256:6f45ff8dc159...` | `sha256:22f2b1f5b33f...` |
| Review revision | `sha256:a0a5c3f8ac9c...` | `sha256:ac260c1503bd...` |

The other findings kept their severity, and both checks still fail. Both revision hashes changed. Every answer carries the revision it came from, so a tool can tell which version of the brand it used. Both answers are in [`examples/`](examples/) (`check_copy-before.json`, `check_copy-after.json`).
