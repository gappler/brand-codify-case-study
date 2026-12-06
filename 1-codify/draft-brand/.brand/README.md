---
title: Machine Draft
description: A guide to the files the model produced before review.
version: 0.1
date: 2026-12-06
status: complete
---

# Machine Draft

This is the untouched output the model produced from the brand material for Yowie Supply Co., a fictional outdoor gear company. Open items, errors and empty fields are expected at this stage, and the model recorded the issues it flagged in [`needs-review.yaml`](needs-review.yaml). See [Review and serve](../../../2-review-and-serve/) for what changed after review.

## Files and folders

| Name | What it holds |
|---|---|
| `completeness.json` | A report showing which brand fields are filled, partial or empty, plus the count of open review items. |
| `needs-review.yaml` | The 255 open review items, with the assumption, conflict or gap behind each one. |
| `suggestions.yaml` | Five optional additions to the wording and visual rules, with reasons for each. |
| `source/` | The brand files the model wrote, in YAML, plus five Markdown story files. |
| `source/approved-language.yaml` | Legal wording, quote attributions and reusable passages, with notes on how to use them. |
| `source/architecture.yaml` | The four product lines, their intended buyers, which products belong in each line and how to write their names. |
| `source/brand.yaml` | The company name, current tagline and reference to the combined input the model read. |
| `source/decision-rights.yaml` | Who handles brand, claims, legal, voice, visual and pricing decisions, as recorded by the model. |
| `source/positioning.yaml` | What Yowie sells, who it writes for, what sets it apart and how it compares itself with other brands. |
| `source/positions.yaml` | Individual stances on pricing, testing, product design and branding. |
| `source/products.yaml` | Product names, item codes, prices and specs, plus claims and the conditions that go with them. |
| `source/rules.yaml` | Words to avoid or use with care, plus rules for formatting, claims and visuals. |
| `source/visual.yaml` | Colors, fonts, logo files and usage, clear space and photography guidance. |
| `source/voice.yaml` | How Yowie sounds, how it writes for different buyers, and examples of wording from the source material. |
| `source/stories/` | Three customer quotes, the founding story and the note on the retired tagline. |
| `source/stories/helen-r-slab-35qt.md` | Helen R.'s quote about the cooler's weight and raccoons. |
| `source/stories/marcus-t-slab-35qt.md` | Marcus T.'s quote about the Slab 35QT still having ice on day six. |
| `source/stories/origin.md` | The founding story, including a 2019 start in a Missoula garage, the first packs and how they were tested. |
| `source/stories/priya-n-basecamp-45l.md` | Priya N.'s quote about carrying 40 pounds of climbing gear for a week and coming back with a scuffed pack base. |
| `source/stories/tagline-retired.md` | The old tagline, why it made Yowie sound like a discount brand and the line that replaced it. |
