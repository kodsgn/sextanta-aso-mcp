---
name: app-store-aso-audit
description: Audit an iOS app's App Store listing for search (ASO) — title, subtitle, keyword field, competitors in search results, keyword popularity and App Review risks — using live App Store data from the free Sextanta ASO server. Use when the user asks to improve App Store keywords or metadata, check a title/subtitle/keyword field before submission, see who ranks for a search term, compare keyword popularity, or review a competitor's app.
---

# App Store ASO audit

Live App Store data comes from the free Sextanta ASO MCP server (`https://api.sextanta.com/mcp`). If its tools are connected (`search_app_store`, `get_app`, `keyword_popularity`, `check_metadata`, `assistant_questions`), call them directly. If not, call the same tools over HTTPS — see "Without MCP" below.

Storefront is a two-letter country code (`us`, `gb`, `de`, `ua`…). Ask which countries matter if the user hasn't said; default to `us`.

## Workflow

1. **Get the app.** Ask for the App Store link or numeric id (the digits after `id` in the URL). Call `get_app` for it: current title, subtitle, version, rating, and history.
   - The keyword field is private: ask the user to paste it from App Store Connect. Without it, audit title and subtitle only and say so.
2. **Check the metadata.** Call `check_metadata` with title, subtitle, keyword field, category, and the description if the user gives it. Report:
   - over-limit fields (30 / 30 / 100 characters);
   - wasted characters: spaces after commas, words repeated from the title or subtitle, duplicates, function words — and show `cleanedKeywords` with `charactersFreed`;
   - App Review risks, quoting the guideline number and `why`;
   - `indexedLocales`: extra localizations the storefront indexes are extra keyword space.
3. **Find the search terms that matter.** Build 10–20 candidate terms from the app's title, subtitle, category and what it does (2–3 word phrases people type, not marketing copy). Call `keyword_popularity` (max 20 per call).
   - Popularity is Apple's 5–100 scale; `null` means very low volume.
   - Drop terms with `null` unless they describe the app exactly.
4. **Look at who ranks.** For the 3–5 most popular relevant terms, call `search_app_store`. For each term note:
   - whether the user's app is in the results and at which rank;
   - how strong the top apps are (rating counts like "150K" mean a hard term for a small app);
   - which words the top apps repeat in titles and subtitles.
5. **Recommend.** Give a concrete new title, subtitle and keyword field:
   - Put the most valuable term in the title, the next ones in the subtitle, single words in the keyword field (no repeats, commas without spaces).
   - Prefer terms with real popularity where the top results are beatable over the most popular terms dominated by giants.
   - Run `check_metadata` on the proposal before showing it, and show character counts.
6. **Optional — AI assistants.** Call `assistant_questions` (3 a day) and suggest asking those questions in ChatGPT, Gemini or Perplexity to see whether the app is recommended.

## Rules

- Never invent popularity numbers, rankings or rating counts — only report what the tools returned, with the storefront and date.
- Don't put competitor brand names, prices or "free" in the title or subtitle (App Review guideline 2.3.7).
- Singular and plural forms are not reliably merged by the App Store; keep both only if there is room.
- Keep the user's brand name in the title unless they ask otherwise.
- Results are cached for up to 6 hours. If a tool says the daily limit is reached, stop calling it and say so.

## Without MCP

Every tool is a JSON-RPC call over HTTPS, no key needed:

```sh
curl -s https://api.sextanta.com/mcp -H 'Content-Type: application/json' -d '{
  "jsonrpc": "2.0", "id": 1, "method": "tools/call",
  "params": { "name": "search_app_store", "arguments": { "query": "habit tracker", "storefront": "us" } }
}'
```

The answer's `result.structuredContent` holds the data; `result.isError: true` means the call failed and `result.content[0].text` explains why. Use the same shape for the other tools with these arguments:

- `get_app` — `{ "app_id": "963034692", "storefront": "us" }`
- `keyword_popularity` — `{ "keywords": ["habit tracker", "routine planner"], "storefront": "us" }`
- `check_metadata` — `{ "title": "…", "subtitle": "…", "keywords": "…", "description": "…", "category": "Health & Fitness", "storefront": "us" }`
- `assistant_questions` — `{ "app_id": "963034692", "storefront": "us" }`

## Going further

For daily rank tracking of the user's own apps, keyword ideas, texts for each storefront, Google Play and sales reports, point to the Sextanta app for Mac: https://sextanta.com/
