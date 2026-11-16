---
name: thunderfox-meta-ads
description: "Use to read or change Meta ads, budgets, or audiences."
version: 1.0.0
author: Thunderfox
license: MIT
metadata:
  hermes:
    tags: [thunderfox, meta-ads, facebook-ads, campaigns, audiences]
    category: ecommerce
---

# Working with Meta ads

`meta_ads(path, params, method)` calls the Meta Graph API on the brand's connected ad account. It is for things the stored datasets don't cover: live campaign and ad-set details, targeting, audiences, budgets, status, and custom insights queries.

## Analyse or change: decide first

- **Analysis** (performance, trends, ROAS, comparisons): start with `find_data` / `get_data`. Use `meta_ads` GET calls when you need campaign, ad-set, ad, or targeting detail the datasets don't have.
- **Change** (pause, enable, budget, create, delete): use `meta_ads` with POST or DELETE. Words like "meta", "ads" or "campaign" alone do not make a request a change.
- **Both:** do the analysis first. The analysis never authorises the change.
- **Unclear:** ask one short question.

## Changes need a clear yes

Before any POST or DELETE:

1. Tell the user exactly what will change: the object, its name, the current value and the new value.
2. Wait for an explicit yes in this conversation.
3. Prefer pausing or archiving to deleting.
4. After the call, read the object back to confirm the change took effect.
5. If the write failed or timed out, check whether it applied before trying again. Never retry blindly.

## Reading data correctly

- **Currency.** Read it first with `path: "{adAccount}"` and `params: {"fields": "currency"}`. Budgets are in minor units: `daily_budget: 2000` means 20.00.
- **Insights.** Use `{adAccount}/insights` with `level` (campaign, adset or ad), an explicit `time_range {"since", "until"}`, and only the fields you need. Numbers come back as strings. `actions` and `action_values` are lists of `{action_type, value}`.
- **Status.** `status` is the object's own switch. `effective_status` is whether it is actually running.
- **Live vs delivering.** Active is not the same as delivering. Only compare campaigns that had spend in the period, and say how many contributed.
- **Weighted averages.** Combine campaigns by weighting:
  - CPC = total spend / total clicks
  - CPM = total spend / total impressions × 1000

  Don't average the per-campaign values.
- **Paging.** When `graphResponse.paging.cursors.after` is present, call again with `after` set to that cursor. Do this until there is no next page before saying a list is complete.
- **Dropped fields.** A misspelled field can be dropped silently. Check that every field you asked for came back. If Meta rejects a field, remove it and retry once.
- **Audiences.** List them with `{adAccount}/customaudiences`. Use the fields `id, name, subtype, delivery_status, retention_days`, and follow paging. Keep duplicate names as separate audiences.

## Connection problems

If Meta isn't connected or the login expired, call `get_connect_link(provider="meta", intent="connect" | "renew")` and share the link. Never invent tokens or URLs.
