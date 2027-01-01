# Paid Ads Skills: 19 agent skills for running PPC and paid social ads, from Google Ads keywords and ad copy to Meta ads targeting, conversion tracking, budgets and weekly optimisation

**Paid Ads Skills is a free, open-source collection of 19 agent skills for PPC and paid social: planning, running and fixing Google Ads, Microsoft Ads, Meta (Facebook and Instagram) and other ad campaigns. They cover account audits, keyword research and negative keywords, ad copy and creative, audience targeting, bidding strategy, budgets and break-even ROAS, conversion tracking, shopping feeds, retargeting and weekly optimisation. Each skill is a SKILL.md file in the open Agent Skills format, so it works in Claude Code, Codex, Cursor and other agents.**

[![CI](https://github.com/asimcreative/paid-ads-skills/actions/workflows/ci.yml/badge.svg)](https://github.com/asimcreative/paid-ads-skills/actions/workflows/ci.yml) [![Skills: 19](https://img.shields.io/badge/skills-19-0c6b4e.svg)](#all-19-skills) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

**[Browse and search the skills on the website](https://asimcreative.github.io/paid-ads-skills/)**

If these skills save you time, a ⭐ star on GitHub helps other people find them.

> **Note:** These skills help plan and review ad campaigns. They do not promise any result, and ad spend can be lost. Advertising policies, privacy and consent rules and consumer law differ by platform and country and change over time; check the current official pages and ask a qualified advisor where legal questions arise.

## Install

Choose skills from a list, for any supported agent (needs Node.js 22 or newer):

```bash
npx skills add asimcreative/paid-ads-skills
```

Install one skill by name:

```bash
npx skills add asimcreative/paid-ads-skills --skill ad-account-audit
```

In Claude Code, add the marketplace once, then install the plugin:

```text
/plugin marketplace add asimcreative/paid-ads-skills
/plugin install paid-ads-skills@paid-ads-skills
```

To install by hand, copy a folder from `skills/` into your agent's skills folder, for example `.claude/skills/`.

## All 19 skills

| Skill | What it does |
| --- | --- |
| [ad-account-audit](skills/ad-account-audit/SKILL.md) | Audits an existing search or social ad account to find wasted spend, broken tracking, risky settings and structure problems, then ranks the fixes by money at stake. |
| [ad-budget-planner](skills/ad-budget-planner/SKILL.md) | Works out an ad budget from the business's margins, using break-even cost per sale, break-even ROAS, lead-to-customer rates and a test budget big enough to learn from, then splits it into daily campaign budgets with pacing checks. |
| [ad-creative-testing](skills/ad-creative-testing/SKILL.md) | Designs and reads tests of ad copy and creative on search and social platforms, with one clear hypothesis, a fair budget split, a sample size worked out before launch, decision on cost per result rather than clicks, and a written verdict even when the answer is no difference. |
| [ad-policy-disapproval-fix](skills/ad-policy-disapproval-fix/SKILL.md) | Works through a disapproved ad, limited ad, rejected product or restricted account by reading the exact policy reason, finding the cause in the ad, page or feed, fixing it honestly and preparing a review request or appeal for the user to submit. |
| [ads-performance-report](skills/ads-performance-report/SKILL.md) | Builds a weekly or monthly paid ads report for an owner or client that leads with business results, compares against targets and the right previous period, explains attribution gaps and conversion delay, and ends with decisions. |
| [audience-targeting-plan](skills/audience-targeting-plan/SKILL.md) | Plans who a social or display campaign reaches, from broad and interest audiences to lookalikes and customer lists, with exclusions, locations, overlap checks and the privacy rules for uploaded data. |
| [bidding-strategy-choice](skills/bidding-strategy-choice/SKILL.md) | Chooses a bid strategy for search and social campaigns, from manual bids and maximise clicks to target cost per action, target ROAS, cost caps and bid caps, based on conversion volume, tracking quality and value data, and plans safe target changes. |
| [campaign-launch-checklist](skills/campaign-launch-checklist/SKILL.md) | Runs the pre-launch check for a new search or social ad campaign, covering naming conventions, tracking links and UTM tags, targeting, budgets, schedule, ads, landing pages, conversion goals, billing and the first 72 hours of monitoring, so nothing goes live by mistake. |
| [conversion-tracking-setup](skills/conversion-tracking-setup/SKILL.md) | Plans, installs and tests ad conversion tracking, defining primary and secondary actions, values, browser tags and server-side events with deduplication, offline import of qualified leads, consent handling and a reconciliation against real orders. |
| [landing-page-message-match](skills/landing-page-message-match/SKILL.md) | Reviews the landing page behind an ad for message match, offer consistency, speed on a phone, form and checkout friction, trust, tracking and the ad platform's destination rules, and returns a scored list of fixes. |
| [negative-keyword-mining](skills/negative-keyword-mining/SKILL.md) | Reviews a search terms report to find searches that waste money, groups them by repeated words, chooses the right level and match type for each negative, and checks that no negative blocks a keyword the user wants. |
| [performance-drop-diagnosis](skills/performance-drop-diagnosis/SKILL.md) | Diagnoses a sudden drop in ad results or jump in cost by first checking whether the drop is real, then reading the change history, splitting the numbers into impressions, click-through, cost per click, conversion rate and order value, and segmenting until the cause is found. |
| [retargeting-campaigns](skills/retargeting-campaigns/SKILL.md) | Sets up retargeting (remarketing) for site visitors, cart abandoners, video viewers and past customers, with segments by recency and intent, frequency limits, exclusions, policy limits on sensitive topics and a holdout test to see if the sales are really extra. |
| [search-ad-copy](skills/search-ad-copy/SKILL.md) | Writes responsive search ads and their assets so each headline and description works on its own and in any combination, stays within character limits, matches the search and makes only claims the business can prove. |
| [search-campaign-structure](skills/search-campaign-structure/SKILL.md) | Designs the structure of a search ads account, deciding how to split campaigns by budget, location and goal, how to group keywords into ad groups that one ad and one page can serve, and which settings each campaign needs. |
| [search-keyword-research](skills/search-keyword-research/SKILL.md) | Builds a keyword list for search ads from the customer's own words, sorts terms by buying intent, picks match types, estimates cost from planner ranges and starts the negative list at the same time. |
| [shopping-feed-optimisation](skills/shopping-feed-optimisation/SKILL.md) | Improves a product feed for shopping ads by fixing disapprovals, writing searchable product titles, filling identifiers and attributes correctly, matching prices and stock to the site, and adding custom labels so campaigns can split products by margin or performance. |
| [social-ad-creative](skills/social-ad-creative/SKILL.md) | Plans and briefs ads for social feeds and short video placements, choosing angles, opening hooks, formats and safe zones, and writing primary text and headlines that stop the scroll without misleading. |
| [weekly-ads-optimisation](skills/weekly-ads-optimisation/SKILL.md) | Runs a weekly optimisation routine for live search and social campaigns in a fixed order, from tracking and pacing to search terms, bids, creative fatigue and landing pages, with rules for when not to change anything and a change log. |

## Good skills to try first

| Your problem | Skill |
| --- | --- |
| I spend money on Google Ads every month and do not know where it goes. | [ad-account-audit](skills/ad-account-audit/SKILL.md) |
| How much can I afford to pay for a sale or a lead? | [ad-budget-planner](skills/ad-budget-planner/SKILL.md) |
| My ads show for searches that have nothing to do with my business. | [negative-keyword-mining](skills/negative-keyword-mining/SKILL.md) |
| The ad platform says I got 300 sales but my shop shows 180. | [conversion-tracking-setup](skills/conversion-tracking-setup/SKILL.md) |
| My ads get clicks but nobody buys or fills in the form. | [landing-page-message-match](skills/landing-page-message-match/SKILL.md) |
| My cost per lead doubled this week and I do not know why. | [performance-drop-diagnosis](skills/performance-drop-diagnosis/SKILL.md) |

## Who it is for

For small business owners who run their own ads, freelancers and agency staff who manage accounts for clients, and marketers who inherit an account and need to know what is going on. You get skills that work out what you can afford to pay for a sale, set up tracking you can trust, build campaigns that are easy to read, cut wasted spend from search terms, test creative fairly, and report results honestly against real sales. The skills plan and check; they never change budgets, launch campaigns or upload data without your approval.

## How a skill works

1. The agent sees only the name and description of each installed skill.
2. When your request matches a description, the agent loads the full instructions.
3. The agent follows the steps, checks the result, and tells you what it did and what it could not check.

You can also name a skill yourself: "Use the ad-account-audit skill."

## What is in each skill

- **A clear trigger:** the situations and the words people use when they need it.
- **The order of work:** what to find out first and what to do next.
- **Known traps:** the mistakes that cause real problems.
- **Proof:** how to check that the result is right.
- **Limits:** what needs your decision or approval, and what the agent must not guess.

## Quality checks

`npm test` runs on every change. It checks the format of every skill, every relative link, the syntax of code samples, filler wording and promises that cannot be kept, and how much text any two skills share. It cannot prove that advice fits your situation, so review what your agent does.

## FAQ

### How much should I spend on Google Ads or Facebook ads?

Start from what a customer is worth, not from a round number. Work out your break-even cost per sale from order value and gross margin, then set a budget that can buy enough conversions for the platform to learn, with a fixed test amount and a stop rule you can afford to lose.

### What is a good ROAS?

It depends on your margin. Break-even ROAS is one divided by your gross margin, so a business with a 40% margin breaks even at a ROAS of 2.5 on the first order, and needs more than that to make a profit.

### Why do Google Ads and Meta conversions not match my sales?

Each platform counts the conversions it believes it caused, with its own attribution window, so several platforms often claim the same sale. Consent choices and blocked tracking can also hide some conversions. Judge profit with total ad spend against sales from your own backend.

### What are negative keywords in Google Ads?

Negative keywords stop your search ads from showing for searches that contain certain words, such as jobs or a service you do not offer. You find them in the search terms report and add them at the account, campaign or ad group level after checking they do not block keywords you want.

### Should I use broad match keywords?

Broad match can work when conversion tracking is reliable, bidding is automated toward conversions and someone reads the search terms report every week. Without those, start your core keywords on exact and phrase match.

### How long should I run an ad A/B test?

Decide before launch: at least one full week, and until each version has the number of conversions you set in advance. Stopping as soon as one version looks ahead produces many false winners.

### What are agent skills?

An agent skill is a folder with a SKILL.md file: a short description that says when it applies, and instructions for doing one kind of task well. The agent reads the full instructions only when your request matches the description.

### Which tools can use these skills?

Any agent that supports the open Agent Skills format, including Claude Code, Codex, Cursor and GitHub Copilot. The files are plain Markdown, so you can also paste one into any chat assistant.

### Are these skills free for commercial work?

Yes. The MIT license covers personal, client and commercial use.

### Can I suggest or fix a skill?

Yes. Open an issue or a pull request at https://github.com/asimcreative/paid-ads-skills. Corrections with a source are the most welcome.

## See also

- [web-dev-skills](https://github.com/asimcreative/web-dev-skills): 410 agent skills for web developers
- [More open-source projects by the author](https://github.com/asimcreative)

If a skill saved you time, a star helps other people find it.

## License and author

[MIT](LICENSE). Made by [Muhammad Asim Saleem](https://www.asimsaleem.dev), a full-stack developer from Karachi, Pakistan.
