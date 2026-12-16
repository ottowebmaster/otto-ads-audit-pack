---
name: otto-conversion-tracking
description: Checks whether Meta or Google conversion tracking can be trusted before any cost-per-result judgement. Read-only. Use when "is my pixel working", "conversion tracking", "tracking broken", "can I trust my cost per result".
license: MIT
---

# Conversion tracking check

Read `contract.md` in this folder first.

If tracking is unknown, every other audit is provisional. Say that.

## Meta

Otto MCP today does not expose Events Manager / EMQ as a first-class tool. You may infer **only** from:

- Whether conversions appear on `meta_ad_account_insights` while clicks exist
- What the user tells you about Pixel / CAPI
- A connected pixel tool, query only, if one is in this chat

Never invent an EMQ number. Never assume iOS loss %.

Checklist (pass / fail / unknown):

- Conversions recorded in the window
- Conversion name matches the goal they stated (lead vs purchase)
- They confirm Pixel + CAPI (unknown if they do not)
- Duplicate browser+server risk — unknown unless they have Events Manager evidence

## Google

Use `google_ads_gaql_query` / campaign performance:

- Primary conversion action exists and is the one they optimize to
- Conversions vs all-conversions mismatch called out
- Recently changed conversion actions (ask — API may not show history)

## Output

```
## Tracking
Platform · confidence

| Check | Result | Evidence |
|---|---|---|

Safe to use CPA for decisions? YES / NO / PROVISIONAL
```

If NO, stop scale recommendations.

## Never

- A write, a pause, a budget change or a bid change before the user says yes to that exact change in this chat.
- An invented spend, result, frequency or quality score.
- A 0 to 100 health score.
