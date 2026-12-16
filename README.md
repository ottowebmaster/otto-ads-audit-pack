<p align="center">
  <img src="assets/banner.png" alt="Otto ads audit pack: find where the budget leaks, without changing the account" width="100%">
</p>

<h3 align="center">Three ad changes worth the most money, as drafts you approve.<br><sub>Free: the prompts and skills are MIT licensed, and connecting Otto costs nothing.<br>Built and tested on Claude. The prompts also work in ChatGPT with Otto connected.</sub></h3>

<p align="center">
  <a href="https://ottowebmaster.com/mcp"><img src="https://img.shields.io/badge/Connect%20Otto%20to%20Claude-1E9CF3?style=for-the-badge" alt="Connect Otto to Claude"></a>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-0b0b0b" alt="MIT license"></a>
  <img src="https://img.shields.io/badge/skills-9-0b0b0b" alt="9 skills">
  <img src="https://img.shields.io/badge/prompts-6-0b0b0b" alt="6 prompts">
  <img src="https://img.shields.io/badge/version-0.1.10-0b0b0b" alt="version 0.1.10">
</p>

---

**TL;DR**

- **What:** 6 prompts and 9 skills that find where an ad budget leaks, and stop at three paused drafts.
- **Why it's different:** Tracking is checked before any cost per result. If the purchases aren't being recorded, the audit says so and doesn't rank the rest.
- **What you get:** The spend that bought nothing, the ads people have seen too often, and draft exclusions. The account itself is unchanged.
- **Start:** Connect the ad account, then paste prompt 1 in [PROMPTS.md](PROMPTS.md).
- **Cost:** free. The prompts and skills are MIT licensed, and connecting Otto to Claude or ChatGPT costs nothing. The few steps that need Otto Pro are named under [Good to know](#good-to-know).

## See it

Ask where the budget is leaking.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/result-dark.webp">
  <img src="assets/result-light.webp" alt="Demo ads audit for Arjun's tea shop: purchases not recorded, 840 dollars of search terms with no sales, and one ad seen too often">
</picture>

The three changes come back as paused drafts.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/next-dark.webp">
  <img src="assets/next-light.webp" alt="Demo next steps for Arjun's ads: fix tracking first, draft negative keywords, and wait for a yes before anything changes">
</picture>

The business in these pictures is invented. The numbers are demo data, not a customer.

## Quick start

1. [Connect Otto](https://ottowebmaster.com/mcp). It takes about a minute.
2. Paste the first prompt. You don't need the skills installed for that.
3. Say the next thing when you want it:

1. *"where my ad budget is leaking"*
2. *"wasted spend"*
3. *"why did my cost per result change"*

## Install the skills

**Claude Code**

```
/plugin marketplace add ottowebmaster/otto-ads-audit-pack
/plugin install otto-ads-audit-pack@otto-ads-audit-pack
```

**Claude.ai or the Claude desktop app:** download the skill zips from the [latest release](https://github.com/ottowebmaster/otto-ads-audit-pack/releases/latest), then go to Settings → Capabilities → Skills → Upload, one zip per skill.

## The skills

| Skill | What it does | Ask Claude |
| --- | --- | --- |
| `ads-audit-kickoff` | A first audit of a small business's Meta and Google ad accounts through the Otto MCP. Checks whether conversion tracking can be trusted before judging anything, then finds spend that brought nothing, tired ads, ad sets likely chasing the same people and structure problems, and ranks the three changes worth the most money per month with the working shown. Read-only; each change is a draft that waits for a yes. | *"audit my ads"* |

## Also in the box

| Skill | What it does | Ask Claude |
| --- | --- | --- |
| `otto-meta-ads-audit` | Audits one Meta ad account through Otto: tracking, wasted spend, overlap, fatigue and structure, then ranks the fixes. Read-only until a paused change is approved. | *"audit my Meta ads"* |
| `otto-google-ads-audit` | Audits one Google Ads account through Otto: wasted search terms, quality score, structure, bidding and conversion actions. Read-only until a paused change is approved. | *"audit my Google Ads"* |
| `otto-wasted-spend` | Finds spend with no conversions on Google search terms and Meta ads or placements, and drafts the exclusions. Read-only until the user approves a list. | *"wasted spend"* |
| `otto-creative-fatigue` | Marks active Meta ads urgent, warning or fine from frequency and click-rate trend. Read-only. Does not generate a new image. | *"creative fatigue"* |
| `otto-audience-overlap` | Finds Meta ad sets that are likely bidding on the same people, and says which to merge or exclude. The overlap is an estimate. Read-only. | *"audience overlap"* |
| `otto-account-structure` | Reviews Meta or Google campaign structure: mixed objectives, too many ad sets, missing exclusions, Search mixed with Display. Read-only. | *"account structure"* |
| `otto-conversion-tracking` | Checks whether Meta or Google conversion tracking can be trusted before any cost-per-result judgement. Read-only. | *"is my pixel working"* |
| `otto-cpa-diagnostics` | Explains a cost-per-result change between two periods on Meta or Google, and ranks the causes by dollars. Read-only. | *"why did my cost per result change"* |



## The prompts

6 prompts. The full text is in [PROMPTS.md](PROMPTS.md). Paste the first one before the rest.

| Prompt | What you get |
| --- | --- |
| 1. Where my ad budget is leaking | three changes, the one worth the most money first. |
| 2. Wasted spend | the spend that bought nothing, and the exclusions to consider. |
| 3. Are my ads worn out? | each active ad marked urgent, warning or fine. |
| 4. Why did my cost per result change? | the causes of a cost change, ranked by dollars. |
| 5. Ad sets competing with each other | which ad sets to merge or exclude. |
| 6. New ads from my winners | five new versions of your best ad. Nothing is launched. |

### More examples

Prompt 2 lists the search terms that spent money and sold nothing. The total is labelled as an estimate, and nothing is added to the account (`otto-wasted-spend`).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/waste-dark.webp">
  <img src="assets/waste-light.webp" alt="Demo wasted-spend table for Arjun's tea shop: 840 dollars over 30 days across three search terms, labelled as an estimate, nothing added">
</picture>

Demo data again: Arjun's shop is invented.

## Good to know

- **Read-only by default.** A post, a reply, a schedule or an ad change is shown first and waits for a yes.
- **What needs Otto Pro:** Changing an ad, a budget or an audience through Otto needs Otto Pro, and still waits for your yes.
- **Your numbers.** Comparisons use your own posts and your own recent weeks. A thin account is described as thin.
- **Visuals are made in code** from your photos and posts. No generated faces.

## FAQ

<details>
<summary><b>Do I need an Otto account?</b></summary>

Yes. The audit reads the Meta or Google ad account you connected. It does not tell you whether to invest more. Connecting Otto and reading your accounts is free on every plan.
</details>

<details>
<summary><b>Will it change a campaign?</b></summary>

No. Changing an ad, a budget or an audience through Otto needs Pro, and still waits for your yes. These prompts only read.
</details>

<details>
<summary><b>I have two ad accounts.</b></summary>

The prompt asks which one before any numbers.
</details>

<details>
<summary><b>What if there isn't enough spend to judge?</b></summary>

It says the account is too small to call a winner, and it doesn't borrow a benchmark from another shop.
</details>

<details>
<summary><b>What does the ads audit check?</b></summary>

Tracking first, then spend with no results, ads people have seen too often, ad sets likely chasing the same people, and account structure. It ends with three changes ranked by what they might save. Savings are estimates, with the working shown.
</details>

<details>
<summary><b>Does it work with Meta and Google Ads?</b></summary>

Yes, either or both. If only one is connected, it audits that one and gives you the link for the other.
</details>

<details>
<summary><b>Why does it check tracking first?</b></summary>

Every other number depends on it. If results aren't being recorded, it says so before anything else, still shows the spend, and judges on clicks instead of results.
</details>

<details>
<summary><b>What can Otto see in my ad account?</b></summary>

Only the ad accounts you connected and selected: the last 30 days of spend, results, campaigns, ad sets, ads and, for Google Search, search terms. The audit changes nothing.
</details>

<details>
<summary><b>Is the Ads audit pack free?</b></summary>

Yes. The prompts and skills are free and MIT licensed, and connecting Otto and reading your accounts is free on every plan. Posting, scheduling, comment auto-replies, the Otto app, and changing an ad, a budget or an audience through Otto are Otto Pro.
</details>

<details>
<summary><b>Is there a limit on Otto's free plan?</b></summary>

Yes. Without a paid Otto plan, Otto answers up to 25 data reads per workspace in any 24 hours. Checking what's connected doesn't count, and one prompt can use several reads. When they're used up, Otto says so, and reads come back as the 24 hours pass. Paid Otto plans raise or remove the limit.
</details>

<details>
<summary><b>Which Claude plan do I need?</b></summary>

Any plan, including Free. Claude lets Free, Pro, Max, Team and Enterprise accounts upload skills and add a custom connector such as Otto. Skills need code execution switched on in Claude's settings. The Free plan allows one custom connector, and Otto can be that one. On Team and Enterprise, an owner adds the connector for the organization first.
</details>

<details>
<summary><b>Does it work in ChatGPT, and do I need Claude Code?</b></summary>

The prompts work in Claude or ChatGPT with Otto connected, with nothing to install. The skills are for Claude, and you don't need Claude Code: in claude.ai or the desktop app, download the skill zips from the latest release and upload each one in Settings, Capabilities, Skills. In Claude Code, the two install commands above add the whole pack.
</details>

## License

MIT. Made by [Otto Webmaster](https://ottowebmaster.com). More packs and skills: every public Otto repo is at [github.com/ottowebmaster](https://github.com/ottowebmaster).
