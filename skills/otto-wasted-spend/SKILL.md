---
name: otto-wasted-spend
description: Finds spend with no conversions on Google search terms and Meta ads or placements, and drafts the exclusions. Read-only until the user approves a list. Use when "wasted spend", "budget leaks", "negative keywords", "placements to exclude".
license: MIT
---

# Wasted spend finder

Read `contract.md` in this folder first.

## Inputs

Last 90 days preferred (30 minimum). Columns: entity, spend, clicks, conversions.

Ignore rows under **$10** spend (noise) unless they ask for a tighter floor.

## Pull

Google: `google_ads_gaql_query` on `search_term_view` (and ads / placements if they asked).  
Meta: ads via `meta_list_ads` + insights; placements only if a breakdown exists.

## Steps

1. Isolate spend > 0 and conversions = 0 (or CPA wildly above their target with no salvageable volume).
2. Drop rows under the spend floor.
3. Group by theme — do not dump 400 lines.
   - Google: wrong intent, geo mismatch, competitor tire-kickers, how-to / jobs / login (only if present), brand leak into non-brand
   - Meta: dead ads, junk placements if present, exhausted audiences
4. Attach **dollars per theme**.
5. Recommend: exact negative vs phrase negative; pause vs exclude.

## Output

```
## Wasted spend
Window · floor · total waste · % of spend · confidence

| Theme | Spend | Entities (count) | Action |
|---|---|---|---|

### Upload-ready negatives (Google)
term — match — why

### Pause / exclude (Meta)
ad or placement — why

### Do not block
terms that convert sometimes or are brand-adjacent
```

No generic “always negate these 50 words.” Apply lists only after they approve, via the Google/Meta update tools they confirm.

## Never

- A write, a pause, a budget change or a bid change before the user says yes to that exact change in this chat.
- An invented spend, result, frequency or quality score.
- A 0 to 100 health score.
