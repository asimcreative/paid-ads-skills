---
name: ad-creative-testing
description: Designs and reads tests of ad copy and creative on search and social platforms, with one clear hypothesis, a fair budget split, a sample size worked out before launch, decision on cost per result rather than clicks, and a written verdict even when the answer is no difference. Use when someone asks "how do I A/B test my ads", "which ad is winning", "is this result significant", "how long should an ad test run", or wants to compare headlines, images, videos or offers.
license: MIT
---

# A/B Testing Ad Creative and Ad Copy

Ad platforms make it easy to run many ads and hard to learn anything from them. Delivery systems quickly favour one ad, so the "loser" gets too few impressions to judge. Click-through rate can rise while sales fall. And with small numbers, chance makes one ad look better most of the time. This skill sets up tests that give answers the user can rely on, and says honestly when the answer is "we cannot tell yet".

## Write the hypothesis first

A test without a stated hypothesis cannot fail, so it cannot teach anything. Write it in one line before building:

```text
If we <change one thing>, then <metric> will improve, because <reason about the buyer>.
Example: If we open the video with the finished result instead of the product box, cost per purchase will fall, because buyers care about the outcome, not the packaging.
```

Test big differences first: a different angle, offer or opening. Small changes like button colour need far more data to detect and usually matter less.

## Pick the right test method

| Method | How it works | Use it when |
| --- | --- | --- |
| Platform experiment or split test | The platform splits the audience or traffic so each version gets a fair, separate share | Available for the campaign type; the best default |
| Separate ad sets or campaigns with equal budgets | Each version gets its own budget | No experiment tool, and audiences can be kept from overlapping |
| Several ads in one ad set or ad group | The platform rotates and favours some | Finding candidates quickly, not proving a winner |
| Before and after | Run A, then B | Last resort; seasons, auctions and news change between periods |

Check the current help pages for what each platform's experiment tool supports. Write down which method was used, because it changes how confident the verdict can be.

## Decide the metric and the stop rule before launch

- The decision metric is the one the campaign is for: cost per purchase, cost per qualified lead, or conversion value per spend. Click-through rate and cost per click are supporting signals, not the verdict.
- Set a minimum before judging: a number of conversions per version and a minimum run time covering at least one full week, so weekdays and weekends are both in it. Choose these with the user based on what the budget can buy.
- Write the stop rule: "We stop on <date> or when each version has <n> conversions, whichever is later, and decide then." Checking daily and stopping when one version is ahead inflates false winners.

## Will the budget even support the test?

Estimate before spending. Hypothetical numbers:

```text
expected cost per conversion   = 40
conversions wanted per version = 50 (the user's choice)
versions                       = 2
test budget needed             = 40 x 50 x 2 = 4,000
```

If the user's monthly budget is 1,000, this test takes four months. Options: test a higher-volume event (add to cart instead of purchase) and accept it is a weaker signal, test fewer versions, or test bigger differences that would show up in smaller samples.

## Reading the result

For a conversion rate comparison, a two-proportion z-test gives a rough check. Use it with the per-click or per-impression rate that matches the test, and remember it assumes a fair random split, which only an experiment tool provides.

```js
function compare(convA, trialsA, convB, trialsB) {
  const pA = convA / trialsA;
  const pB = convB / trialsB;
  const pooled = (convA + convB) / (trialsA + trialsB);
  const se = Math.sqrt(pooled * (1 - pooled) * (1 / trialsA + 1 / trialsB));
  const z = (pB - pA) / se;
  return { pA, pB, relativeChange: (pB - pA) / pA, z };
}

// Hypothetical: A had 2,000 clicks and 60 purchases, B had 2,000 clicks and 82 purchases
console.log(compare(60, 2000, 82, 2000));
```

That example gives z of about 1.9. A common convention treats an absolute z above about 1.96 as significant at the 5% level for a two-sided test. Here it is close but not past it, so the honest verdict is "B looks better, not yet proven". Do not lower the bar after seeing the data, and do not stop early because it is close: run to the stop rule written before launch. With more than two versions, each extra comparison adds a chance of a false winner, so ask for a stricter bar or test fewer versions. If cost per click differs between versions, compare cost per conversion as well, since a version can convert better and still cost more per sale.

For anything beyond a rough check, use a proper statistics tool or the platform's own experiment report, and see a statistics reference for the method's limits.

## Traps

- **Peeking.** Looking every day and stopping at the first good-looking moment.
- **Many versions, one budget.** Ten ads splitting a small budget means none reaches a useful sample.
- **Changing things mid-test.** Editing an ad resets or muddles its history on many platforms.
- **Judging on z alone.** A significant gap in conversion rate can still lose on cost per sale if one version pays more per click. The verdict uses the decision metric.
- **Novelty.** A new creative can do well for a week simply because it is new to the audience. Recheck a winner after a few more weeks.
- **Winner that does not travel.** A result in one audience or placement may not hold in another.

## Record every test

```text
test | dates | hypothesis | method | metric | A result | B result | verdict | what we learned | next test
```

Keep the "no difference" results. They stop the team from rerunning the same test and they show which ideas buyers do not care about.

Launching test campaigns and moving budget spends money, so the agent shares the test plan and budget and waits for the user's OK before building or starting it.
