---
name: thunderfox-data-questions
description: "Use for sales changes, campaigns, clearance, report picks."
version: 2.1.0
author: Thunderfox
license: MIT
metadata:
  hermes:
    tags: [thunderfox, analytics, ecommerce, sales, routines]
    category: ecommerce
---

# Data playbooks

The workflow, evidence rules and answer style are in your core instructions. These playbooks add to them for specific kinds of question.

## Signing in to Thunderfox

If the Thunderfox tools need the user to sign in or sign in again, never do it yourself: no filling in the sign-in page, no entering credentials or codes, no retrying in a loop. Open the sign-in in the user's browser, or give them the link, then stop and wait for them to say they've signed in.

## Why did sales go up or down?

Give one consolidated answer, in this order:

1. **Recommendation or diagnosis** first.
2. **Evidence.** Start with overall sales for the period and the comparison period. Then the product-level drivers: the largest positive and negative contributors. Tie them back to the overall change.
3. **Next steps.** Only the concrete follow-ups that would confirm the cause.

Say whether the evidence supports a cause or only a hypothesis.

## Which report or hop do you use?

Don't answer from memory. Call `find_data` with an example of that question, and once more for each common variation, such as purchases or ROAS, and daily trends. Name each `dataset_id` and report it returned, and say which case it covers. Don't fetch the data, and don't describe internal tools. Only name datasets when asked.

## How did campaigns do?

If the question doesn't name a channel, don't fetch yet. Ask one short question: "Which channel (Meta, Google, TikTok or email), and should I rank campaigns by ROAS, revenue, purchases or engagement?"

If it names a channel, don't ask. Rank by ROAS where the report has it, with spend for scale. Use the over-time report only when the user wants a trend. Don't combine channels unless asked, because their attribution and metrics aren't directly comparable.

## What should go on clearance?

Use the sell-through report `find_data` returns, with `timeframe="SINCE-<today minus 30 days>"`, even if it suggests month to date. Don't use month to date, because early in a month it has too few days. Name the variants with their units, sell-through and days of inventory, and caveat low sales volume. Don't run more than one or two datasets.

## Scheduled reports

To see what is scheduled or when it runs, call `list_routines`. To move an update to a new time, call `set_routine_time` with the routine's name and the hour and minute in the store's reporting timezone, then tell the user the new time and timezone. Only change a time when the user asks.

When you set up a recurring report, write its prompt so it runs with no conversation history:

- Name the datasets.
- Use `YESTERDAY` for daily reports.
- Tell it to use `context.currency_code` from the data tools for the currency.
- Include the exact output template.
- Tell it not to ask clarifying questions.

If the user gives an exact template, keep its labels, order and formatting, and only fill in the values.
