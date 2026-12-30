---
name: negative-keyword-mining
description: Reviews a search terms report to find searches that waste money, groups them by repeated words, chooses the right level and match type for each negative, and checks that no negative blocks a keyword the user wants. Use when someone asks "which negative keywords should I add", "negative keyword list for Google Ads", "clean up my search terms", "my ads show for irrelevant searches", "search term report review", or sees spend on searches with no sales.
license: MIT
---

# Negative Keyword Mining from the Search Terms Report

The search terms report shows what people actually typed before clicking. It is the most direct evidence of wasted spend in a search account. This skill turns that report into a short, safe list of negatives. Safe matters: one careless negative can switch off a campaign's best traffic, and the damage is silent because blocked searches simply stop appearing.

## Get the right report

- Export search terms with impressions, clicks, cost, conversions and conversion value, for at least 30 days, longer for small accounts. Include campaign, ad group and the keyword that matched.
- Note that the report does not show every search. Platforms hide low-volume terms for privacy, so some spend has no visible term. Say this to the user so they do not expect every cent to be explained.
- Get the current negative lists too, at account, list, campaign and ad group level, so new negatives do not duplicate or conflict with old ones.
- Ask the user what the business does not sell or serve. This is the single best filter.

## Read single terms first

Sort by cost, highest first. For each term with real spend, decide one of four things:

1. **Good fit, converting.** Leave it. If it is not already a keyword, consider adding it as one.
2. **Good fit, not yet converting.** Leave it unless spend is past the user's threshold. A common threshold is one to two times the target cost per conversion with zero conversions. The user sets it.
3. **Wrong fit.** Negative it, whatever the spend. A search for "plumber jobs" will never be a customer, so there is no need to wait for proof.
4. **Unclear.** Do not guess. List it for the user to decide.

## Then find repeated words

Single terms miss patterns. A word like "free" may appear in 200 different searches that each cost little. Split every search term into words and pairs of words, then add up cost and conversions per word. Words with high total cost and no conversions are candidates for a broad or phrase negative that covers all of them at once.

This small script reads a CSV with columns `term,cost,conversions` and prints the costliest words and pairs with no conversions. Run it only on an export the user has given you.

```js
import { readFileSync } from 'node:fs';

const rows = readFileSync(process.argv[2], 'utf8').trim().split('\n').slice(1);
const totals = new Map();
for (const row of rows) {
  const [term, cost, conv] = row.split(',');
  const words = term.toLowerCase().split(/\s+/).filter(Boolean);
  const grams = new Set(words);
  for (let i = 0; i < words.length - 1; i++) grams.add(`${words[i]} ${words[i + 1]}`);
  for (const g of grams) {
    const t = totals.get(g) ?? { cost: 0, conv: 0, terms: 0 };
    t.cost += Number(cost); t.conv += Number(conv); t.terms += 1;
    totals.set(g, t);
  }
}
const wasted = [...totals].filter(([, t]) => t.conv === 0).sort((a, b) => b[1].cost - a[1].cost);
for (const [gram, t] of wasted.slice(0, 40)) console.log(`${gram}\t${t.cost.toFixed(2)}\t${t.terms} terms`);
```

Save it as a file ending in .mjs and run it with Node, passing the CSV path. Words or pairs that appear in any converting search are left out on purpose, so "free" will not show if "free quote" converted. The script is simple on purpose: it assumes no commas inside search terms and plain numbers in the cost column (no currency symbols or thousands separators). If the export has quoted fields, clean it first or use a proper CSV reader. Treat its output as a shortlist to read, never as a list to upload.

## Choose the level

| Level | Use it for | Example |
| --- | --- | --- |
| Shared account list | Words that are wrong for the whole business | jobs, salary, course, DIY (and "free" only if no wanted search such as "free quote" contains it) |
| Campaign | Words wrong for this campaign but right elsewhere | "installation" in the repairs campaign |
| Ad group | Steering a search to the better ad group | add "tankless" as a negative in the general water heater group so it goes to the tankless group |

Steering negatives (the last row) keep each search with the ad and page written for it. They are useful but easy to overdo. Add them when the search terms report shows a term landing in the wrong group.

## Choose the match type of the negative

Negative match types do not behave like positive ones. In major platforms, negatives generally do not expand to close variants, plurals or misspellings the way positive keywords do. Check the platform's current help page, then plan for it:

- **Broad negative** (`free`, `free template`): blocks searches that contain all of its words, in any order. Add plurals and spellings separately if needed.
- **Phrase negative** (`"used cars"`): blocks searches containing those words in that order.
- **Exact negative** (`[cheap plumber]`): blocks only that exact search. Use it to remove one bad search while keeping its neighbours.

## Check for conflicts before adding

For every proposed negative, test it against the active keyword list. A negative that matches a keyword blocks that keyword completely. Common traps:

- A broad negative of a single word that also appears in a converting keyword ("repair" negated in an account that sells repairs).
- A word that is bad in one meaning and good in another ("free" is bad, but "free quote" may be the user's best converting search).
- Location words: negating a city name blocks searches the user may serve.
- Brand names of products the user resells.

## Deliver the list

```text
Negative | match type | level | reason | cost in period | conflicts checked
jobs | broad | shared list | job seekers | 84.20 | yes, none
"free template" | phrase | shared list | wants free file | 41.00 | yes, none
[boiler repair course] | exact | campaign: repairs | training seeker | 12.50 | yes, none
```

Also list the "unclear" terms for the user's decision and any terms worth adding as keywords. Uploading negatives changes live campaigns, so the agent waits for the user to approve the list. After adding, check the same report a week later to confirm traffic on good terms did not drop.
