---
name: retargeting-campaigns
description: Sets up retargeting (remarketing) for site visitors, cart abandoners, video viewers and past customers, with segments by recency and intent, frequency limits, exclusions, policy limits on sensitive topics and a holdout test to see if the sales are really extra. Use when someone asks "how do I retarget website visitors", "remarketing campaign setup", "abandoned cart ads", "my retargeting ROAS looks too good", or wants ads for people who visited but did not buy.
license: MIT
---

# Retargeting and Remarketing Campaigns

Retargeting shows ads to people who already met the business. It usually reports the best numbers in the account. Some of that is real: a reminder brings back a buyer who got distracted. Some is not: the platform takes credit for people who were coming back anyway. This skill builds retargeting that respects the viewer, and then measures how much of it actually adds sales.

## Check the ground first

- Is the site tag or pixel installed and firing the events needed (page view, product view, add to cart, checkout start, purchase or lead)? See the conversion-tracking-setup skill.
- Does the site's consent setup let these audiences be built? Where consent banners are required, people who decline are not added. Lists will be smaller than traffic numbers suggest, and that is correct.
- Is the business in a sensitive category? Ad platforms restrict or forbid retargeting based on health, financial hardship, sexual orientation, religion and similar personal topics, and some restrict it for housing, employment and credit. Read the platform's policy on personalised advertising before building anything. If in doubt, do not retarget based on that page visit.
- How much traffic is there? Audiences below the platform's minimum size will not serve. Check the current minimum in the help pages. A small site may only support one broad "all visitors" audience.

## Segment by intent and recency

The closer someone came to buying, and the more recently, the more a reminder is worth. Build segments that reflect that. The windows below are a starting point to adjust to the user's buying cycle: a pizza order is decided in minutes, a sofa over weeks, business software over months.

| Segment | Definition (example) | Window | Message |
| --- | --- | --- | --- |
| Checkout started | began checkout, no purchase | 1 to 7 days | Reassure: delivery, returns, payment options |
| Cart | added to cart, no checkout | 1 to 14 days | Show the product, answer the main doubt |
| Product viewers | viewed a product page | up to 30 days | Social proof, related products |
| Engaged visitors | visited 2+ pages or spent real time | up to 60 days | Brand story, best sellers |
| Video or social engagers | watched most of a video, engaged with posts | up to 90 days | Offer or next step |
| Past customers | purchased | depends on repeat cycle | Refill, upgrade, accessory, or exclude |

Make segments exclusive: the cart segment excludes checkout starters, the product viewer segment excludes cart adders, and every segment excludes recent purchasers. Otherwise the same person sees several ads at once and reporting overlaps.

## Frequency and fatigue

Retargeting audiences are small, so the same people see the ads many times. Repetition past a point annoys people and wastes money.

- Where the platform allows a frequency cap, set one. Choose the number with the user; there is no universal right value.
- Where it does not, watch the frequency column weekly. If frequency rises while click-through rate falls, rotate creative or shorten the window.
- Rotate messages by recency: a reminder in the first days, proof after that, an offer last if margins allow. Do not lead with a discount to everyone who viewed a page, or regular buyers learn to wait for it.

## Offers and the discount trap

Cart-abandon discounts can train customers to abandon carts on purpose. If the user wants an offer, prefer non-price reasons first (free returns, delivery date, a guarantee). If a discount is used, consider giving it only to the later days of the window, and measure margin, not just conversions.

## Measure whether it adds sales

Platform-reported results for retargeting overstate its effect, because many of those people would have bought without the ad. To estimate the real lift:

1. Use the platform's lift or holdout test if it offers one. It splits the audience and withholds ads from a control group.
2. If not, run a manual holdout. Split the audience at random (for example by an even or odd customer ID or a list split) and exclude one half from ads for a set period. Compare purchase rates between the halves using backend data, not platform data.
3. Run long enough to gather a meaningful number of purchases in both halves. Small differences on small numbers are noise. If the result is unclear, say it is unclear.

```text
lift = (purchase rate with ads - purchase rate without ads) / purchase rate without ads
extra purchases = (rate with ads - rate without ads) x people in the exposed group
true cost per extra purchase = retargeting spend / extra purchases
```

Hypothetical: 10,000 people in each half. Exposed half buys at 4.0%, holdout at 3.2%. Extra purchases = 0.8% of 10,000 = 80. If retargeting spend was 2,000, the true cost per extra purchase is 25, even if the platform reports 400 purchases at 5 each. That 25 is the number to compare with the break-even cost per sale. A rough two-proportion check (400 of 10,000 against 320 of 10,000) gives z of about 3, so a gap that size is unlikely to be chance alone; with 1,000 people per half and the same rates (40 against 32) z is under 1, and the honest verdict is "unclear". In a manual holdout not everyone in the exposed half sees an ad, so the measured lift is the effect of being eligible for ads, which is the number the budget decision needs.

## Launch and review

- List every segment, its window, its exclusions, its creative and its budget, and get the user's OK before turning anything on.
- Check after the first week that each segment is serving and that frequency is in the range the user chose.
- Review monthly: list sizes, frequency, cost per result, and when available the holdout lift. Cut segments whose true cost per extra sale is above break-even.
