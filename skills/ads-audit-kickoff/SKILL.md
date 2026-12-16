---
name: ads-audit-kickoff
description: A first audit of a small business's Meta and Google ad accounts through the Otto MCP. Checks whether conversion tracking can be trusted before judging anything, then finds spend that brought nothing, tired ads, ad sets likely chasing the same people and structure problems, and ranks the three changes worth the most money per month with the working shown. Read-only; each change is a draft that waits for a yes. Use when someone says "audit my ads", "where is my ad budget leaking", "ads health check", "am I wasting money on Facebook ads", "check my Google Ads", or asks whether their ads are worth what they spend.
license: MIT
---

# Ads audit kickoff

Reads the last 30 days of a Meta ad account and a Google Ads account and answers one question: where is money going that brings nothing back, and what are the three changes worth the most per month? Tracking comes first, because every other check depends on it. The result is a one-screen report with evidence for each finding, the estimate and its sum, and each change drafted for a yes. It reads only.

## Setup

Follow "How every skill talks to the user" in this folder's `otto-rules.md`. In this skill:

1. **Settings.** Read `brand/settings.md` (or memory, or a pasted brand card). An ad account named there counts as the answer to step 4.
2. **Workspace.** `otto_list_workspaces` if available; one: use it; several: ask which, once. Pass it as `workspace` on every call.
3. **Platforms.** `otto_list_connections`. Meta ads is usable when `meta` has ids in `resource.selectedAdAccountIds`; Google Ads when `google_ads` has ids in `resource.selectedCustomerIds`. A platform the user named is the scope; otherwise both usable ones. Neither usable: give `otto_connect_link` for `meta_ads` and `google_ads`, one line each on what the audit checks there, "Come back and say done", and stop. One usable: audit it and say once, with its link, that the other isn't connected.
4. **Several accounts on a platform: ask which, before any number.** Label each one: call `meta_ad_account_insights` once with no `adAccountId`, `fields: ["account_name","account_currency","spend"]`, for the window. An account with a row had spend; an account with no row had none. Name it by `account_name` when that is a real name, else "account ending 1234 (USD)". Google: `google_ads_list_accounts`, "customer ending 4410". Options say only "had spend in the last 30 days" or "no spend in the last 30 days", never amounts; the first with spend goes first. Don't pick by name. Then pass `adAccountId` / `customerId` on **every** call.

Only these tools may run before the answers. Ask nothing else: this skill needs no website, goal or budget from the user.

## Pull

**Window W:** the 30 days ending yesterday, both dates included (Dec 15 run: Nov 15 to Dec 14). Halves for fatigue: days 1-15 and 16-30. Money in the account's currency: Meta spend is in units (strings), Meta budgets in the minor unit (divide by 100, except zero-decimal currencies), Google in micros (divide by 1,000,000). Meta `ctr` is a percent, Google `ctr` a fraction. Exact fields and queries: `checks.md`, section 1.

- **Meta** (`adAccountId`): M1 `meta_ad_account_insights` account totals; M2 the same with `breakdowns: ["publisher_platform","platform_position"]`; M3 `meta_list_campaigns` (objectives); M4 `meta_list_adsets`, `rowLimit` 500, with targeting, promoted object, budgets and an `insights.time_range(W)` field; M5 `meta_list_ads`, `rowLimit` 500, with `insights.time_range(W).time_increment(15)`. M1 with no row means no spend in W: skip M2 to M5.
- **Google** (`customerId`), all through `google_ads_gaql_query` with SELECT only: G1 customer (currency, time zone, auto-tagging); G2 enabled conversion actions; G3 conversions by action in W `FROM campaign`; G4 campaigns with cost in W; G5 search terms, only if a Search campaign spent; G6 placements, only if a Video or Display campaign spent; G7 negative keywords, only if a Search campaign spent.
- **GA4** (only if `ga4` is connected): `ga4_traffic_sources` for W, to compare paid visits with the site's other visits.

Big results (M4, M5 on a large account) may be saved to a file by the client: read the file with code and keep the fields you need; don't ask again with a smaller limit.

**When a call fails** (`ok: false` or an error string): say in one line which part didn't load ("Placement numbers didn't load from Meta") and run the checks that don't need it. GAQL errors carry no detail ("Request contains an invalid argument"): retry once without the last field added, then drop that check. Never fill a gap with a guess.

## Do

The thresholds, result mapping and every formula are in `checks.md`. In order:

1. **Tracking gate** (`checks.md` 2). Each platform gets one state: **Trusted**, **Doubtful** (with the reason) or **Not set up**. Anything but Trusted is finding 1 and is stated before any other finding: "Meta shows 2 leads from $860 of spend, and the ad sets optimise for an event that fired 0 times. Until that's fixed, I'm judging on clicks, not results."
2. **Enough to judge?** Under 100 (account currency) spent in W on a platform: "Too little spend in 30 days to judge ($64)." Report its tracking state and structure facts only, no money ranking. No spend at all: say so, show the tracking setup, and stop for that platform. Under 10 conversions in W, or tracking not Trusted: no cost-per-result judgements; waste is judged on clicks (`checks.md` 3).
3. **Checks** (`checks.md` 3 to 6): wasted spend, tired ads (Meta), ad sets likely chasing the same people (Meta), structure.
4. **Price each finding** (`checks.md` 7): a monthly range with the sum shown, labelled "estimate". A finding Otto can't measure (overlap, structure) is not priced: it shows the spend at stake instead.
5. **Pick three.** Tracking first when not Trusted. Then priced findings by the high end of their range, then unpriced ones by spend at stake. Fewer than three worth doing: show fewer and say so. Ranges can overlap (a placement and an ad in it), so never add them into a total.
6. **Draft each change** (`checks.md` 8): the exact objects and what changes. Pausing an ad, ad set, ad group or campaign maps to an Otto tool; negative keywords and placement exclusions don't, so they come as a ready list with steps. Nothing is called. If the user asks to apply one: check the tool is in this session, show the exact change and wait for an explicit yes. Without the tool, or if the call is refused: "Making changes in your ad accounts through Otto is on Otto Pro. Here is the list and the steps to do it yourself."
7. **Compare with last time.** If `social-data/reports/` holds an earlier `ads-audit-kickoff-*.md` for the same account, add one line per earlier change: done (the item stopped spending) or still open (with its spend since).

## Output

Fill `report.template.md`. Visual by default (an artifact in claude.ai or Claude desktop, an HTML page in Claude Code or Cowork, a canvas in ChatGPT); chat if settings say `output: chat` or the user asks. The first screen is the verdict and the three changes, each with its evidence, what it costs or risks, and what to do. Every number has a source in the pull; write the verdict last.

**Money.** Every dollar figure is an estimate. Show the inputs beside it: spend, results and the window.

**Save.** In a working folder, write the filled report to `social-data/reports/ads-audit-kickoff-<YYYY-MM-DD>.md` and save the chosen accounts in `brand/settings.md` (`meta_ad_account`, `google_ads_customer`). With no folder, end with the short card from the template for the user to keep. Say which in the last line.

**One next step:** "Say *prepare change 1* and I'll draft it for your yes." With tracking not Trusted, the next step is the tracking fix instead.

## Never

- Call a tool that creates, updates, pauses, enables, removes, uploads or changes a budget or bid, unless the user said yes to that exact change in this chat. A GAQL query that isn't a SELECT.
- Show a number that didn't come from a tool result, or call an estimate a result. Promise savings, sales or a return.
- Judge cost per result when tracking isn't Trusted or there are under 10 conversions; compare with industry benchmarks.
- Answer for one account when several are selected, or show a number before the account is chosen.
- Give advice on how much to invest; the audit reports what the account shows and what to check.
