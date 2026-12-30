---
name: search-keyword-research
description: Builds a keyword list for search ads from the customer's own words, sorts terms by buying intent, picks match types, estimates cost from planner ranges and starts the negative list at the same time. Use when someone asks "what keywords should I bid on", "PPC keyword research", "keyword research for Google Ads", "which match type should I use", "how much will these keywords cost", or is planning a new search campaign or service.
license: MIT
---

# Keyword Research for Search Ads

Keyword research for ads is not the same as keyword research for content. A content plan wants traffic. An ad plan pays for every click, so it wants searches where the person is ready to do what the business sells, in the place it sells it, at a price that can pay back. This skill finds those searches and sets aside the rest.

## Start from the customer, not the tool

Ask the user for raw material before opening any keyword tool:

- What exactly is sold, where, and to whom. Include what is not sold: "we repair but do not install", "business clients only".
- How customers describe the problem on the phone or in emails. Ask for real phrases. People say "my AC is blowing warm air", not "air conditioning diagnostics".
- The words staff use that customers do not. Note them as jargon to avoid as keywords unless the buyers are professionals.
- Competitors and alternatives the buyer considers, including doing nothing or doing it themselves.
- Sales data, if any: which services bring the best customers.

Planner tools then expand this list. Use them for ideas and rough ranges, not as exact truth.

## Sort by intent

Put every candidate into one of these buckets. The bucket decides whether to bid, not the search volume.

| Bucket | Signals in the search | Typical action |
| --- | --- | --- |
| Ready to act | near me, today, emergency, book, buy, price, quote, hire, a model number | Bid. These are the core. |
| Comparing | best, vs, reviews, cost of, alternatives | Bid if the page answers the comparison honestly and the budget allows. |
| Learning | how to, what is, why does, ideas | Usually do not bid in a small account. Content may serve these better. |
| Wrong fit | free, DIY, jobs, salary, course, template, used (if you sell new) | Add to negatives now. |
| Brand | the business name and product names | Separate campaign. |
| Competitor brand | other companies' names | Only by the user's decision, after checking trademark rules for the platform and country. |

Context matters. "Course" is wrong fit for a plumber and the core for a training company. Read each term as the business would.

## Match types in plain words

Platforms change how match types behave, so read the current help page before relying on details. The general ideas:

- **Exact:** shows for searches with the same meaning as the keyword. Most control, least reach.
- **Phrase:** shows for searches that include the meaning of the keyword, with words before or after.
- **Broad:** shows for searches the platform judges related. Most reach, least control. It relies on the platform's signals and on good conversion tracking to work well.

A practical rule many advertisers follow: start core ready-to-act terms on exact and phrase. Use broad only when conversion tracking is reliable, bidding is automated toward conversions, and someone will read the search terms report every week. Tell the user this is a judgement, not a law.

## Estimate cost before committing

Planner tools give a range of cost per click for the top of the page. Use the range to test whether the plan can work. All numbers below are hypothetical.

```text
expected clicks per month  = budget / cost per click
expected conversions       = clicks x conversion rate
expected cost per lead     = cost per click / conversion rate

Example: budget 1,500, cost per click 3.00 to 6.00, conversion rate 5%
clicks       = 250 to 500
conversions  = about 12 to 25
cost per lead = 60 to 120
```

If the owner can afford at most 50 per lead, this plan does not work at these assumptions, before a single click. Say so. Options are a narrower keyword set with higher intent, a better converting page, a higher value offer, or a different channel. The conversion rate is a guess until there is data. Ask the user for their site's real rate if they have one, and show the result for a low and a high guess.

## Build the sheet

Deliver keywords in a table the user can paste into a planning sheet:

```text
ad group | keyword | match type | intent bucket | landing page | notes
burst pipe | burst pipe repair | exact | ready | /emergency | core
burst pipe | emergency plumber burst pipe | phrase | ready | /emergency |
```

And a starting negative list in the same pass, grouped by theme (jobs, free, DIY, wrong service, wrong place). Negatives found now save money in the first week.

## Checks before handing over

- Every keyword has one ad group home and a page that answers it.
- No keyword is a bare single generic word ("plumbing", "shoes") unless the user accepts the cost of loose matching.
- Location words in keywords match where the business serves. Searches naming another city should not be bought by accident.
- Volume figures are labelled as estimates from a named tool and date, not as facts.
- The user knows which terms were left out and why, so they can bring them back.

The keyword list is a plan. Adding it to a live campaign spends money, so the agent waits for the user to approve the list and the budget first.
