---
name: otto-cpa-diagnostics
description: Explains a cost-per-result change between two periods on Meta or Google, and ranks the causes by dollars. Read-only. Use when "why did my cost per result change", "CPA went up", "what changed this week", "diagnose my cost per lead".
license: MIT
---

# CPA diagnostics

Read `contract.md` in this folder first.

## Inputs

- Current period vs prior period (default last 14d vs prior 14d)
- Target CPA if they have one
- Platform (Meta, Google, or both)

## Pull

Same-level metrics both periods: spend, clicks, impressions, conversions, CPA, CPC, CTR, CVR.  
Then the next level down (campaign → ad set / ad group → ad / keyword).

Meta: `meta_ad_account_insights`, `meta_campaign_insights`.  
Google: `google_ads_campaign_performance`, `google_ads_gaql_query`.

If conversion count is tiny, say the move may be noise.

## Attribution math (use this, do not hand-wave)

CPA = spend / conversions. A CPA rise is some mix of:

1. **CPC up** (auction / QS / frequency / overlap)
2. **CVR down** (landing, offer, audience mix, creative)
3. **Mix shift** (budget moved to a worse campaign or query)
4. **New or paused entities** (new broad keyword, killed winner, new creative)
5. **Tracking break** (conversions vanished while clicks did not)

For each driver: estimate **share of the CPA change** from the rows you have. If you cannot allocate, say unknown — do not invent “73%.”

## Output

```
## CPA diagnostic
Period A vs B · conversion definition · confidence

Headline: CPA $X → $Y (Z%)

| Driver | Direction | Approx. share | Entity | Fix |
|---|---|---|---|---|

Top 3 fixes, in order.
What is *not* the cause (if the data rules it out).
```

Hand off: fatigue, overlap, wasted spend, landing (out of scope beyond “CVR dropped — check the page”), conversion tracking.

## Never

- A write, a pause, a budget change or a bid change before the user says yes to that exact change in this chat.
- An invented spend, result, frequency or quality score.
- A 0 to 100 health score.
