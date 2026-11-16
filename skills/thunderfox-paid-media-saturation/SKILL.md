---
name: thunderfox-paid-media-saturation
description: "Use when checking ad fatigue, saturation, or ad budgets."
version: 1.0.0
author: Thunderfox
license: MIT
metadata:
  hermes:
    tags: [thunderfox, paid-media, meta-ads, saturation, creative-fatigue]
    category: ecommerce
---

# Paid-media saturation analysis

Use for questions such as "are my ads fatigued?", "are we saturating this audience?", or "where should budget go?". The general data rules are in your core instructions. Load `thunderfox-meta-ads` for Meta API details.

## Gather complementary evidence

One broad marketing report is not enough. Collect:

- **Campaign performance** for live campaigns. Use `meta_ads` with `{adAccount}/insights`, `level: campaign`, an explicit `time_range`, and the fields `spend, impressions, reach, frequency, clicks, ctr, cpc, cpm, actions, action_values`. Add `time_increment: 1` for a daily series.
- **Ad or creative level insights** when the question is about creative fatigue.
- **Campaign status.** Use `effective_status`, not recent spend, to say what is live right now.
- **Account-level daily figures** from `find_data` / `get_data`, as context only. Account totals cannot prove that a campaign is saturated.

Use the last 7 complete days unless the user asks for a different window, and compare them with the 7 days before.

## Saturation rules

- Call it saturation only when several signals agree for the **same campaign or creative** over time: frequency rising, reach flattening, CTR falling, CPC or CPM rising, and conversion rate or ROAS falling.
- Never conclude saturation from frequency alone or from account totals.
- An improving account-level CTR or CPM is reassuring, but it does not clear every campaign. Aggregates can hide one fatigued campaign.
- With only a few purchases or zero-revenue rows, ROAS conclusions are weak. Say so.

## Prospecting vs remarketing

Classify at ad-set level from the actual `targeting`, not from names:

- **Remarketing:** custom audiences built from site visitors, viewers, add-to-cart, engagement, or customer lists.
- **Prospecting:** broad, interest, or lookalike audiences, usually excluding purchasers.

Names are only a hint. If you have to rely on names, say the classification is low confidence. Label a campaign "mixed" when it contains both types.

## Recommend the smallest practical change

| Situation | Recommendation |
| --- | --- |
| Fatigue is isolated to one creative | Refresh that creative |
| Delivery quality changed but the creative held up | Adjust the audience or placement |
| Efficiency differs clearly and purchase volume is enough | Shift budget cautiously, as a test |
| Only account-level data is available | No broad budget change |

Give every recommendation an expected impact and effort. Treat percentage changes as tests, not optimal settings. Make changes only with the user's explicit yes (see `thunderfox-meta-ads`).

## Answer shape

- Recommendation or direct answer.
- What the data says: the metrics, period and grain.
- Your reasoning.
- Recommended changes, with impact and effort.
- Confidence, and the main gaps (missing dates, frequency, creative ids, or purchase counts).

In Slack, use a table only to compare ads, ad sets or campaigns on the same metrics, following the table rules in SOUL.md; otherwise use bullets.
