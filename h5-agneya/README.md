# H5 Agneya Dashboard for Claude

Ask Claude about your H5 Agneya dashboard in plain words: how much your apps and websites spent and earned, the profit and ROI of each Google Ads, Meta and Snapchat campaign, which campaigns lose money, and which UTM text to use. If your admin allows it, Claude can also pause or start a campaign, or change its daily budget or target cost (CPI), but only after it shows you the exact change and you say yes.

This plugin is for members of an H5 Agneya dashboard. You need a dashboard account to use it.

## What is inside

- **Connector** `https://h5dash.agneya.io/api/mcp`: 9 tools that read your dashboard data and 2 tools for campaign changes (check first, then apply).
- **Skills**:
  - `daily-report`: one day's spend, earnings, profit and ROI per app, with the best and worst campaigns.
  - `losing-campaigns`: campaigns that lose money over the last full days, with a suggestion for each. Changes nothing.
  - `change-campaign`: the safe way to pause, start, or change a budget or CPI, one campaign at a time, with your yes first.
  - `setup-help`: UTM text, new campaigns and websites, missing earnings.

## How to use

Install in Claude Code with:

```
/plugin install h5-agneya --marketplace kaushikgodhani/h5-agneya-claude-plugin
```

In Claude (claude.ai or the desktop app), add it from the plugin directory or with Customize → Plugins → Add.

1. After installing, connect it: Claude opens the dashboard's sign-in page. Sign in as always and press **Allow**.
2. Ask, for example: "How did yesterday go?", "Which campaigns lost money this week?", "Pause campaign 123456".
3. To end the connection, press **Disconnect** in the dashboard: Settings → Claude.

Campaign changes are off until an admin allows them for you (Settings → Claude → Members) and you allow them on your connection. The dashboard itself enforces the limits: a highest daily budget per campaign and a number of changes per day. Pausing, a lower budget and a lower target cost always pass. Snapchat campaigns and campaign creation are not possible through Claude.

## Your data

- The connector shows Claude only what you can already see in the dashboard: names and numbers of your apps, websites and campaigns, and who is signed in (your name, email and role; for an admin also which member made each change through Claude). Claude receives the tool answers to reply to you.
- The dashboard never shares your password or your ad accounts' keys with Claude.
- The dashboard records each tool call as a short log line (who, which tool, whether it worked, how long; not your question or the answer) and every campaign change made through Claude (Settings → Claude → Changes).
- Privacy policy: https://h5dash.agneya.io/privacy

## Support

Guide: https://h5dash.agneya.io/claude · Questions and problems: https://github.com/kaushikgodhani/h5-agneya-claude-plugin/issues (do not post personal data there)
