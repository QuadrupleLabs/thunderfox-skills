---
name: thunderfox-daily-sales-report
description: "Use for a daily sales report or yesterday's store numbers."
version: 1.0.1
author: Thunderfox
license: MIT
metadata:
  hermes:
    tags: [thunderfox, sales, daily-report, ecommerce, routines]
    category: ecommerce
---

# Daily sales report

Use when someone asks for the daily sales report, or how the store did yesterday. The scheduled daily sales update uses this too. Don't ask clarifying questions.

## Store and currency

First call `mcp__thunderfox__get_store_info` and read the store name, `currency_code` and `iana_timezone`. The account `currency_code` is authoritative. For every monetary metric, display and label the account `currency_code` only. Never display, inherit or preserve a row-level or provider `currency_code` that conflicts with the shop currency, and do not convert or guess an exchange rate.

## Data

Fetch yesterday's numbers with `mcp__thunderfox__get_data(dataset_id=64, timeframe="YESTERDAY")` (Sales Performance over Time). If the result is empty or unavailable, give a concise notice saying yesterday's report is unavailable and why, instead of the report. Never estimate missing numbers.

Use the returned `total_ad_spend` field for Ad Spend; do not sum or substitute another report's ad-spend rows. Calculate:

- conversion rate = orders ÷ sessions
- average order value = sales ÷ orders
- ad-spend percentage = ad spend ÷ sales
- sales-to-ad-spend ratio = sales ÷ ad spend
- returning-customer percentage = returning customers ÷ total customers

Preserve the returned business date, but use the shop account `currency_code` for all displayed money values.

## Report

Build exactly this Markdown body, with values filled in. Replace STORE with the store name and CURRENCY with the exact `currency_code` from `get_store_info`. Use double asterisks for bold; do not use underscores or italics anywhere:

```
**STORE Sales Performance Yesterday:**
:moneybag: **Sales:** CURRENCY X
:beverage_box: **Orders:** N
:busts_in_silhouette: **Sessions:** N
:barber: **Conversion Rate:** X% (derived: orders ÷ sessions)
:shopping_bags: **Average Order Value:** CURRENCY X (derived: sales ÷ orders)
:chart_with_upwards_trend: **Ad Spend:** CURRENCY X, equal to X% of sales
:money_mouth_face: **Sales-to-Ad-Spend Ratio:** Xx — this is a blended efficiency ratio, not platform-attributed ROAS.
:people_holding_hands: **Customers:** N total, including N returning customers — X% of customers.
```

Give only that body, without the code fence. Do not add a title, footer, separator or commentary.
