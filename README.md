# Thunderfox skills

Skills that teach your AI agent how to use [Thunderfox](https://app.thunderfox.ai),
your marketing data assistant: answering questions about your store and ads,
the daily sales report, managing Meta ads, and checking ads for fatigue.

## Install

The easiest way: open Thunderfox, go to **Foxie → Your own agent**, copy the
instructions, and paste them into your agent. It sets everything up itself.

To do it by hand:

1. Add the Thunderfox MCP server, `https://app.thunderfox.ai/mcp` (HTTP, OAuth).
   In Claude Code:

   ```bash
   claude mcp add --transport http --scope user thunderfox https://app.thunderfox.ai/mcp
   ```

2. Install these skills for your agent (Claude Code, Codex, Cursor, and others):

   ```bash
   npx skills add QuadrupleLabs/thunderfox-skills -g
   ```

   In Claude Code you can also install them as a plugin:

   ```
   /plugin marketplace add QuadrupleLabs/thunderfox-skills
   /plugin install thunderfox@thunderfox
   ```

3. Connect to `thunderfox` and sign in to Thunderfox in the browser window that
   opens, or sign up if you don't have an account.

The `thunderfox-social-browsing` skill reads public Instagram, TikTok, YouTube
and Reddit data through the Thunderfox MCP server's `social_data` tool.

**For agents:** never sign in to Thunderfox yourself. Don't type email
addresses, passwords or codes, don't drive the sign-in page, and don't retry
in a loop. Start the MCP server's OAuth flow so the browser opens, or give the
user the sign-in link, then stop and wait for them to say they've signed in.

---

This repo is published automatically from Thunderfox's main repository. Changes
made here directly are overwritten.
