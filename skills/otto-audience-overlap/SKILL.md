---
name: otto-audience-overlap
description: Finds Meta ad sets that are likely bidding on the same people, and says which to merge or exclude. The overlap is an estimate. Read-only. Use when "audience overlap", "ad sets competing", "consolidate ad sets", "paying twice".
license: MIT
---

# Audience overlap

Read `contract.md` in this folder first.

Meta only. Otto MCP does not expose the official Audience Overlap percentage. Estimate from **targeting description + delivery signature**. Label the overlap **estimated**, never exact.

## Pull

`meta_list_adsets`, `meta_get_adset` (geo, age, custom/LAL/interests if returned), insights (spend, CPM, frequency, conversions) last 30d.

## Cluster rules

Treat as one cluster when **two or more** of these match:

- Same geo + overlapping age
- Lookalikes off the same seed
- Interest stacks in the same category
- No exclusions between them
- Both prospecting (not one RTG vs one cold)

Delivery signature that supports real collision: both spending, CPM higher than a non-overlapping sibling, frequency rising on both.

## Bands (estimated)

- Low — different geo or RTG vs cold with exclusions → leave
- Medium — similar interests, CPM not worse → monitor
- High — same seed/geo, both spending, CPM/frequency worse → consolidate or add exclusions

## Output

```
## Audience overlap (estimated)
Confidence

| Cluster | Ad sets | Why they collide | CPM / freq note | Action |
|---|---|---|---|---|

Actions: consolidate into one ad set · add exclusions · leave alone
```

Do not recommend six new interest ad sets as the fix.

## Never

- A write, a pause, a budget change or a bid change before the user says yes to that exact change in this chat.
- An invented spend, result, frequency or quality score.
- A 0 to 100 health score.
