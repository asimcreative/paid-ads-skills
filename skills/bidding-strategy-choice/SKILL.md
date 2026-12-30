---
name: bidding-strategy-choice
description: Chooses a bid strategy for search and social campaigns, from manual bids and maximise clicks to target cost per action, target ROAS, cost caps and bid caps, based on conversion volume, tracking quality and value data, and plans safe target changes. Use when someone asks "which bidding strategy should I use", "Google Ads bidding strategy", "maximize conversions vs target CPA", "manual CPC or smart bidding", "what target CPA should I set", "target ROAS too high", "cost cap vs bid cap", or a campaign stopped spending after a bid change.
license: MIT
---

# Choosing a Bidding Strategy (Target CPA, Target ROAS, Manual CPC)

A bid strategy tells the platform what to buy and what it may pay. Automated strategies set a bid for each auction using signals no human can see, which is a real advantage when the conversion data is good and plentiful. When the data is thin or wrong, the same automation can spend fast in the wrong direction. The choice depends less on preference than on three facts about the campaign.

## Three facts to establish

1. **Is conversion tracking reliable?** If not, fix it first (see the conversion-tracking-setup skill). Automated bidding on bad data is worse than manual bidding.
2. **How many primary conversions does the campaign get per week or month?** Platforms publish guidance on the volume their strategies need, and it changes. Read the current help page and compare.
3. **Are conversion values tracked and meaningful?** Value-based strategies need real, varied values (order revenue, or a value per lead type). A fixed value on every conversion gives them nothing to work with.

## The options in plain words

Names differ by platform. The ideas are common.

| Strategy | What it optimises | Fits when |
| --- | --- | --- |
| Manual bids | You set the most you pay per click | Very new campaigns with no data, tight control needs, or tracking not yet trusted |
| Maximise clicks | Most clicks within budget, optional cap per click | Building traffic to collect first data; watch quality closely |
| Maximise conversions | Most conversions within budget | Tracking works, the budget is the real limit, no strict cost target yet |
| Target cost per action | Conversions near a set average cost | Steady conversion volume and a known target from the budget plan |
| Maximise conversion value | Most value within budget | Values tracked, budget is the limit |
| Target ROAS | Value near a set return on spend | Steady volume of conversions with real values |
| Lowest cost or highest volume (social) | Most results for the budget | Default starting point on many social platforms |
| Cost cap (social) | Keeps average cost per result near a cap | A firm cost limit, accepting less delivery |
| Bid cap (social) | Limits the bid in each auction | Advanced control; often limits spend sharply |

## A sensible path for a new campaign

This is a common progression, not a rule:

1. Start with maximise conversions (or lowest cost on social) once tracking is tested, or manual bids if it is not.
2. Let it run for a learning period without large edits. Platforms describe a learning phase after changes; check its current description.
3. Once results are stable and volume meets the platform's guidance, consider adding a target based on the actual cost the campaign has achieved, not the cost the owner wishes for.
4. Move toward value-based bidding when values are tracked and meaningful.

## Setting and changing targets

- Base the first target on recent actual results. If the campaign averaged 60 per conversion, a target of 30 will usually starve delivery: the platform bids down and wins few auctions.
- Move targets in small steps and wait between changes. A common habit is to change by a modest percentage at a time and wait at least a week or a full conversion cycle before judging. The user picks the step; there is no published universal value.
- Do not change target, budget and ads all at once. You will not know which change caused the result.
- Account for conversion delay. If most conversions arrive days after the click, recent days look worse than they will end up. Judge on complete periods.
- Seasonality and sales events change conversion rates quickly. Some platforms let you tell the system about a short expected change in rate; read the current help before using it.

## Signs of a mismatch

| Symptom | Likely cause | First check |
| --- | --- | --- |
| Campaign stopped spending after setting a target | Target too strict | Compare target with last 30 days' actual cost |
| Spend is fine but cost per conversion climbs | Low quality conversions, wrong primary action, or broad matching drift | Conversion action list and search terms |
| Results swing wildly week to week | Too few conversions to learn from | Conversion volume against platform guidance |
| ROAS target met but profit falls | Values include tax or shipping, or ignore margin and returns | What the value field actually contains |

## Before switching

Write down the current strategy, target, budget and last 30 days' results, so the change can be undone and judged. Where the platform offers an experiment or draft feature, test the new strategy on part of the traffic. Changing a bid strategy changes how money is spent, so the agent proposes the change with its reasons and waits for the user's approval before making it.
