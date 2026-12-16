# Ads audit checks

The method behind `SKILL.md`: what to pull, how to read it, the thresholds and the sums. W is the 30 days ending yesterday, both dates included. "F" is the waste floor in section 3.

## 1. Calls

Pass `workspace` on every call, and `adAccountId` or `customerId`.

**Meta**

| Id | Call | Key parameters |
| --- | --- | --- |
| M1 | `meta_ad_account_insights` | W; `fields: ["account_currency","spend","impressions","reach","frequency","inline_link_clicks","actions","action_values","attribution_setting"]` |
| M2 | `meta_ad_account_insights` | W; `breakdowns: ["publisher_platform","platform_position"]`; `fields: ["spend","impressions","inline_link_clicks","actions"]` |
| M3 | `meta_list_campaigns` | `rowLimit: 500` (gives `id, name, effective_status, objective`) |
| M4 | `meta_list_adsets` | `rowLimit: 500`; `fields: ["id","name","campaign_id","effective_status","optimization_goal","promoted_object","daily_budget","lifetime_budget","targeting","insights.time_range({\"since\":\"<W start>\",\"until\":\"<W end>\"}){spend,impressions,frequency,inline_link_clicks,actions}"]` |
| M5 | `meta_list_ads` | `rowLimit: 500`; `fields: ["id","name","adset_id","campaign_id","effective_status","insights.time_range({\"since\":\"<W start>\",\"until\":\"<W end>\"}).time_increment(15){spend,impressions,frequency,inline_link_clicks,actions}"]` |

Reading them:
- Every Meta number is a string: convert before comparing. A field with nothing in it is left out, not zero (`actions`, `conversions`, budgets).
- M1 with `rows: []` means no spend in W. An item with no `insights` key had no delivery in W: skip it.
- M5 gives one `insights.data` row per 15-day block that had delivery. An ad with only one row started (or stopped) inside W: it has no "before" and is skipped by fatigue.
- Link click rate = `inline_link_clicks / impressions`. Don't use `ctr` (it counts every click).
- Budgets: `daily_budget` / `lifetime_budget` are in the minor unit. Divide by 100 (USD, EUR, GBP and most others); don't divide zero-decimal currencies (JPY, KRW and similar). Absent on the ad set means the budget is on the campaign.

**Google** (`google_ads_gaql_query`, SELECT only)

| Id | Query |
| --- | --- |
| G1 | `SELECT customer.currency_code, customer.time_zone, customer.auto_tagging_enabled FROM customer` |
| G2 | `SELECT conversion_action.name, conversion_action.status, conversion_action.type, conversion_action.category, conversion_action.primary_for_goal, conversion_action.include_in_conversions_metric, conversion_action.counting_type FROM conversion_action WHERE conversion_action.status = 'ENABLED'` |
| G3 | `SELECT segments.conversion_action_name, segments.conversion_action_category, metrics.conversions, metrics.all_conversions FROM campaign WHERE segments.date BETWEEN '<W start>' AND '<W end>'` |
| G4 | `SELECT campaign.id, campaign.name, campaign.status, campaign.advertising_channel_type, campaign.bidding_strategy_type, campaign_budget.amount_micros, campaign_budget.total_amount_micros, metrics.cost_micros, metrics.clicks, metrics.impressions, metrics.conversions, metrics.conversions_value FROM campaign WHERE segments.date BETWEEN '<W start>' AND '<W end>' AND metrics.cost_micros > 0` |
| G5 | `SELECT search_term_view.search_term, campaign.name, ad_group.name, metrics.cost_micros, metrics.clicks, metrics.conversions FROM search_term_view WHERE segments.date BETWEEN '<W start>' AND '<W end>' ORDER BY metrics.cost_micros DESC`, `rowLimit: 200` |
| G6 | `SELECT group_placement_view.display_name, group_placement_view.placement_type, campaign.name, metrics.cost_micros, metrics.impressions, metrics.clicks, metrics.conversions FROM group_placement_view WHERE segments.date BETWEEN '<W start>' AND '<W end>' ORDER BY metrics.cost_micros DESC`, `rowLimit: 100` |
| G7 | `SELECT campaign.id, campaign_criterion.keyword.text FROM campaign_criterion WHERE campaign_criterion.negative = TRUE AND campaign_criterion.type = KEYWORD`, `rowLimit: 500` |

Reading them: money is micros (divide by 1,000,000). `costMicros`, `clicks`, `impressions` are strings; `conversions` is a number and can be fractional. `ctr` from `google_ads_campaign_performance` is a fraction (0.012 = 1.2%). G5 runs only if G4 has a `SEARCH` campaign; G6 only if it has `VIDEO` or `DISPLAY`; G7 only if it has `SEARCH`. G3 with no rows means 0 conversions on every action in W.

**GA4** (only if connected): `ga4_traffic_sources` for W. Engaged share of a channel = `engagedSessions / sessions`.

## 2. Tracking gate

**A Meta "result".** Each ad set's result comes from its `optimization_goal`:

| `optimization_goal` | Result `action_type` |
| --- | --- |
| `OFFSITE_CONVERSIONS`, `VALUE` | the `promoted_object.custom_event_type` in lower case: `PURCHASE` → `purchase`, `LEAD` → `lead`, `COMPLETE_REGISTRATION` → `complete_registration`, `SCHEDULE` → `schedule`, `CONTACT` → `contact`, `SUBMIT_APPLICATION` → `submit_application`, `START_TRIAL` → `start_trial`, `SUBSCRIBE` → `subscribe`. If that name isn't in `actions`, use `offsite_conversion.fb_pixel_<same name>` |
| `LEAD_GENERATION`, `QUALITY_LEAD` | `lead` |
| `LANDING_PAGE_VIEWS` | `landing_page_view` |
| `LINK_CLICKS` | `link_click` |
| `THRUPLAY` | `video_view` (rough) |
| anything else | no result: judged on link clicks only |

Meta reports one event under several names (`lead`, `offsite_conversion.fb_pixel_lead`, `onsite_web_lead`, `offsite_lead_add_...`, `omni_...`). Count the one name in the table, never the sum of the aliases. A **conversion** is a result of an ad set whose goal is in the first two rows.

**Meta state**

| State | When |
| --- | --- |
| Not set up | No ad set with a conversion goal spent in W, and M1 `actions` holds none of `purchase, lead, complete_registration, schedule, contact, submit_application, start_trial, subscribe` |
| Doubtful | Any of: (a) conversion-goal ad sets spent 100 or more in W and their result is 0; (b) `landing_page_view / inline_link_clicks` under 50% with 200+ link clicks (the page, or the pixel on it, loads for few clickers); (c) GA4 connected, Paid Social has 200+ sessions, and its engaged share is under a third of the site's other channels combined (the clicks don't behave like people) |
| Trusted | Neither of the above |

Note, not a doubt: if `promoted_object.pixel_id` differs from `meta.resource.selectedPixelIds` in the connection, say "Your ad sets report to a different pixel than the one selected in Otto" in one line.

**Google state**

| State | When |
| --- | --- |
| Not set up | No action in G2 with `includeInConversionsMetric: true` outside the soft categories below |
| Doubtful | Any of: (a) a soft action is counted: `includeInConversionsMetric: true` and category `PAGE_VIEW`, `ENGAGEMENT`, `YOUTUBE_FOLLOW_ON_VIEWS`, or a name with `form_start`, `scroll`, `view`, `click` or `session` (conversions are inflated); (b) two or more counted actions share a category and come from different sources (`WEBPAGE...` and `GOOGLE_ANALYTICS_4...`): one action may be counted twice; (c) 100 or more spent in W and G3 has no rows (nothing fired: either tracking is broken or the ads bring no one who converts; Otto can't tell which); (d) `autoTaggingEnabled: false` |
| Trusted | None of the above |

Wording: say what was seen and what it means for the audit, with the numbers: "3 of your 6 counted Google conversions are a form being started, not sent. Until that's changed, your conversion count is high."

## 3. Wasted spend

**Floor F.** 20 in the account currency. When tracking is Trusted and the platform has 10+ conversions in W, F = the larger of 20 and twice the platform's cost per conversion.

**Meta**
- **Placements** (M2): a `platform_position` row with spend ≥ F and 0 results while the account has results; or, when the account has no trusted results, a row with spend ≥ F whose link click rate is under a third of the account's. Rows named `unknown` are reported but not offered as an exclusion.
- **Ad sets** (M4, Trusted only): spend ≥ F × 2 and 0 results.
- **Ads** (M5, sum of both blocks): spend ≥ F and 0 results (Trusted), or spend ≥ F and 0 link clicks (any state). An ad inside an ad set already flagged is not listed again.

**Google**
- **Search terms** (G5): cost ≥ F and 0 conversions. Trusted: priced as waste, offered as negative keywords. Not Trusted: listed as "check these", not priced, because 0 conversions may be the tracking.
- **Placements** (G6): cost ≥ F with 0 clicks and 0 conversions. For a campaign that bids for views (`TARGET_CPV`, `TARGET_CPM`, `CPV`), add: "they may still have brought views; exclude them if you want visitors."
- **Campaigns** (G4, Trusted only): cost ≥ F × 5 and 0 conversions.

## 4. Tired ads (Meta)

Ads with a row in both 15-day blocks and 1,000+ impressions in each. Compare the later block with the earlier one:

| Label | Later frequency | Link click rate change |
| --- | --- | --- |
| Urgent | 3.0 or more | down 30% or more |
| Warning | 2.0 or more | down 20% or more |
| Healthy | anything else | |

For ad sets that target a custom audience (retargeting), add 1.0 to both frequency cut-offs: they reach a small group on purpose. Under 2 ads qualify: "Too few ads ran through both halves of the month to judge wear."

## 5. Ad sets likely chasing the same people (Meta)

Only ad sets with spend ≥ F in W. A pair is **likely** to overlap when all hold:
- their `geo_locations.countries` (or regions) share at least one place, and their age ranges overlap;
- both are broad (no `custom_audiences`), or they share a `custom_audiences` id;
- neither excludes (`excluded_custom_audiences`) an audience the other targets.

Same `optimization_goal` makes it more likely; say so. Otto can't measure real overlap, so the finding says "likely" and is not priced. Show at most 3 pairs, biggest combined spend first.

## 6. Structure

**Meta**
- **Spread thin:** 4+ ad sets spent in W and the median ad set had under 10 results (Trusted) or under 5 a day of spend. Suggest fewer ad sets so each gets enough to learn from.
- **Missing exclusions:** an ad set with spend, no `custom_audiences` and no `excluded_custom_audiences`, while other ad sets in the account target audiences of past visitors or customers. Suggest excluding those people from it.
- **Mixed goals:** spend in W split across 3+ campaign objectives (M3). A note, not a change.

**Google**
- **No negatives:** a Search campaign spent in W and G7 returned no keyword for it.
- **Paying for views, judged on leads:** campaigns bidding for views took half or more of W's spend while every counted conversion action is a lead or a sale. A note: say what the budget is buying.

## 7. Pricing

Every money figure is an **estimate**, a range, with the sum on the same line. "Per month" means the W total (W is 30 days).

| Finding | Low | High | Sum shown |
| --- | --- | --- | --- |
| Waste (any) | 50% of the spend | 100% of the spend | "$412 spent in 30 days on 9 search terms with 0 conversions: about $206 to $412 a month (estimate)" |
| Tired ad | half the high | later-block spend × 2 × (1 − later rate ÷ earlier rate) | "same spend, 38% fewer clicks: about $45 to $90 a month (estimate)" |
| Overlap, structure, tracking | not priced | | "$640 a month at stake" (the spend involved) |

The low end is half because some of that budget will move to other placements, terms or ads rather than disappear. Never add ranges together, and never present an estimate as a saving that will happen.

## 8. Drafting a change

Each of the three changes is written as: **what** (the exact campaigns, ad sets, ads, terms or placements by name), **the change**, **what to watch** after it (the number and the date to look again).

| Change | Otto tool, if in this session | Otherwise |
| --- | --- | --- |
| Pause an ad / ad set (Meta) | `meta_update_ad` / `meta_update_adset` with `params: {"status": "PAUSED"}` | Steps in Ads Manager |
| Pause a campaign or ad group (Google) | `google_ads_update_campaign` / `google_ads_update_ad_group` with `status: "PAUSED"` | Steps in Google Ads |
| Negative keywords, placement exclusions, audience exclusions, merging ad sets, tracking fixes | none | The ready list (one term or placement per line) and the steps |

Pausing is the only change offered through a tool, and only after the user says yes to that exact change. Budget and bid changes are never proposed as a tool call.
