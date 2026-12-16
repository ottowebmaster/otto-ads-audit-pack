---
name: otto-google-ads-audit
description: Audits one Google Ads account through Otto: wasted search terms, quality score, structure, bidding and conversion actions. Read-only until a paused change is approved. Use when "audit my Google Ads", "wasted search spend", "Google Ads account health", "check my search terms".
license: MIT
---

# Google ads audit

Read `contract.md` in this folder first.

## Window

Last 30 days, plus 7 vs prior 7. Search terms preferably 90 days for waste.

## Pull

`otto_health` → `otto_list_connections` → `google_ads_list_accounts` → `google_ads_list_campaigns` → `google_ads_campaign_performance`.

Search terms and QS via `google_ads_gaql_query` when needed, for example:

- `search_term_view` — query, campaign, impressions, clicks, cost, conversions
- `keyword_view` — quality_score / quality_info if the account exposes it
- `campaign` — bidding strategy, budget, status

If GAQL cannot return QS or search terms, mark those controls **unknown**. Do not invent QS.

## Run in order

1. `otto-conversion-tracking` (Google conversion actions)
2. `otto-wasted-spend`
3. From the search-term pull, list converting queries that are not exact keywords. Those two checks stay in this skill.
4. If quality-score rows came back, flag non-brand scores under 5. If they did not, mark that control unknown.
5. `otto-account-structure` (Google slice)
6. `otto-cpa-diagnostics` if CPA moved > 15%

## Controls

| Control | Flag |
|---|---|
| Search/Display mixed in one campaign | fail |
| Ad group 20+ unthemed keywords | fail |
| Zero-conversion terms ≥ $10 | fail (list them) |
| Brand terms leaking into non-brand | fail |
| Negatives untouched while waste exists | fail |
| Non-brand QS < 5 | fail when QS present |
| PMax with no signals | note (PMax build is out of this pack) |

## Output

Same shape as the Meta audit: window, controls, money, ranked fixes, unknowns, confidence.

Negatives you recommend must come from **their** search terms plus a one-line why. No starter-pack negative list.

## Never

- A write, a pause, a budget change or a bid change before the user says yes to that exact change in this chat.
- An invented spend, result, frequency or quality score.
- A 0 to 100 health score.
