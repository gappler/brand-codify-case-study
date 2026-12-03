---
title: The served brand
description: How to connect to the live Yowie MCP server, what it gives an AI tool, what to ask it, and real answers from it.
version: 1.1
date: 2026-12-02
---

# The served brand

The reviewed Yowie brand ([`reviewed-brand/`](../reviewed-brand/)) is served over MCP (Model Context Protocol), a standard way for AI tools such as Claude or Cursor to ask a server for context. Connect a tool, and it can read the brand's voice, rules, product facts and approved claims, and check a draft against the rules before handing it to you.

The brand is fictional, and it is `agent_reviewed`: two AI agents reviewed it on the case study owner's behalf, not a person.

## Connect

The server is live at:

```
https://yowie-brand-mcp.up.railway.app/mcp
```

It needs no account or key, and it only reads: a connected tool cannot change the brand.

- **Claude Code:** run `claude mcp add --transport http yowie https://yowie-brand-mcp.up.railway.app/mcp`, then start a session.
- **Claude (web or desktop):** Customize, Connectors, Add, Custom, Web. Enter `Yowie` and the address, then choose **No sign in**. On Team and Enterprise plans, an Owner adds it under Organization settings, Connectors.
- **Cursor and other MCP clients:** add a remote server with that address, for example in `mcp.json`:

  ```json
  {"mcpServers": {"yowie": {"url": "https://yowie-brand-mcp.up.railway.app/mcp"}}}
  ```

At startup, the server loads [`reviewed-brand/`](../reviewed-brand/) from this repository's `main` branch. Changes pushed to `main` take effect after the server restarts. It is a demo server and may be taken down later. The pages below show captured answers, so they still work if it is.

## Things to try, once connected

1. "Write a product description for the Slab 35QT for the Yowie website."
2. "Can I call the Slab 35QT bear-proof?"
3. "Check this draft: Bear-proof! The best cooler you'll ever own."
4. "Write an email announcing that the Burrow 0°F is back in stock."
5. "Who decides pricing questions at Yowie?"

Watch which tools the AI calls. A good answer loads the voice and the never-say list, takes facts only from the product and claim tools, runs `check_copy` before it answers, and tells you the brand was reviewed by AI agents, not by a person.

## What the server gives the AI

When a tool connects, the server sends working instructions, followed by a short summary of the brand. This is the instructions part, verbatim:

> This server serves one brand. Steps for any writing or design task:
> 1. Before writing, load get_voice and get_never_say; for visual work, get_identity and get_tokens.
> 2. Load the rules with get_rules, whatever their owner (route_to is who decides, not where a rule applies).
> 3. Take facts, prices, awards and dietary statements only from get_claims or get_products, with filters.
> 4. Use approved passages from get_approved_language, within each block's usage and remix permissions.
> 5. Call get_brand_status; if approval is not human_reviewed, say so in your answer, using its notice.
> 6. Run check_copy before delivering: fix hard violations and resolve hard conditions; soft findings do not block. Confirmed conditions are reviewer assertions, not mechanical checks. A clean check covers never-say and conditional words, recognized formatting rules and visual tokens only.
> 7. get_decision_owner says who decides. Prompts: write-copy, product-copy, design-brief, review-draft.

It also offers 17 tools ([`tools.md`](tools.md)) and four ready-made prompts, which appear as slash commands in Claude Code:

| Prompt | Arguments | What it sets up |
|---|---|---|
| `write-copy` | channel, brief | Copy for one channel: product page, email or social |
| `product-copy` | sku or line | Product copy built from the product's stored facts |
| `design-brief` | brief | A brief that loads the visual identity, design tokens and visual rules |
| `review-draft` | text, channel | Runs `check_copy`, then lists the judgment calls a person still has to make |

The text each prompt returned for one example is in [`examples/prompts.json`](examples/prompts.json). One known flaw: in the `write-copy` prompt, each audience register prints as `None`. The brand stores that guidance in a field the prompt does not read. It is an engine issue, and the full guidance still reaches the AI through `get_voice`.

## The pages here

- [`with-and-without.md`](with-and-without.md): the same request with and without the brand.
- [`check-copy.md`](check-copy.md): a bad draft, what the check catches, and how two changed decisions change the answer.
- [`traceability.md`](traceability.md): one served claim traced back to the page it came from.
- [`tools.md`](tools.md): every tool, with a real answer.
- [`examples/`](examples/): the full answers.
