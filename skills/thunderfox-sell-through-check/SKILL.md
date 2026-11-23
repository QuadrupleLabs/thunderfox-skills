---
name: thunderfox-sell-through-check
description: "Use to find advertised products at risk of stocking out."
version: 1.0.0
author: Thunderfox
license: MIT
metadata:
  hermes:
    tags: [thunderfox, inventory, sell-through, stock-risk, meta-ads]
    category: ecommerce
---

# Sell-through check

Use for questions such as "are we advertising anything that's about to run out?", "what stock should I worry about?", or a request to run the sell-through check. It checks the store's inventory against the Meta ads that are live right now. Diagnose and recommend; don't change ads in this check. Load `thunderfox-meta-ads` for Meta API details.

Run the combined inventory and Meta check straight away. Don't ask which mode to run or whether to include ads. Only run inventory alone if the user asks for that.

## Period

Use the period the user names. Otherwise use the last 30 days: `timeframe="SINCE-<today minus 30 days>"` for inventory, and the same start date to yesterday as the Meta `time_range`. Never use month to date: early in a month it has too few days for a reliable sales pace.

## Gather

1. **Inventory.** Call `find_data` for sell-through by product variant and fetch the primary with `get_data`, reading every page. Check it has current quantity, units sold, sell-through and estimated days of inventory, and note its `as_of`.
2. **Live Meta ads.** Use `meta_ads` GET calls:
   - `{adAccount}/ads` with `effective_status` ACTIVE, and the fields `id, name, campaign{name}, adset{name}, creative{object_story_spec, asset_feed_spec, product_set_id}`. Follow every paging cursor.
   - `{adAccount}/insights` at `level: ad` for the same period, with `ad_id, spend, actions, action_values`. Follow every paging cursor.
   - Join insights to the live ads on `ad_id`. Insight rows with no live ad are past delivery, not live exposure.
   - Total spend, purchases and purchase value with code, over the live ads only, and report those totals.
   - If a tool saves a large response to a file, read the whole file. Don't re-request the page or rely on a truncated preview.
3. If Meta isn't connected or its login expired, still report the inventory risks, say the ad exposure couldn't be checked, and share `get_connect_link(provider="meta", intent="connect" | "renew")`. Never report a finished check without either Meta evidence or that limitation.

## Classify stock

| Level | Rule |
|---|---|
| Critical | Quantity is 0, or 14 days of inventory or fewer |
| High | 15–30 days |
| Watch | 31–60 days |
| Healthy | Over 60 days |
| Unknown | No sales pace, an invalid days figure, or too little data |

- Zero quantity is a stockout, even when sell-through shows 100%.
- Positive stock with no sales and a zero days figure is Unknown, not a stockout.
- A zero-stock variant with no recent sales may be discontinued or dormant. Report it separately from stockouts with real demand.

## Match ads to products

Use the strongest evidence available, in this order:

1. **Exact:** a catalog, product or content ID that resolves to the variant.
2. **Exact:** the ad's landing page is that product's page. Read the link from `link_data.link`, then `video_data.call_to_action.value.link`, then `template_data.link`, exactly as returned.
3. **Exact:** an unambiguous product or variant name in the ad.
4. **Family-level:** the ad or creative name, or a collection or sale landing page, only points to a product range (e.g. "bedding", "bundles", "sale").
5. **Broad:** a catalog ad with a homepage or `{{product.name}}` destination, or no link returned. Say the destination wasn't exposed; don't claim the ad has none.

Never turn a family-level or broad match into a claim about a specific variant. Raise a Critical or High variant to the top when an exact match proves it's advertised. Report risks with no matching ad separately.

## Answer

Lead with one recommendation. Then:

1. **Act now:** at most 3 Critical or High advertised variants, with stock, days of inventory, sell-through and the match level in brackets: (exact), (family-level) or (broad). Use a table when there are two or more.
2. **Everything else in one line:** "+N more at risk", naming at most two fast-selling variants with no matching ad. No extra sections.
3. **Evidence:** one line with the period, the inventory `as_of`, the number of variants checked, live Meta ads with spend, purchases and attributed purchase value in the store currency, and the strongest match.
4. **Next steps:** at most 3, such as excluding low-stock variants from catalog ads, redirecting a landing page to an in-stock alternative, or replenishing the lowest-cover variants first.

Stay under 180 words, not counting the table and buttons, unless the user asks for detail. Offer the full list as a follow-up button instead of writing it out. No methodology, full SKU lists, every ad name, healthy stock, or side findings about unrelated ads. Purchase value over spend is attributed efficiency, not profit.

Only recommend pausing or redirecting an ad when an exact match supports it. Only offer changes you can see how to make: if a catalog ad's product set isn't visible, say what to check instead of offering to edit it. Any change goes through `thunderfox-meta-ads` and needs the user's explicit yes; never say an ad was paused unless the change was made and read back.
