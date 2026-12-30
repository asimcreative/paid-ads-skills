---
name: ads-performance-report
description: Builds a weekly or monthly paid ads report for an owner or client that leads with business results, compares against targets and the right previous period, explains attribution gaps and conversion delay, and ends with decisions. Use when someone asks "write my monthly PPC report", "ads report for a client", "explain my ad results", "why do platform conversions not match sales", "ROAS vs MER", or needs a clear summary of ad spend and results.
license: MIT
---

# Monthly PPC and Paid Ads Report

A report exists to support a decision: keep spending, spend more, spend less, or change something. Most ad reports fail because they are a pile of platform metrics with no answer at the top. This skill writes a report that a busy owner can read in two minutes, that a marketer can check in detail, and that is honest about what the numbers can and cannot show.

## Ask who reads it

- **Owner or finance:** wants spend, sales or qualified leads, cost per customer, and whether it paid back. Platform jargon gets in the way.
- **Marketing lead:** wants the same plus channel and campaign detail, tests, and next steps.
- **Client of an agency:** same as owner, plus what the agency did and why.

Also ask: the period, the targets agreed, what counts as a result, and where the backend truth lives (shop orders, CRM, call log).

## Get the comparisons right

- Compare with the target first, then with the previous period of the same length, then with the same period last year if seasonality is strong.
- Use complete periods. If most conversions arrive days after the click, the latest days are not finished. Say so, or report up to a cut-off date.
- Use the same time zone and currency as the ad accounts, or state the conversion.
- Note anything that makes periods unequal: a sale event, a site outage, a budget change, a tracking change.

## Metrics with one-line meanings

Include a short glossary for readers who need it:

```text
Impressions       times an ad was shown
CTR               clicks / impressions
CPC               cost / clicks
Conversion rate   conversions / clicks
Cost per result   cost / conversions (CPA, CPL)
ROAS              conversion value / cost, as reported by one platform
Blended ROAS/MER  total revenue from all sources / total ad spend, from the business's own numbers
```

## Be honest about attribution

Each platform reports the conversions it believes it caused, using its own window and rules. When the business runs several platforms, their claimed conversions usually add up to more than the real number of sales, because more than one platform claims the same buyer. Consent choices and blocked tracking can make some platforms under-report too.

So the report should show both:

1. **Business view:** total ad spend from all platforms against total sales or qualified leads from the backend, and the blended cost per sale or blended ROAS. This is the number to judge profit by.
2. **Platform view:** each platform's own reported results, used to compare campaigns within that platform.

Do not add up platform-claimed conversions as if they were sales. If the gap between platform and backend changes sharply, flag it as a possible tracking issue.

## Structure

```text
# Paid ads report, <period>

## The answer
2 to 4 sentences. Did ads meet the target? What changed? What do we recommend?

## Business results
| | This period | Previous period | Target |
| Total ad spend | | | |
| Sales or qualified leads (backend) | | | |
| Blended cost per sale or lead | | | |
| Revenue from ad-driven sales, if known | | | |

## By platform and campaign (platform-reported)
| Platform / campaign | Spend | Results | Cost per result | ROAS | vs last period |

## What happened and why
- 3 to 5 points, each tied to a number and a cause.

## What we changed this period
- change, date, effect so far

## Tests
- test, status, verdict

## Next period
- decisions needed from the reader
- planned changes and the expected effect

## Notes on the data
- conversion delay, tracking issues, attribution limits, anything excluded
```

## Writing rules

- Lead with the answer. If the result is bad, say so in the first line, with the cause and the fix.
- Every claim in "what happened" points to a number. A line such as "CPC rose 18% after a competitor entered the auction (auction insights)", with the real figure from the account, beats "competition increased".
- Round numbers to what matters. Cost per lead of 47.13 is fine in a table; in prose, "about 47".
- Do not credit ads with results caused by something else (a press mention, a price cut). Do not hide bad results in averages.
- Charts: one line chart of spend and results over time is usually enough. Label axes and the target line.
- Keep the same format every period, so readers learn where to look.

## Before sending

Check totals against the platforms and the backend, confirm the period and time zone, reread the first paragraph as the owner would, and remove jargon the reader will not know. Sending the report to a client or posting it in a shared channel speaks for the user, so the agent prepares it and the user sends it, or the agent sends it only after the user approves the final version.
