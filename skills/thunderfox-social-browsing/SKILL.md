---
name: thunderfox-social-browsing
description: "Use for public Instagram, TikTok, YouTube or Reddit data."
version: 2.0.0
author: Thunderfox
license: MIT
metadata:
  hermes:
    tags: [thunderfox, social, instagram, tiktok, youtube, reddit, competitors, sentiment]
    category: ecommerce
---

# Browsing public social media

`mcp__thunderfox__social_data(tool, params)` reads public social data: profiles, recent posts and videos, comments, and searches. It returns `{tool, result, lookups_left_today}`, or an error in one line saying why (pass that on in plain words).

## When to use it

- A competitor's or brand's social presence: followers, how often they post, what's getting engagement.
- Recent posts, reels or videos from a brand or creator account.
- Social buzz and customer sentiment about a brand, product or category: comments, Reddit threads, TikTok and YouTube videos.
- Trends in a category (e.g. what's being posted about "linen bedding" this month).

Never use it for the brand's own sales, orders, customers or ad results. Those come only from the data tools.

## Tools

| `tool` | `params` (first one required) |
|---|---|
| `instagram/profile` | `handle` |
| `instagram/posts` | `handle`, `limit` (1-36, default 12; takes about a minute) |
| `instagram/reels` | `handle`, `limit` (1-12), `cursor` |
| `instagram/comments` | `post` (URL or shortcode), `limit` (1-50) |
| `tiktok/profile` | `handle` |
| `tiktok/videos` | `handle`, `limit` (1-10) |
| `tiktok/video` | `video` (URL or id) |
| `tiktok/search` | `query`, `limit` (1-20), `postedWithin` (yesterday, this-week, this-month, last-3-months, last-6-months), `sortBy` (relevance, most-liked, date-posted) |
| `tiktok/comments` | `video`, `limit` (1-20) |
| `youtube/channel` | `channel` (@handle, URL or UC... id) |
| `youtube/channel-videos` | `channel`, `limit` (1-10) |
| `youtube/search` | `query`, `limit` (1-10) |
| `youtube/video` | `video` |
| `youtube/comments` | `video`, `limit` (1-20) |
| `reddit/search` | `query` (a few keywords; every word must match), `limit` (1-10), `postedWithin` (yesterday, this-week, this-month, this-year, all-time; default the past month) |
| `reddit/post` | `post` (URL or id) |
| `reddit/comments` | `post`, `limit` (1-25) |
| `reddit/subreddit-posts` | `subreddit`, `sort` (hot, new, top), `limit` (1-25), `postedWithin` (with top) |

Example: `mcp__thunderfox__social_data(tool="instagram/profile", params={"handle": "gymshark"})`.

Handles can be a username, `@username` or a profile URL. If you don't know a brand's handle, find it with `brave_web_search` first (or the profile files), rather than guessing.

## Rules

1. **This tool only.** Social data comes only from `mcp__thunderfox__social_data`. Never call Monid or any other social data service from the terminal or code, never look for API keys, and never sign up, pay, top up or buy credit anywhere. If a request needs something this tool doesn't have (Facebook, X/Twitter, LinkedIn, Amazon reviews, ad libraries, paid data), say it isn't available here, even if the user offers to pay, and use `brave_web_search` where it helps.
2. **Few calls.** At most 5 calls per question. Each workspace has a small daily allowance (`lookups_left_today`), and Monid's free quota is shared by every Thunderfox workspace. Prefer a profile call over pulling posts when followers are all that's asked.
3. **No retry loops.** If a call says a limit is used up, Monid didn't answer, or it took too long, don't call again for that question. Answer with what you have and say social data isn't available right now.
4. **Brands, not people.** Look up businesses, products and public brand or creator accounts. Never profile private individuals or collect anyone's contact details, emails or work history.
5. **Cite.** Name the platform and link the profile, post or video URL for each figure, and say the figures are public counts as of today.
6. **Not found** means the account is private, doesn't exist, or the handle is wrong. Say so; don't guess numbers.

## Playbooks

**Competitor snapshot.** Read `/home/node/company/industry-profile.md` for the competitors if it exists, or ask which ones. For up to 3 competitors: the profile on the platform that matters most to the brand (followers, posts), then recent posts or videos for the one or two the user cares about most. Compare follower counts, posting frequency and engagement (likes and comments per post, worked out from the posts returned). Pricing and positioning come from `brave_web_search`, not from this skill.

**Customer sentiment.** Ask for the product or brand if it isn't clear. Search Reddit (`reddit/search`) and TikTok or YouTube for it, then read comments on the one or two most relevant posts or videos. Summarise what people love and what they complain about, each with an example and its link, and say how many posts and comments it's based on. Amazon reviews aren't available here.

**Trend check.** `tiktok/search` with `postedWithin` and `sortBy=most-liked`, or `reddit/search`. Report what's getting views or engagement, with links, and how many results it's based on.
