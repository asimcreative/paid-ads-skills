---
name: conversion-tracking-setup
description: Plans, installs and tests ad conversion tracking, defining primary and secondary actions, values, browser tags and server-side events with deduplication, offline import of qualified leads, consent handling and a reconciliation against real orders. Use when someone asks "set up conversion tracking", "Google Ads conversion tracking not working", "Meta pixel and CAPI", "my pixel is not firing", "conversions API setup", "track form leads in Google Ads", "conversions do not match my sales", or is launching ads on a new site.
license: MIT
---

# Conversion Tracking Setup for Ads

Automated bidding spends money chasing whatever you tell it is a conversion. If the signal is wrong, the platform gets very good at buying the wrong thing. This skill sets up tracking that counts the actions that matter, once each, with a value where possible, and then proves the numbers against the business's own records.

## Decide what counts

Write a conversion plan before touching any code. For each action:

| Action | Primary or secondary | Value | Count | Source |
| --- | --- | --- | --- | --- |
| Purchase | primary | order value, excluding tax and shipping if the user prefers | every | site event plus server event |
| Qualified lead (from CRM) | primary | estimated value per qualified lead | one per lead | offline import |
| Form submit | primary until qualified import works, then secondary | estimate | one | site event |
| Phone call over a set length | primary for call-driven businesses | estimate | one | call tracking |
| Add to cart, signup, page scroll | secondary | none | one | site event |

Primary actions feed bidding and the main conversions column. Secondary actions are observed but not optimised toward. A common mistake is marking everything primary, so the system learns that a newsletter signup is as good as a sale.

Ask the user what a lead is worth and whether they can send back which leads became customers. Optimising to qualified leads instead of raw form fills is often the biggest single improvement for lead businesses.

## Install the browser tag

- Use one tag manager container if the site has one, so tags live in one place and changes are versioned. Otherwise use the platform's direct install or the site platform's official integration.
- Fire the purchase event on the order confirmation, with the value, currency and order ID. Make sure it does not fire again on page refresh. The order ID lets platforms remove duplicates.
- For forms, fire on successful submission, not on button click. A click on a form with an error is not a lead.
- For checkouts or booking tools on another domain, follow the platform's cross-domain guidance, or the conversion is lost at the domain change.

The agent may write the tag configuration or the snippet, but editing a live site or publishing a tag manager container changes the business's site. Get the user's OK, and prefer a preview or staging step first.

## Add server-side events

Browser tags miss conversions when scripts are blocked, cookies are cleared or pages close early. Most large ad platforms offer a server-to-server option (often called a conversions API) or enhanced matching with hashed first-party data.

- Send the same event from the server with the same event name and a shared event ID, so the platform can deduplicate against the browser event. Without a shared ID, every sale may count twice. Some platforms deduplicate on the order or transaction ID instead of an event ID; read the platform's deduplication rules and send whichever key it uses.
- Hashed email or phone improves matching. Send them only when the privacy notice and consent cover it, and follow the platform's hashing format. Tell the user to confirm the legal side with whoever handles privacy for them.
- Check the platform's event quality or diagnostics panel after setup.

## Import offline conversions

For leads that close later, capture the click identifier the platform adds to the landing page URL (each platform has its own parameter name), store it with the lead in the CRM, and upload or sync the outcome when the lead qualifies or buys. Check the platform's upload window, since old clicks may be rejected. Test with a handful of real leads before relying on it. Uploading lead outcomes sends customer data to the ad platform, so the agent prepares the file or the sync settings and the user approves before the first upload.

## Consent and privacy

Where consent banners are required, tags must respect the visitor's choice. Several platforms offer a consent mode that adjusts tag behaviour and models some missing conversions. Rules differ by country; ask the user where their visitors are and who looks after their privacy compliance. Do not set tags to fire before consent where consent is required.

## Test before trusting

```text
[ ] place a real test order or lead with a marked name
[ ] the tag fires once, on the right page, with value and currency
[ ] the server event arrives and is deduplicated with the browser event
[ ] the conversion shows in the platform (allow for processing delay)
[ ] refreshing the confirmation page does not add a second conversion
[ ] declining consent changes tag behaviour as configured
[ ] the test order is cancelled or excluded from reports afterward
```

Use each platform's own testing tools (tag assistants, test event panels) as well as the real test.

## Reconcile with the business

After two to four weeks, compare platform conversions with backend orders or CRM leads for the same dates.

- Platforms usually report more than the backend when several platforms each claim the same sale, and sometimes less when consent or blocking hides users. Each platform also uses its own attribution window and model.
- A steady difference is workable: note the ratio and use backend numbers for business decisions.
- A sudden change in the ratio means something broke. Check the change history of the site, the tag manager and the ad account for that date.
- Recent days are always incomplete because conversions arrive after the click. Do not judge the last few days against older ones.

Write the final setup into a short tracking document: every action, its primary or secondary status, value, count setting, source, owner, and the date it was last tested. Retest after any site, checkout or tag manager change.
