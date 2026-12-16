# Ads audit: prompt pack

Use these with Otto connected in Claude or ChatGPT.

**How to use it**

1. Open Claude (or ChatGPT) with Otto connected. Not connected yet? Go to ottowebmaster.com/mcp and connect it first; it takes about a minute.
2. Paste prompt 1 first. It names the three changes. The others look at one leak.
3. Every prompt only reads. Nothing in the ad account changes until you approve a paused draft.

For Meta or Google ads. If several accounts are connected, the prompt asks which one first.

## 1. Where my ad budget is leaking
*What you get: three changes, the one worth the most money first.* Skill: `ads-audit-kickoff`

```
Use the ads-audit-kickoff skill. If more than one ad account is connected, ask which one before any numbers. Audit it with Otto. Read only. First say whether conversion tracking can be trusted. If the column is missing, stop there. If it is present but results are zero or too few to judge, say that and still show the spend. Then find spend with no results, ads that people have seen too often, and ad sets bidding on the same people. Finish with three changes ranked by what they might save, each as a paused draft I can approve. If a number isn't available, say so and carry on. Don't change the account. Next step: ask which draft to prepare.
```

## 2. Wasted spend
*What you get: the spend that bought nothing, and the exclusions to consider.* Skill: `otto-wasted-spend`

```
Use the otto-wasted-spend skill. If more than one ad account is connected, ask which one before any numbers. Using Otto, find spend in the last 30 days with no results: Google search terms, Meta ads and placements. List what each one cost and the negative keywords or exclusions I could add. If search terms aren't in the result, say so and use campaigns that spent with no results. If a platform isn't connected, say so and use the one that is. Drafts only. Next step: ask which list to keep.
```

## 3. Are my ads worn out?
*What you get: each active ad marked urgent, warning or fine.* Skill: `otto-creative-fatigue`

```
Use the otto-creative-fatigue skill. If more than one Meta ad account is connected, ask which one before any numbers. Check my Meta ads through Otto for the last 30 days: how often people saw them, whether the click rate fell, and the cost to reach 1,000 people. Mark each active ad urgent, warning or fine, and say which to replace first. If frequency isn't available, say so and use the click rate only. If only the account total has frequency, say so and don't mark each ad. Don't pause anything. End with one next step.
```

## 4. Why did my cost per result change?
*What you get: the causes of a cost change, ranked by dollars.* Skill: `otto-cpa-diagnostics`

```
Use the otto-cpa-diagnostics skill. If more than one ad account is connected, ask which one before any numbers. Compare my cost per result for the last 7 days with the 7 days before, using Otto. Break the change into causes: fewer results, higher costs, a campaign that changed, a new audience or a new ad. Rank the causes by dollars. If there were too few results to judge, say so. Don't change the account. End with one next step.
```

## 5. Ad sets competing with each other
*What you get: which ad sets to merge or exclude.* Skill: `otto-audience-overlap`

```
Use the otto-audience-overlap skill. If more than one Meta ad account is connected, ask which one before any numbers. Using Otto, find ad sets that are likely bidding on the same people. Say which to merge or exclude, and what the overlap suggests I'd stop paying twice. If the account can't show overlap, say so and stop. Don't change the account. End with one next step.
```

## 6. New ads from my winners
*What you get: five new versions of your best ad. Nothing is launched.* Skill: `ads-audit-kickoff`

```
Use the ads-audit-kickoff skill. If more than one ad account is connected, ask which one before any numbers. Find my best ads of the last 60 days through Otto (results against my own median, not an industry number). Write 5 new versions of the top one: same offer, a different hook each time. Say which to try first and why. If there isn't enough spend to call a winner, say so. Drafts only. Next step: ask which version to keep.
```

**Next step to show at the end of the page:** Changing an ad, a budget or an audience through Otto needs Otto Pro, and still waits for your yes. These prompts only read.
