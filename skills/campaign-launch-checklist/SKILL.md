---
name: campaign-launch-checklist
description: Runs the pre-launch check for a new search or social ad campaign, covering naming conventions, tracking links and UTM tags, targeting, budgets, schedule, ads, landing pages, conversion goals, billing and the first 72 hours of monitoring, so nothing goes live by mistake. Use when someone asks "check my campaign before launch", "ads launch checklist", "set up UTMs for ads", "campaign naming convention", "is my campaign ready to go live", or is about to switch on a new campaign.
license: MIT
---

# Ad Campaign Launch Checklist and UTM Setup

Most expensive launch mistakes are small: a location set to the whole country instead of one city, a daily budget typed with an extra zero, a tracking link that drops the click ID, an ad pointing to a staging page. They are cheap to catch before launch and expensive after. This skill walks a campaign through a fixed check and ends with a clear go or no-go for the user.

## Naming first

Names are how anyone will read reports in six months. Agree a pattern with the user and use it everywhere. One workable pattern:

```text
Campaign:  <platform>_<goal>_<product or theme>_<location>_<audience or network>
Ad group:  <theme>
Ad set:    <audience>_<placement if fixed>
Ad:        <angle>_<format>_<version>

Examples:
search_leads_emergency-repairs_city-a_nonbrand
social_sales_throws_country-x_prospecting-broad
ad: problem_video-9x16_v2
```

Use lowercase, hyphens inside parts, and underscores between parts, so names split cleanly in a spreadsheet. Whatever pattern the user picks, write it down in one place and keep it.

## Tracking links

- Turn on the platform's automatic click tagging where it exists. It passes the platform's click ID to the site, which conversion tracking and imports rely on.
- Add UTM parameters for the analytics tool. A consistent scheme:

```text
utm_source   = the platform (lowercase, one spelling forever)
utm_medium   = cpc for search, paid-social for social (pick one value per type and keep it)
utm_campaign = the campaign name from the naming pattern
utm_content  = the ad name, to compare creatives
utm_term     = the keyword, for search, often via the platform's dynamic parameter
```

- Many platforms let you set UTMs once at account or campaign level with dynamic values. Prefer that to typing them on each ad.
- Click a live preview link and confirm the landing page loads with the parameters intact after any redirects, and that the analytics tool records the visit with the right source and medium.

## The checklist

Go through each line and mark pass, fail or not applicable. A fail on a line marked with an asterisk means no-go.

**Account**
- [ ] * Billing method works and the account currency and time zone are right (they often cannot be changed later)
- [ ] Automatically applied recommendations reviewed and set as the user wants
- [ ] Access for the right people only

**Campaign settings**
- [ ] * Goal and conversion action are the intended primary action
- [ ] * Daily or lifetime budget is the agreed amount, typed correctly, with the right currency
- [ ] Bid strategy and any target match the plan
- [ ] * Locations are correct, and the location option is set on purpose
- [ ] Languages match the ads and pages
- [ ] Networks and placements are the intended ones
- [ ] Start and end dates, ad schedule
- [ ] Special ad category declared if the subject requires it

**Targeting**
- [ ] Keywords and match types as planned, or audiences as planned
- [ ] Negative keywords and shared negative lists applied
- [ ] Exclusions in place (customers, warm audiences, unwanted placements)

**Ads**
- [ ] Spelling, prices, offers and dates checked against the site
- [ ] Every claim is true and approved by the user
- [ ] All formats and sizes needed for the chosen placements are present
- [ ] Assets (sitelinks, callouts, images) point to the right live pages
- [ ] Ads are approved or in review, with no policy flags

**Landing pages and tracking**
- [ ] * Final URLs are live production pages, not staging or test pages
- [ ] Pages load quickly on a phone and the form or checkout works
- [ ] * Conversion tags fire on a test conversion and the test is excluded afterward
- [ ] UTMs and click IDs survive redirects

## Go or no-go

Summarise for the user: what will run, the daily and monthly spend, the start date, and any line that failed or is not applicable with the reason. Turning the campaign on starts spending money, so the agent never enables it on its own. The user switches it on, or gives an explicit OK for the agent to do so.

## The first 72 hours

- **After a few hours:** the campaign is serving (impressions present), spend is moving at roughly the expected pace, no new disapprovals.
- **Day 1:** search terms or placements look relevant; click-through rate is not near zero; landing page sessions appear in analytics with the right tags.
- **Day 2 to 3:** conversions are recording if any were expected at this spend; spend is not far above the daily budget pattern the platform allows.

Do not judge cost per result in the first days. The goal of this window is to catch setup mistakes, not to optimise. Note any fixes in the change log, and move to the weekly routine (see the weekly-ads-optimisation skill) after the first full week.
