---
name: otto-account-structure
description: Reviews Meta or Google campaign structure: mixed objectives, too many ad sets, missing exclusions, Search mixed with Display. Read-only. Use when "account structure", "too many campaigns", "clean up my ads", "take over this account".
license: MIT
---

# Account structure review

Read `contract.md` in this folder first.

First-login / takeover skill. Read-only.

## Pull

Full campaign, ad set and ad group lists, plus 30 days of spend. Meta: `meta_list_campaigns`, `meta_list_adsets`, `meta_list_ads`, `meta_ad_account_insights`. Google: `google_ads_list_campaigns`, `google_ads_list_ad_groups`, `google_ads_campaign_performance`.

## Meta flags

- Prospecting and retargeting sharing one ad set
- > 4 prospecting ad sets in one test campaign without volume
- Many $5/day sets still in learning
- No converter exclusions on cold
- Duplicate campaigns with the same offer and geo
- Naming that hides objective / geo / date

## Google flags

- Search + Display in one campaign
- Brand and non-brand mixed in one ad group
- 20+ unthemed keywords in an ad group
- Duplicate keyword across ad groups (cannibalization — flag, do not invent a full negative plan without terms)
- Budget on a zombie campaign with no conversions and no test hypothesis

## Output

```
## Structure
Platform · confidence

### Keep
### Merge / pause
### Rebuild (only if they asked for a new plan)

Suggested naming:
[OBJ] [FUNNEL] [GEO] [OFFER] [YYYYMM]
```

If they want the rebuild, hand to the matching build skill. Do not silently create a parallel account.

## Never

- A write, a pause, a budget change or a bid change before the user says yes to that exact change in this chat.
- An invented spend, result, frequency or quality score.
- A 0 to 100 health score.
