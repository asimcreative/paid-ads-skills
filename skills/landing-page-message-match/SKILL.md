---
name: landing-page-message-match
description: Reviews the landing page behind an ad for message match, offer consistency, speed on a phone, form and checkout friction, trust, tracking and the ad platform's destination rules, and returns a scored list of fixes. Use when someone asks "why do my ads get clicks but no sales", "landing page for Google Ads", "improve my ad conversion rate", "high bounce rate from ads", "destination not working disapproval", or is choosing which page an ad should link to.
license: MIT
---

# Landing Page Review for Ads and Message Match

A click is a question: "Is this the thing I wanted?" The landing page has a few seconds to say yes. When ads get clicks and no conversions, the page is often where the money leaks. This skill checks the page as the person who clicked would see it, starting from the exact ad and search that brought them.

## Set up the review

- Get the ad (headline, description or creative, offer) and, for search, the top search terms that lead to this page. Review the page against those words, not in general.
- Open the page on a phone, on a normal mobile connection if possible. Check the device split in the account first; for many advertisers most clicks come from phones, and a desktop review misses the problems that matter.
- Note the conversion the page is meant to produce: call, form, booking, purchase.
- Get page data if available: conversion rate by device, bounce or engagement rate, and how far people scroll.

## Score the page

Score each item 0 (missing or broken), 1 (partly) or 2 (clear). The total matters less than the zeros, which are the fixes.

**Message match**
- The main heading repeats the promise of the ad in similar words. An ad for "same-day boiler repair" lands on a heading about boiler repair today, not a generic home page.
- The offer in the ad (price, discount, free trial, free quote) is visible without scrolling, with the same terms.
- The image shows the product or service the ad showed.

**Clarity**
- A first-time visitor can say what is offered, for whom, and what to do next, after five seconds.
- One main action. Several competing buttons or links out to the rest of the site dilute it. Removing the main navigation on a dedicated ad page is a common choice; decide with the user.
- Price or price range is stated, or the page says honestly how pricing works.

**Friction**
- The form asks only what is needed to take the next step. Each extra field costs some completions. Ask the user which fields their team truly uses.
- Phone number is tappable on mobile, if calls are wanted.
- Checkout does not force account creation, and shows delivery cost and time before the last step.
- No pop-up covers the content on arrival on mobile. The visitor came for the answer the ad promised, not a newsletter box.

**Trust**
- Real reviews, ratings, client logos, licences or guarantees, each true and current. Fake or borrowed proof breaks consumer law in many countries and breaks ad platform policies.
- Business name, contact details and, for sales, returns and privacy pages are easy to find.

**Speed and function**
- The page shows its main content quickly on a phone. Run a public page speed test and note the main issues it reports, usually large images, heavy scripts and slow servers.
- Every button and form works. Submit a test lead with a marked name and confirm it reaches the team.

**Tracking**
- The conversion tag fires on the real success state, once.
- Ad click parameters survive any redirects. Some redirects strip them and break attribution.

## Destination rules

Ad platforms reject ads whose destination does not meet their rules. Common causes are pages that do not load, redirect elsewhere, differ by device or location in ways that hide content from reviewers, ask for downloads without warning, or make claims the ad does not. Read the platform's destination policy for the full list. Never set up a page that shows reviewers something different from users; this is treated as a serious violation and can end the account.

## Pick the right page

Sometimes the fix is a different page, not a new one.

| Search or ad intent | Better destination |
| --- | --- |
| A specific product or model | That product page, not the category or home page |
| A service in a place | The service page for that place, with the local phone number |
| Price comparison | A page with prices or a clear price explanation |
| A problem ("no hot water") | A page that names the problem and the fix |
| Brand name | Home page or the most useful entry point |

## Report

```text
Page: <url>    Ad group or ad set: <name>    Device reviewed: <phone model or viewport>
Score: <total> / <max>
Zeros (fix first):
1. <item> - what the visitor sees - suggested fix
Ones (improve next):
- ...
Test lead: submitted at <time>, received by <who>? yes / no
Speed test: main issues reported
```

Then propose one change to test first, the one most likely to move conversions for this traffic, and how to measure it (see the ad-creative-testing skill for test method). Editing the live site belongs to the user or their developer. The agent may draft new copy or a page outline, and changes nothing on the site without the user's OK.
