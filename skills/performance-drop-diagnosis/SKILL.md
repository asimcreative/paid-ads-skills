---
name: performance-drop-diagnosis
description: Diagnoses a sudden drop in ad results or jump in cost by first checking whether the drop is real, then reading the change history, splitting the numbers into impressions, click-through, cost per click, conversion rate and order value, and segmenting until the cause is found. Use when someone says "my ads stopped working", "CPA doubled overnight", "conversions dropped", "ROAS crashed", "spend suddenly stopped", or "leads dried up this week".
license: MIT
---

# Diagnose a Sudden Drop in Ad Performance

When results fall, the urge is to change things fast. That is usually the wrong move: changes made in a panic add new variables, reset learning, and hide the cause. This skill diagnoses first. Most drops have one main cause, and a methodical split of the numbers finds it within an hour.

## Step 0: is the drop real?

Rule out measurement problems before touching anything in the campaigns.

- **Tracking.** Do backend orders or CRM leads show the same drop? If sales are steady and only platform conversions fell, the tag, the server events, consent settings or the checkout flow changed. Check the tag manager history and recent site releases.
- **Conversion delay.** Are the "bad" days the most recent ones? Conversions arrive after clicks, so recent days always look worse. Compare like with like, such as the same day count after the click.
- **Reporting settings.** Time zone, attribution setting, date range, conversion columns. A changed column setting can make a campaign look broken.
- **Data delays.** Platforms sometimes report late. Check the platform's status page or notifications.

If the drop is in tracking only, the fix is tracking. Leave the campaigns alone, and tell the user that automated bidding may react to missing conversions, so the fix is urgent.

## Step 1: when did it start, and what changed then?

Find the first day of the drop on a daily chart. Then list everything that changed around that date:

- The ad account change history: budgets, bids, targets, keywords, audiences, ads, settings. Include automatic changes made by applied recommendations.
- The site: releases, price changes, stock outages, checkout changes, page speed, downtime.
- The offer: an ended sale, a new competitor price, shipping cost changes.
- The outside world: season, holidays, weather, news, a competitor's launch, a platform update announced in its help or news pages.

A drop that starts on the day of a change is very likely caused by that change. Confirm with the next steps before reversing it.

## Step 2: split the result into its parts

Every result is a chain. Find the link that broke.

```text
conversions   = impressions x CTR x conversion rate
cost          = clicks x CPC
cost per sale = CPC / conversion rate
revenue       = conversions x average order value
```

Compare each part for the bad period and a normal period of the same length.

| What moved | Typical causes |
| --- | --- |
| Impressions down | Budget limited, bids or targets too strict, ads disapproved, keyword or audience paused, lower search demand, feed problems |
| CTR down | Weaker ad position, creative fatigue, a competitor's better offer, ads showing for less relevant searches or people |
| CPC up | More competition in the auction, lower ad quality or relevance, bidding strategy changed, raised target |
| Conversion rate down | Landing page or checkout broken or slower, offer changed, stock or price issue, traffic quality fell (new placements, broad match drift) |
| Order value down | Product mix shifted, discount running, best seller out of stock |

## Step 3: segment until the cause stands out

Split the broken metric by each of these and look for the segment that carries most of the change:

- campaign, then ad group or ad set
- device
- location
- network or placement
- search term or audience
- ad or creative
- landing page
- hour and day of week

A drop concentrated in one place points to a cause in that place: mobile only suggests a mobile page or checkout problem; one placement suggests low-quality inventory; one product suggests a stock or feed issue. A drop spread evenly across everything points to something account-wide or outside: tracking, the site, the offer, the season.

For search, auction insights can show whether a new competitor appeared or an existing one became more aggressive at the same time.

## Step 4: write the diagnosis

```text
What dropped: <metric>, from <x> to <y>, starting <date>
Real or measurement: <real / tracking / delay>, evidence
Broken link in the chain: <impressions / CTR / CPC / conversion rate / order value>
Where: <segment that carries most of the change>
Most likely cause: <cause>, evidence
Other possible causes, not ruled out: ...
Recommended action: <one change>, expected effect, how to tell if it worked
What not to do: <changes that would muddle the picture>
```

Recommend one main action at a time where possible, so its effect can be seen. If the cause is outside the ads (stock, site, competitor price), say that clearly: more ad changes will not fix it.

## Acting on it

Pausing campaigns, reverting changes, moving budgets and editing bids all change spending. The agent presents the diagnosis and the proposed action and acts only after the user approves. The one urgent case is a broken checkout or form while ads keep spending: tell the user at once and suggest they pause the affected campaigns themselves or approve the pause.
