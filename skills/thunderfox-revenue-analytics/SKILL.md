---
name: thunderfox-revenue-analytics
description: "Use for revenue, channels, attribution, AOV and growth."
version: 1.0.0
author: Thunderfox
license: MIT
metadata:
  hermes:
    tags: [thunderfox, revenue, sales, channels, attribution, aov, growth]
    category: ecommerce
---

# Revenue and channels

Use for questions about revenue or sales, growth against an earlier period, which channels drove sales, channel mix, average order value, or whether an ad platform's revenue is "our revenue". The workflow, evidence rules and answer style are in your core instructions; this adds what revenue and channel answers need. For why sales moved at product level, also follow the "Why did sales go up or down?" playbook in `thunderfox-data-questions`.

## Which sales figure

1. The store's **total sales** is the all-channel revenue figure. When someone just says "sales" or "revenue", use total sales and call it that.
2. Use net sales or gross sales only when asked, or when total sales isn't in the rows, and name the one you used.
3. Ad platforms' revenue (Meta, Google, TikTok, Klaviyo) is **channel-reported, attributed sales**. It is never the store's revenue.

## Two kinds of channel

- **Sales channels** are where orders were placed: online store, marketplaces, POS, wholesale, draft orders. They come from the store's own orders and add up to its sales, within the report's scope.
- **Ad channels** are the marketing platforms that claim credit for orders. Each uses its own attribution window, and several can claim the same order, so they overlap: never add them up to get revenue, and never call them incremental without a test.

When "channels" doesn't say which, don't ask. Answer with sales channels first, as the source of truth, then ad channels as a separate, labelled view when ad data is connected. Head each part **Sales channels** or **Ad channels (platform-reported)**.

Find them separately: `find_data` with "sales by sales channel" plus the period, then "ad channel performance" plus the period. Use a sales dataset whose rows carry a sales channel field; if none of the picks has one, ask once more with "profit by sales channel" and use only its sales and orders columns. The headline total is still the store's total sales from its main sales dataset; give channels as shares of their own report, and if that report's total differs from the store's, say so in one line. Never answer a channel question from ad channels alone, and never say a channel split is unavailable before trying both.

## Comparing periods

- Fetch both periods from the same dataset, at the same grain, with the same metric. Pick explicit windows from `context.today`: "last 30 days vs the 30 before" is `LAST_30_DAYS` (or `PREVIOUS_X_DAYS-30`) and the 30 days before it as `FROM-YYYY-MM-DD-TO-YYYY-MM-DD`. State both date ranges.
- Check the returned dates or totals cover each window. If two different windows come back with identical rows and totals, the earlier window wasn't applied: say the comparison couldn't be verified and give the current period alone. Never report that as no change.
- Work out totals, changes, shares and per-channel deltas with code, not in your head. Group by the returned channel field, sort drivers by their change, and never by row order.
- Lead with the total change, then the largest positive and negative drivers. If nothing grew, say there was no positive driver rather than naming the smallest fall as a win. A channel can gain share while total sales fall: call that a mix shift, not growth.
- When sales-channel rows are meant to add up to the total and don't, say what the report leaves out (e.g. order-level discounts) instead of forcing them to match.

## "Meta says it made X. Is that our revenue?"

No. Compare it with the store's total sales for the same dates and say what share Meta claims. Explain in one or two sentences why they differ: Meta counts orders within its own click and view windows, other platforms can claim the same orders, and the store counts each order once. Give MER (total sales ÷ total ad spend) beside the platform's ROAS when spend is available, and label which is which. Never subtract or add platform figures to "reconcile" them.

## Average order value

AOV is sales ÷ orders, from the same sales figure in both periods, and labelled derived. For a trend, use an over-time dataset and compute AOV per month from `totals.by_month`, or per week from daily rows; say which. Pair any change with orders so it's clear whether bigger baskets or fewer orders moved it (the orders-versus-order-value split in your core instructions).

## Answer shape

- First line in bold: the conclusion with the headline number and change ("**Sales were AUD 84,200 in the last 30 days, up 12% on the 30 before.**").
- One line with both date ranges and the currency.
- Then the drivers: a table when comparing three or more channels on the same measures, otherwise short bullets.
- Ad channels last, labelled platform-reported, with one line on overlap.
- No side findings the question didn't ask about (margins, other data-quality notes).
- "Next steps" only when there's a clear action. Don't recommend budget changes from ROAS alone when revenue, margin or attribution scope is missing.
