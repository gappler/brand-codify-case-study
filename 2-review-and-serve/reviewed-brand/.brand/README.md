---
title: Reviewed brand
description: A guide to the reviewed brand source and the compiled files the server reads.
version: 0.1
date: 2026-12-06
status: complete
---

# Reviewed brand

Claude and Codex, two AI agents, reviewed Yowie's brand on the case study owner's behalf. The brand's review status is `agent_reviewed`, which records that the review was done by agents rather than a person. The source is the YAML and Markdown in `source/`, and the build uses that source and the review records to produce `brand-runtime.json`, `interaction-policy.json`, `tokens.json`, `stories.json` and `completeness.json` for the server. Compare with the [machine Draft](../../../1-codify/draft-brand/.brand/) or see [what the server returns](../../served-brand/).

## Files and folders

| Name | What it holds |
|---|---|
| `brand-runtime.json` | The brand context the server draws on, including identity, voice, positioning, products, claims and who owns decisions. |
| `completeness.json` | A report showing which fields are filled, partial or empty, with zero open review items and the agent review status. |
| `interaction-policy.json` | The rules used for copy checks, covering wording, formatting, claims and visuals, plus exceptions for approved wording. |
| `needs-review.yaml` | The Draft's review items with their recorded outcomes and reviewer details. |
| `stories.json` | The five story records in the format the server reads, including the withdrawal notice for Marcus T.'s quote. |
| `suggestions.yaml` | The five proposed rule additions and whether each was accepted or rejected. |
| `tokens.json` | The brand's color values and fonts, with their intended uses. |
| `source/` | The reviewed YAML brand files and Markdown story files used to build the server files. |
| `source/approved-language.yaml` | Reviewed legal wording, quote attributions and reusable passages, with notes on how to use them. |
| `source/architecture.yaml` | The four product lines, their intended buyers, which products belong in each line and how to write their names. |
| `source/brand.yaml` | The company name, current tagline and reference to the combined input in `brand-source.md`. |
| `source/decision-rights.yaml` | Who handles brand, claims, legal, voice and visual decisions, plus the limits of the pricing guidance. |
| `source/positioning.yaml` | What Yowie sells, who it writes for, what sets it apart and how it compares itself with other brands. |
| `source/positions.yaml` | Individual stances on pricing, testing, product design and branding. |
| `source/products.yaml` | Reviewed product names, item codes, prices and specs, plus claims and the conditions that go with them. |
| `source/rules.yaml` | Reviewed rules for wording, formatting, claims and visuals. |
| `source/visual.yaml` | Colors, fonts, logo files and usage, clear space and photography guidance. |
| `source/voice.yaml` | How Yowie sounds, how it writes for different buyers, and examples of wording. |
| `source/stories/` | The founding story, the retired tagline note, two customer quotes and a withdrawal notice for a third quote. |
| `source/stories/helen-r-slab-35qt.md` | Helen R.'s quote about the cooler's weight and raccoons. |
| `source/stories/marcus-t-slab-35qt.md` | A notice withdrawing Marcus T.'s testimonial and instructing readers to avoid quoting or paraphrasing it. |
| `source/stories/origin.md` | The Missoula garage story, the first packs and how they were tested, with the disputed founding year removed. |
| `source/stories/priya-n-basecamp-45l.md` | Priya N.'s quote about carrying 40 pounds of climbing gear for a week and coming back with a scuffed pack base. |
| `source/stories/tagline-retired.md` | The old tagline, why it made Yowie sound like a discount brand and the line that replaced it. |
