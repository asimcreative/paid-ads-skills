---
name: audience-targeting-plan
description: Plans who a social or display campaign reaches, from broad and interest audiences to lookalikes and customer lists, with exclusions, locations, overlap checks and the privacy rules for uploaded data. Use when someone asks "who should I target with my ads", "Meta ads targeting", "Advantage+ audience or interests", "best targeting for Facebook ads", "should I use lookalike audiences", "broad vs interest targeting", "upload my customer list", or the audience is too small, too wide or overlapping.
license: MIT
---

# Audience Targeting Plan for Social Ads

Targeting used to mean stacking interests until the audience looked like the ideal customer. Modern ad platforms find buyers mostly from conversion data and the creative, and narrow targeting often raises costs without improving who buys. Targeting still matters, but the job has changed: set the hard limits (where, who must be excluded, who is legally off limits), give the system good signals, and keep audiences from competing with each other.

## Questions before any audience

- What is the conversion event, and how many happen per week? Rich conversion data lets broad targeting work. With very few conversions, more guidance from interests or customer lists may help at first.
- Where can the business really serve or ship? Location is a hard limit, not a hint.
- Who must never see the ads: existing customers for an acquisition offer, staff, people under a legal age for the product.
- Is the business in a regulated or special category? Several platforms restrict targeting options for ads about housing, employment, credit, social issues, elections or politics, and the rules differ by country. If so, check the platform's special category rules before planning, since many options below will not be available.
- What first-party data exists: customer lists, site visitors, app users, video viewers, and with what consent.

## The layers

Think of audiences by how warm they are. Each layer gets its own budget line and message.

| Layer | Who | Typical source | Message |
| --- | --- | --- | --- |
| Cold, broad | Anyone in the location and age range | Platform optimisation with few or no extra filters | Introduce the problem and product |
| Cold, guided | People with a related interest, job or behaviour | Interest or job targeting, or lookalikes of best customers | Same as above, tailored to that group |
| Warm | People who engaged but did not convert | Video viewers, page or profile engagers, site visitors | Proof and objection answers |
| Hot | People who started to convert | Cart, checkout or form starters | Remove the last doubt, remind of the offer |
| Customers | People who already bought | Customer list or purchase events | Repeat purchase or upsell, or exclude |

Retargeting details live in the retargeting-campaigns skill.

## Lookalikes and similar audiences

A lookalike is only as good as its seed. Seed from the best customers (highest value, repeat buyers, qualified leads), not from everyone who ever filled a form. Availability, minimum seed sizes and how lookalikes work differ between platforms and change over time; check the current help page. Many platforms now treat lookalikes and interests as suggestions and may expand beyond them, so read the ad set's settings to know whether expansion is on.

## Customer lists and privacy

Uploading a customer list is processing personal data. Before doing it:

- Confirm with the user that their privacy notice and the consent they collected allow using contact data for advertising on that platform. Rules differ by country and region; in some places this needs clear consent. Tell the user to check with whoever handles privacy or legal questions for them.
- Upload only the fields needed (often email and phone). Platforms usually hash the data during upload; read the platform's terms to confirm how it is handled.
- Never upload lists bought from third parties or scraped from elsewhere.
- Keep a note of what was uploaded, when, and why, and remove lists that are no longer needed.

The agent does not upload customer data itself. It prepares the file format and the checklist, and the user uploads after confirming consent.

## Exclusions and overlap

- Exclude recent purchasers from acquisition campaigns unless repeat buying is the goal.
- Exclude warm and hot audiences from cold campaigns, so each layer's results are clean and you are not paying cold prices to reach warm people. Some platforms handle this automatically in their all-in-one campaign types; check what the campaign type does.
- When two ad sets target overlapping people, they compete in the same auction. Use the platform's overlap tool if it has one. If overlap is large, merge the ad sets.
- Exclude locations you cannot serve, and check the location option (people living in the area versus people recently there or interested in it).

## Size sanity check

Too small an audience makes delivery expensive and creative wears out fast. Too wide is rarely a problem for platforms with good conversion data. The platform shows an estimated audience size; use it as a rough guide only. If a cold ad set's estimate is small relative to the budget, frequency will climb quickly. Watch frequency in the first week.

## Write the plan

```text
Campaign: <name>      Goal: <conversion event>      Location: <area, option>
Ad set | layer | audience definition | exclusions | daily budget | message angle
1 | cold broad | 25-60, location only | customers, site visitors 30d | ... | problem
2 | cold guided | lookalike of top-value customers | customers | ... | demo
3 | warm | video viewers 50% 30d, site visitors 30d | purchasers 30d | ... | proof
Notes: special category? consent for lists confirmed by: <name, date>
```

Building audiences and spending against them happens only after the user approves the plan. Review the plan again after two weeks of data: merge ad sets that are too small to learn, and drop layers that cannot be measured.
