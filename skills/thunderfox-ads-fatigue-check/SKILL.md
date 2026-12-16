---
name: thunderfox-ads-fatigue-check
description: "Use for a daily Meta ads fatigue check across campaigns."
version: 1.0.2
author: Thunderfox
license: MIT
metadata:
  hermes:
    tags: [thunderfox, meta-ads, creative-fatigue, saturation, routines]
    category: ecommerce
---

# Meta ads fatigue check

Use when someone asks to check their Facebook or Meta ads for fatigue or saturation. The scheduled daily fatigue check uses this too. Don't ask clarifying questions. Load `thunderfox-paid-media-saturation` for the analysis rules and `thunderfox-meta-ads` for Meta API details.

## Read only

Use the connected Facebook Ads account through the `mcp__thunderfox__meta_ads` tool with GET calls only. No POST or DELETE, and no budget, pause, audience or creative changes. If Facebook Ads isn't connected or the login has expired, say so and stop.

## Gather

Call `mcp__thunderfox__get_store_info` and use the store timezone. Read the ad account currency and report money in it. Walk the live hierarchy in this order: campaigns, ad sets, ads, creatives. At every level check both `status` and `effective_status`, follow every paging cursor, and keep the parent-child mapping. Compare the latest 7 complete local-calendar days with the preceding 7 complete days.

## Signals

Check active objects for declining CTR, rising CPC, frequency above 3.5, and weakening delivery such as reach flattening or impressions declining while spend continues. Include conversion or ROAS deterioration when there is enough volume. Require meaningful delivery and several agreeing signals before calling a fatigue or saturation warning; frequency alone is not proof of audience saturation. When a campaign warning appears, retrieve and analyse ad-level daily data in this same run and name the ads and creatives driving it. Do not defer ad-level diagnosis. If a hierarchy level is unavailable, state the exact limitation. Never guess missing data.

## Answer

If no warning signals appear, reply with exactly one sentence saying so, and nothing else: no evidence, watch items, recommendations, limits or follow-up question. The user can ask for detail.

If a campaign or ad is saturated or materially fatigued, give a concise alert under 150 words:

**Warning in one sentence.**

_Why:_ exact comparison dates plus campaign, ad-set, ad and creative evidence.

_Recommendations:_ specific next steps, with impact, effort, confidence and limitations. State that these are recommendations only and no changes were made.

End with: _Would you like me to dive deeper into audience and placement drivers?_

Use Markdown with bold, italics and bullets; no tables. Do not analyse audiences, placements or root causes in this check.
