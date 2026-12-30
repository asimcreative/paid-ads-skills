---
name: shopping-feed-optimisation
description: Improves a product feed for shopping ads by fixing disapprovals, writing searchable product titles, filling identifiers and attributes correctly, matching prices and stock to the site, and adding custom labels so campaigns can split products by margin or performance. Use when someone asks "optimise my Google Shopping feed", "products disapproved in Merchant Center", "product title formula", "missing GTIN", "price mismatch", or runs shopping, product listing or catalogue ads.
license: MIT
---

# Shopping Feed Optimisation for Product Ads

In shopping and catalogue ads there are no keywords to bid on. The platform reads the product feed and decides which searches and viewers each product suits. The feed is the targeting, the ad copy and the product card at once. A clean, specific feed shows the right products to the right searches. A thin or wrong one wastes spend or never serves.

## Start with diagnostics

Open the merchant or catalogue diagnostics and export the issue list. Sort by number of products affected. Fix in this order:

1. **Account-level problems** (website not verified, missing return or shipping policy, misrepresentation flags). These can block everything.
2. **Disapprovals** on products that sell or should sell.
3. **Warnings** that limit performance, such as missing identifiers or weak images.
4. **Opportunities** such as extra attributes.

## Attributes that matter most

The exact attribute names and rules belong to each platform's product data specification; read the current version. These are the usual core fields and their traps:

| Field | Purpose | Common traps |
| --- | --- | --- |
| id | Stable unique ID per item | Changing IDs resets history. Keep them stable. |
| title | Main matching and display text | Vague names, internal codes, promotional words |
| description | Extra detail | Copying the title, adding prices or "sale" text |
| link | Product page | Page redirects, needs login, or shows another variant |
| image link | Main image | Watermarks, promotional overlays, placeholder images |
| price, sale price | Must match the page | Currency, tax handling by country, sale dates |
| availability | Must match the page | Feed says in stock, page says sold out |
| brand, GTIN, MPN | Product identity | Invented or reused GTINs; GTINs come from the manufacturer or the official numbering body |
| condition | New, refurbished, used | Leaving default "new" on used items |
| category / product type | Classification | Too general, or a category that does not fit |
| variant fields (colour, size, material) | Separate variant items | One item for all variants |
| custom labels | Your own grouping for campaigns | Left empty |

Never invent identifiers to clear a warning. If a product truly has no GTIN (handmade, custom), the specification usually explains how to mark it. Wrong identifiers cause worse problems than missing ones.

## Titles that get found

The title carries most of the matching. Put the words buyers search first, because titles are cut off on small screens. A common pattern by type:

```text
Apparel:      Brand + Product type + Gender + Key attribute + Colour + Size
Electronics:  Brand + Product line + Model + Key spec + Capacity or size
Home goods:   Brand + Product type + Material + Size + Colour
Parts:        Brand + Part name + Compatible model + Part number
```

Hypothetical example. Before: `Aurora 2 - Grey`. After: `Brandname Aurora 2 Wool Blend Throw Blanket 130 x 170 cm Grey`. Every word in the new title must be true for that item, and the title must match what the product page shows.

Check the search terms report for shopping campaigns. If buyers search "wool throw" and the title says "blanket", consider including both where it reads naturally.

## Keep site and feed in sync

Price and availability mismatches are a frequent cause of disapprovals and of a poor buyer experience.

- Update the feed at least as often as prices and stock change. Many shop platforms have an official integration or a scheduled fetch.
- Use structured product data on the product page if the platform supports reading it, so automated checks find the same price.
- Run sales with the sale price field and its dates rather than editing the main price.
- Check tax and shipping settings per country in the merchant account.

## Custom labels for smarter campaigns

Custom labels let the user group products for separate budgets and targets without changing the product data. Useful groupings:

- Margin band: high, medium, low. Lets low-margin items have a stricter return target.
- Performance: best sellers, products with clicks and no sales, products with no impressions.
- Season or launch: new arrivals, clearance, seasonal lines.
- Price band, if price changes buying behaviour.

Only create labels that a campaign will actually use. Write down the rules behind each label so they can be refreshed.

## Supplemental feeds and rules

If the shop system cannot change a field, a supplemental feed or feed rules in the merchant account can override it (for example, better titles or custom labels). Keep the primary data correct where possible; overrides can hide source problems that come back later.

## Check and hand over

- Spot-check ten products, including best sellers: does every field match the page?
- Re-run diagnostics after changes are processed and compare issue counts.
- Watch impressions and clicks per product group for two to four weeks after title changes. Title changes can shift which searches a product shows for.

Feed changes and new supplemental feeds change what ads show and where money is spent. The agent prepares the changes as a file or a list of rules and applies them only after the user approves.
