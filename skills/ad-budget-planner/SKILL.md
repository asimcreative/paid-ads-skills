---
name: ad-budget-planner
description: Works out an ad budget from the business's margins, using break-even cost per sale, break-even ROAS, lead-to-customer rates and a test budget big enough to learn from, then splits it into daily campaign budgets with pacing checks. Use when someone asks "how much should I spend on ads", "how much should I spend on Google Ads", "how to calculate break-even ROAS", "what is a good ROAS for me", "break-even CPA", "monthly ad budget", "is my cost per lead too high", or is setting or defending an ad budget.
license: MIT
---

# Ad Budget Planner with Break-Even CPA and ROAS

"How much should I spend on ads" has no answer until you know what a customer is worth. This skill starts from the business's numbers, finds the most it can pay for a sale or a lead without losing money, and builds a budget around that. Ad spend is real money that may not come back. The agent plans and calculates; the user decides the amount and sets it in the platform.

## Numbers to get from the user

- Average order value, or average first-year revenue per customer for services and subscriptions.
- Gross margin after cost of goods, payment fees, shipping, packaging and returns. Ask for the real figure; do not assume one.
- For leads: share of leads that become customers, and the value of a customer.
- Repeat purchase behaviour, if the user wants to count it. Treat repeat value carefully: it arrives later, it is uncertain, and it needs cash today.
- Fixed costs the ads must help cover are a separate question. Keep them out of break-even per sale, and mention them when discussing total profit.
- Current results if ads are already running: spend, conversions, conversion value, for a recent full month.

## Break-even numbers

All examples use hypothetical numbers.

```text
gross profit per order   = order value x gross margin
break-even cost per sale = gross profit per order
break-even ROAS          = order value / gross profit per order  =  1 / gross margin

Example: order value 80, gross margin 40%
gross profit per order   = 32
break-even cost per sale = 32
break-even ROAS          = 80 / 32 = 2.5
```

Use the same revenue definition on both sides. If the platform's conversion value includes tax and shipping but the margin was worked out on the net product price, the reported ROAS looks better than the real one. Ask what the value field contains before comparing.

At a ROAS of 2.5 this shop makes nothing from the first order. Below 2.5 it loses money on each ad-driven sale. A target must sit below break-even cost per sale (above break-even ROAS) by enough to leave profit. The size of that gap is the owner's choice.

For leads:

```text
value per lead            = close rate x value per customer
break-even cost per lead  = value per lead x gross margin

Example: close rate 20%, customer value 1,500, margin 50%
value per lead            = 300
break-even cost per lead  = 150
```

Check the close rate against the CRM, not a guess. Lead quality from ads can differ from referral leads, so use the close rate of ad leads if it exists.

## Size the budget

Two ways, used together.

**From the goal.** Desired customers per month x target cost per customer. Then check that the market can supply it: keyword volume and cost per click for search (see the search-keyword-research skill), audience size and frequency for social.

**From learning needs.** Automated bidding and delivery need enough conversions to learn. Platforms publish guidance on this, and it changes; check the current help page rather than quoting a number from memory. If a campaign's budget can only buy a few conversions a month at the expected cost, it will struggle to optimise. Fewer campaigns with more budget each, or optimising toward a more frequent event, are the usual fixes.

**Test budget for a new channel.** Set a fixed amount and a fixed period the user can afford to lose entirely, with a decision written in advance: "after 6 weeks, if cost per sale is above X, stop; below Y, increase". Testing without a stop rule tends to drift into ongoing spend.

## Split into campaign budgets

- Monthly budget divided by the average days in a month gives a daily budget. Many platforms let daily spend vary around the daily budget, spending more on some days and less on others, while keeping the month within a cap tied to the daily figure. Read the current rules in the platform's help so the user is not surprised.
- Give the most proven campaigns enough budget that they are not limited by budget before adding new ones.
- Keep brand search separate and capped so it does not hide weak non-brand results.
- Hold back a small reserve for tests, and write down the rule for when it moves to a winner.

## Pacing check

Each week compare spend to date against the plan:

```text
expected spend to date = monthly budget x days passed / days in month
pacing = actual spend to date / expected spend to date
```

Under about 0.9 means budgets are not spending (bids too low, audience too small, ads disapproved). Over about 1.1 means the month will overshoot. These bands are a suggestion; the user may want tighter control.

## When results come in

Compare real cost per sale with break-even each month, using backend sales where possible, since platforms can over-count. If results sit between target and break-even, the ads are not losing money on the first order but are not meeting the goal. If results are worse than break-even for a full month with reliable tracking, recommend cutting or fixing, not spending more in the hope that scale helps.

## Present the plan

Give the break-even figures, the target the user chose, the monthly budget, the daily split per campaign, the test budget and its stop rule, and the assumptions with a note on which ones are guesses. Changing budgets in an account spends money, so the agent does it only after the user approves the exact amounts.
