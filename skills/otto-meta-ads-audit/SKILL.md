---
name: otto-meta-ads-audit
description: Audits one Meta ad account through Otto: tracking, wasted spend, overlap, fatigue and structure, then ranks the fixes. Read-only until a paused change is approved. Use when "audit my Meta ads", "Facebook account health", "why is my Instagram cost per result high", "review my ad account".
license: MIT
---

# Meta ads audit

Read `contract.md` in this folder first.

Orchestrator. Pull live data, then call sibling diagnostics instead of restating them.

## Window

Last 30 days primary, last 7 vs prior 7 for trends. Ask if they need a different window. Need ≥ 14 days for HIGH confidence on fatigue.

## Pull

`otto_health` → `otto_list_connections` → `meta_list_campaigns` → `meta_list_adsets` → `meta_list_ads` → `meta_ad_account_insights` + `meta_campaign_insights` (30d and 7d).

If frequency / placement / age breakdowns are missing, say so (MEDIUM). Do not invent frequency.

## Run in order

1. `otto-conversion-tracking` — if pixel/CAPI unknown, every CPA claim is provisional
2. `otto-wasted-spend` — zero-conversion ads / placements
3. `otto-audience-overlap`
4. `otto-creative-fatigue`
5. `otto-account-structure` (Meta slice)
6. `otto-cpa-diagnostics` if they asked “why did CPA move” or 7d CPA is > 15% vs prior 7d

## Controls (pass / fail / unknown)

| Control | Pass |
|---|---|
| Campaigns have a named objective and one job | No prospecting+RTG mixed in one set |
| Prospecting excludes converters | Exclusion present or unknown |
| Frequency on active ads | No ad > 3.5 with spend |
| Creative diversity | ≥ 2 concepts if ≥ 4 ads |
| Tracking | Pixel mentioned / CAPI unknown flagged, not assumed healthy |
| Learning / fragmentation | Not 12 ad sets at $5/day |

## Output

```
## Meta ads audit

Window · account · spend in window · confidence

### Controls
| Control | Result | Evidence |
|---|---|---|

### Money
- Waste (from wasted-spend)
- CPA move (from cpa-diagnostics) if run

### Ranked fixes
1. Action · why · expected effect · effort · needs write? (yes/no)

### Do not do
- Changes that would reset learning without evidence

### Unknowns
```

No 0–100 health grade. Optional paused change list only if they ask to apply — still one approval per write.

## Never

- A write, a pause, a budget change or a bid change before the user says yes to that exact change in this chat.
- An invented spend, result, frequency or quality score.
- A 0 to 100 health score.
