---
name: weekly-ads-optimisation
description: Runs a weekly optimisation routine for live search and social campaigns in a fixed order, from tracking and pacing to search terms, bids, creative fatigue and landing pages, with rules for when not to change anything and a change log. Use when someone asks "what should I check in my ads every week", "how to optimise Google Ads", "weekly PPC checklist", "manage my Facebook ads", or wants a repeatable routine for an account they run.
license: MIT
---

# Weekly PPC Optimisation Checklist

Most ad accounts are hurt more by too many changes than by too few. A weekly routine fixes that: the same checks in the same order, a short list of changes with reasons, and a log so next week's review can see what each change did. This skill gives that routine. It assumes tracking is set up and campaigns have been live for at least a couple of weeks.

## Before the review

- Pick the comparison windows: last 7 days against the 7 before, and last 28 or 30 days against the period before that. Small accounts need the longer window; weekly numbers will be noise.
- Leave out the most recent days when judging conversions, if conversions usually arrive days after the click.
- Open last week's change log. The first job is to see what last week's changes did.
- Have the targets to hand: target cost per result or ROAS, monthly budget, and any business events this week (sale, stock shortage, holiday, site work).

## The routine, in order

The order matters. Each step can make the next one pointless.

**1. Is the data real?** Compare conversions with backend orders or leads for the week. A sudden drop to zero or a sudden doubling usually means tracking broke, not that the ads changed. Stop here and fix tracking if it did.

**2. Pacing.** Spend to date against the plan for the month. Look for campaigns limited by budget that meet target (candidates for more money) and campaigns spending fully while missing target.

**3. Results against target.** For each campaign: spend, conversions, cost per result or ROAS, compared with target and with last period. Sort by spend. Spend most of the review time on the biggest rows.

**4. Last week's changes.** For each logged change, did the metric it was meant to move move? Keep, reverse or wait, and write which.

**5. Search terms (search campaigns).** Review new terms since last week, sorted by cost. Add clear negatives (see the negative-keyword-mining skill). Note good terms to add as keywords.

**6. Bids and targets.** Only for campaigns with enough conversions to judge. Small, single changes. A campaign that changed strategy or target recently should usually be left alone.

**7. Ads and creative.** For social, look at frequency and cost per result per ad over time. Rising frequency with falling click-through rate is fatigue. For search, check which assets are rated low over a long period and replace them with a new idea, not a rewording.

**8. Landing pages.** Check that the top pages load, the form or checkout works, prices and offers match the ads. A broken form can waste a whole week of spend.

**9. Policy and account health.** Disapproved ads, limited assets, billing warnings, feed errors for shopping campaigns.

## When to leave things alone

- The campaign is in a learning period after a strategy, budget or targeting change. Read how the platform describes its learning phase and do not stack changes on top.
- The numbers moved but the sample is small. A rough test: if the change in conversions this week is within what you would expect from normal week-to-week swing, it is not a signal. For counts, a rough noise band is about two times the square root of the usual weekly number: a campaign that usually gets 25 conversions a week can swing by about 10 either way by chance alone. When in doubt, look at 28 days.
- A known event explains it: a holiday, a site outage, a stock problem, a competitor's sale.
- You cannot say what you expect the change to do. If the reason is "try something", it belongs in a planned test, not the weekly routine.

## The change log

Keep one row per change. This is what makes next week's step 4 possible.

```text
date | campaign / ad set | change | reason (data) | expected effect | check on | result
<day 1> | Emergency - City A | target cost per call 55 -> 50 | 30d actual 47, budget limited | more calls at same spend | <day 1 + 14> | ...
```

The numbers above are hypothetical and only show the format.

## Output for the user

Each week, give the user a short note:

```text
Week of <date>
Tracking: OK / issue
Spend: <amount> of <plan to date>
Results: <conversions>, <cost per result or ROAS> vs target <x>
Changes proposed:
1. <change> because <data>. Expected: <effect>.
2. ...
No change, on purpose:
- <campaign> is in learning after last week's budget change.
Watch next week:
- ...
```

Every proposed change that touches budgets, bids, targeting, ads or negatives is a change to money being spent. The agent lists them and makes them only after the user approves each one, unless the user has given a written standing rule for a specific kind of change, such as adding obvious job-seeker negatives.
