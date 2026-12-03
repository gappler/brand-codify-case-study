---
title: Brand codify case study
description: A fictional brand's material turned into a machine-readable brand, reviewed, and served to AI tools over MCP. Start here.
version: 3.1
date: 2026-12-02
status: complete; the server is live
---

# Brand codify case study

**Yowie Supply Co.** is a fictional outdoor gear company, written for this test. Its brand material (a brand book, a dealer line sheet, web pages and more) was turned by a model into a machine-readable brand. Two AI agents reviewed that brand, and it is served over MCP (Model Context Protocol), a standard way for AI tools such as Claude or Cursor to ask a server for context. The server gives a connected AI tool the brand's facts and rules to write with, and a check it can run on a draft before delivering it.

## See it working

The server is live at `https://yowie-brand-mcp.up.railway.app/mcp`. [How to connect](2-review-and-serve/served-brand/README.md#connect). These two pages show captured answers from it:

1. [The same request, with and without the brand](2-review-and-serve/served-brand/with-and-without.md): a product description written blind, then written with the brand.
2. [A bad draft, checked against the brand rules](2-review-and-serve/served-brand/check-copy.md): what the check catches, and how two review decisions changed its answer.

## How it was made

| Part | What it covers |
|---|---|
| [1. Codify](1-codify/) | The source material, the text the model read, the untouched machine Draft, and how the Draft scored against a hidden answer key. |
| [2. Review and serve](2-review-and-serve/) | Every review decision with its reason, the reviewed and compiled brand, one claim traced back to its source page, and all 17 server tools with real answers. |

## About the brand

The brand is fictional. It has no connection to any real company or product that uses the name Yowie. Every person, company, product, price and promotion in it is invented, and its web address `yowie.example` cannot resolve. Real materials, standards and places (such as Cordura and the IGBC bear-resistance standard) are named for realism only. No product was made or tested, and the certifications and test results in the material are fictional.

## Limits

- The brand was reviewed by AI agents on the case study owner's behalf, not by a person. Every answer the server gives says so.
- `check_copy` checks banned and conditional words, recognized formatting rules and, in HTML or CSS, colors and fonts. It lists the rules it could not check, such as numerals and headline case, and those still need judgment.
- Some slots are empty on purpose, such as the mission and the reading level, because the source material does not state them.
- The prompts, the pipeline code and the review script are not published.

No license is granted. You are welcome to read and inspect everything here.
