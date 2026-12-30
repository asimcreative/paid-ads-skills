---
name: search-campaign-structure
description: Designs the structure of a search ads account, deciding how to split campaigns by budget, location and goal, how to group keywords into ad groups that one ad and one page can serve, and which settings each campaign needs. Use when someone asks "how should I structure my Google Ads campaigns", "how many ad groups do I need", "brand vs non-brand campaigns", "set up a new search campaign", or wants to rebuild a messy account.
license: MIT
---

# Search Campaign Structure and Ad Groups

Structure decides what you can control. Budgets, locations, languages, bid strategies and schedules are set at campaign level. Keywords, ads and landing pages meet at ad group level. A good structure puts things that need different budgets or targets in different campaigns, and puts searches that want the same answer in the same ad group. Nothing more. Every extra split thins out the data that automated bidding learns from.

## Questions that decide the splits

Ask the user these first. Each "yes" is a reason for a separate campaign. Each "no" is a reason to keep things together.

1. Do some products or services have very different margins or value per lead? Different value means a different target, which means a different campaign.
2. Must some line get a fixed share of money no matter what (a new service, a seasonal push)? Fixed money needs its own budget.
3. Do you serve several areas with different prices, languages or capacity? Different locations or languages need different campaigns.
4. Do people search for your brand name? Brand searches almost always need their own campaign.
5. Are there hours when nobody can answer the phone or deliver? Different schedules need different campaigns.
6. Is the monthly budget small? With a small budget, fewer campaigns usually work better, because each one gets enough clicks to learn from.

## Layer one: campaigns

A common starting layout for a small or mid-size advertiser:

- **Brand.** Searches for the business name and its products. Cheap and high converting, so it must not hide inside other campaigns and make them look better than they are. Decide with the user whether to run it at all: if nobody else bids on the name and the site ranks first, some owners skip it. Test this with care rather than assuming either way.
- **Core non-brand, one campaign per value group.** For example, "emergency repairs" and "planned installs" when they have different values or budgets.
- **Competitor terms,** only if the user wants them. Rules about using other companies' trademarks in ad text differ by platform and country. Bidding on the term and writing it in the ad are different questions. Tell the user to check the platform's trademark policy and, if in doubt, local legal advice.
- **Test campaign** for new keyword themes, with a capped budget, so experiments do not take money from proven campaigns.

Avoid splitting by match type or by device as a default. These were common older habits. With automated bidding they mostly spread data thin. Use them only for a stated reason.

## Layer two: ad groups

An ad group is right when one ad and one landing page can answer every keyword in it well.

- Group by the searcher's need, not by word similarity. "Boiler repair" and "boiler not heating water" belong together. "Boiler repair" and "boiler installation cost" do not, because one needs a technician today and the other is comparing prices.
- Each ad group should point to the page that best answers that need. If two groups would use the same page and the same ad, merge them.
- Aim for a handful of tightly related keywords per group rather than one keyword per group or hundreds per group. Very fine splits made sense with manual bids. With today's close-variant matching they mostly create duplicate work.
- Write the theme of each ad group in one short phrase. If you cannot, the group is two groups.

## Worked example

Hypothetical: a plumbing business in two cities, City A and City B. Emergency jobs are worth much more than planned work, City B has a different price list, and the owner wants a fixed budget for a new water-heater service.

```text
Account
  Brand (both cities)                     budget: small, capped
    ad group: business name
  Emergency - City A                      target: cost per call
    ad group: burst pipe
    ad group: blocked drain
    ad group: no hot water
  Emergency - City B                      own budget and target, B price list on pages
    ad group: burst pipe
    ad group: blocked drain
    ad group: no hot water
  Water heaters - both cities             fixed monthly budget
    ad group: water heater replacement
    ad group: tankless water heater install
  Planned work - City A                   lower target value
    ad group: bathroom plumbing
    ad group: pipe replacement
```

Note what is not here: no separate campaigns for mobile, no single-keyword ad groups, no split between exact and phrase match.

## Campaign settings to set on purpose

For each campaign, decide and write down:

- Networks: search only, unless the user knowingly wants partner sites or display, and will review them separately.
- Locations and the location option (people in the area versus people interested in it).
- Languages the ads and pages are written in.
- Bid strategy and target (see the bidding-strategy-choice skill).
- Daily budget and how it adds up to the monthly plan.
- Ad schedule, if calls or deliveries are limited to certain hours.
- Conversion goals the campaign optimises for. Make sure it is the primary action, not every action in the account.
- Account-wide negatives and any campaign-specific negatives, including cross-negatives so brand terms do not leak into non-brand campaigns.

## Checking the plan

Before the user builds anything, read the structure back and test it:

- Can you say why every campaign exists in one sentence? If not, merge it.
- Will each campaign get enough clicks per week to learn something at its budget and expected cost per click? If not, combine campaigns.
- Is there any keyword that could match two ad groups? Pick one home and add a negative in the other if needed.
- Does every ad group have a landing page that answers its theme?

Present the plan as a tree with budgets and targets. Building it, enabling it and spending money are the user's decisions. The agent sets nothing live without the user's clear OK.
