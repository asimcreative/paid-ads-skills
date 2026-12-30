---
name: ad-account-audit
description: Audits an existing search or social ad account to find wasted spend, broken tracking, risky settings and structure problems, then ranks the fixes by money at stake. Use when someone says "audit my Google Ads account", "PPC audit checklist", "why is my ad spend wasted", "my ads are not working", "where is my ad budget going", "review my Meta ads", "take over an ad account", or inherits an account from an agency or a former employee.
license: MIT
---

# PPC Ad Account Audit to Find Wasted Spend

An audit answers one question for the owner: where is money going that does not come back, and what should change first. This skill works through an account in the order that protects the user from false conclusions. Tracking comes first, because every later finding depends on conversion numbers being real. The agent reads and reports. It changes nothing in the account during the audit.

## Before opening the account

Collect these. Without them an audit turns into a list of generic tips.

- The business goal in one sentence: leads, online sales, app installs, calls, store visits.
- What a conversion is worth. For sales, gross margin per order. For leads, the share of leads that become customers and the value of a customer. If the user does not know, write that down as finding number one.
- The target the owner judges success by (cost per lead, cost per sale, return on ad spend), and where that number came from.
- Platforms in scope and the access level. Ask for read-only access. An audit does not need edit rights.
- Date range. Use the last 30 days for current health and the last 90 to 180 days for patterns. Note any big change inside the range (new site, new offer, price change, tracking change).
- The backend truth: real orders or qualified leads for the same period from the shop, the CRM or the sales team.

## Pass 1: is the tracking true?

Compare platform conversions with backend numbers for the same dates.

- List every conversion action and mark which ones count as primary (used for bidding and the main conversions column). A newsletter signup or page view counted as primary inflates results and teaches automated bidding to chase the wrong thing.
- Look for double counting: the same purchase tracked by two tags, an imported conversion plus a native one, a thank-you page that fires on refresh, counting set to "every" for leads that should count once.
- Look for missing counting: checkout on another domain, a form in a pop-up with no thank-you page, phone calls not tracked.
- Expect some gap between platform and backend. Platforms use their own attribution windows and models, and consent choices hide some users. A gap that is stable is usable. A gap that jumped on a certain date points to a tracking change.

If tracking is broken, say so plainly and put the fix first. Cost-per-conversion findings from a broken setup are not reliable, and the report should mark them that way.

## Pass 2: follow the money

Sort campaigns, then ad groups or ad sets, by spend over the period. Usually a small number of rows hold most of the spend. Audit those deeply and skim the rest.

For each big spender, record spend, conversions, cost per conversion, conversion value if tracked, and how that compares with the owner's target. Flag rows that spent more than the user's chosen threshold (often one to two times the target cost per conversion) with no conversions.

For search accounts, open the search terms report for the same rows. Sort by cost. Look for terms that do not match the offer: job seekers, free, DIY, wrong location, a competitor's support line, a different product with the same word. Estimate the money spent on clearly irrelevant terms. This number is often the most persuasive line in the report.

For social accounts, look at frequency and cost trends per ad. A rising cost per result with frequency climbing on a small audience usually means the creative is worn out or the audience is too narrow.

## Pass 3: settings that leak money

These are quiet defaults or old choices that cost money without anyone noticing. Check each one and note the current value.

| Check | What to look for |
| --- | --- |
| Location targeting | Set to people in a place or interested in it (the option name differs by platform) when the business only serves people who are there. |
| Networks | Search campaigns that also serve on display or partner sites without a reason, and nobody has looked at their results separately. |
| Automatically applied recommendations | Turned on, so the platform may add keywords, change bids or swap ads without review. Read the change history to see what it did. |
| Broad match | Broad keywords running on manual bids, with no conversion data to guide them. |
| Ad schedule and devices | Spend at hours or on devices that never convert, when the data volume is big enough to judge. |
| Audience expansion | Social ad sets where expansion or broad delivery is on while the user believes targeting is narrow. |
| Placements | Automatic placements spending heavily on placements the user never reviewed, such as apps or partner networks. |
| Billing and budget | Shared budgets that let one campaign starve the others, or budgets limiting the best campaigns while weak ones spend freely. |

Platform names and defaults change. Read the current setting in the account rather than assuming a default.

## Pass 4: structure, ads and pages

- Is brand search separated from non-brand? Brand terms usually convert cheaply and can hide poor non-brand results when mixed.
- Do ad groups hold one theme each, so the ad and the landing page can speak to the search? Or does one ad group hold hundreds of unrelated keywords?
- How many active ads per ad group or ad set? One ad gives nothing to compare. Twenty dilutes data.
- Open the landing page for the top spenders on a phone. Does it match the ad's promise, load quickly, and make the next step obvious?
- Read the change history for the last 90 days. Frequent large changes often explain unstable results better than any setting.

## Write the findings

Rank by money at stake, not by how easy the fix is. Each finding gets the evidence, the estimated monthly money involved (a range is fine, and say how it was estimated), the fix, and the risk of the fix.

```text
# Account audit: <account>, <date range>

Summary: 3 lines. The biggest problem, the money involved, the first fix.

Tracking status: reliable / partly reliable / not reliable. Why.

| # | Finding | Evidence | Money at stake per month | Fix | Risk of the fix |
| 1 | ... | ... | ... | ... | ... |

What is working and should be left alone:
- ...

Questions for the owner:
- ...
```

Always include what is working. A new manager who changes everything at once often breaks the campaigns that were earning.

## Hand-off rules

- The audit produces a list of proposed changes. The agent does not pause campaigns, add negatives, edit bids or change budgets until the user reviews the list and approves the specific items.
- If the account was run by an agency or a former employee, keep the tone factual. Report what the data shows, not who is to blame.
- Mark anything the agent could not see (no access to the CRM, no backend numbers, a platform outside scope) so the owner knows the limits of the audit.
