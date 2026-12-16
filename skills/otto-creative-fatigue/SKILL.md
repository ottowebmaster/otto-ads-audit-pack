---
name: otto-creative-fatigue
description: Marks active Meta ads urgent, warning or fine from frequency and click-rate trend. Read-only. Does not generate a new image. Use when "creative fatigue", "ads dying", "refresh creatives", "frequency too high".
license: MIT
---

# Creative fatigue

Read `contract.md` in this folder first.

Meta-first. Google RSA “fatigue” is asset-level and weaker — only comment if they have asset performance rows.

## Pull

Active ads, last 21 days if possible, else 14. Need CTR over time and frequency.  
`meta_list_ads`, `meta_campaign_insights` / ad-level insights when the tool returns them.

If frequency is missing, you may still flag CTR decay, but confidence drops to MEDIUM and you must say frequency was not observed.

## Labels

| Label | Rule (defaults) |
|---|---|
| **Urgent** | Frequency > 3.5 **and** CTR down > 15% vs the ad’s own earlier window, or frequency > 7 |
| **Warning** | Frequency 2.5–3.5 or CTR down 8–15% over ≥ 7 days |
| **Healthy** | Frequency ≤ 2.5 and CTR stable |
| **Too little data** | Spend or days below a useful sample — do not call it a winner or a dead ad |

Do not treat high spend as proof of a winner.

## For each urgent ad

Say whether to: refresh the creative, widen the audience (overlap/exhaustion), or cut it.  
Write the replacement hook as text. This skill does not generate an image.

## Output

```
## Creative fatigue
Window · confidence

| Ad | Freq | CTR trend | CPM trend | Label | Next step |
|---|---|---|---|---|---|

Urgent first. Then warning. Healthy in one line.
```

## Never

- A write, a pause, a budget change or a bid change before the user says yes to that exact change in this chat.
- An invented spend, result, frequency or quality score.
- A 0 to 100 health score.
