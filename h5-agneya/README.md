# H5 Agneya Dashboard for Claude

Ask Claude about your H5 Agneya dashboard in plain words: how much your apps and websites spent and earned, the profit and ROI of each Google Ads, Meta and Snapchat campaign, which campaigns lose money, and which UTM text to use. If your admin allows it, Claude can also pause or start a campaign, change its daily budget or target cost (CPI), or create a new Meta campaign. In a chat it shows you the exact change and waits for your yes. The dashboard caps every change: see [Campaign changes and spending limits](#campaign-changes-and-spending-limits).

This plugin is for members of an H5 Agneya dashboard. You need a dashboard account to use it.

## What is inside

- **Connector** `https://h5dash.agneya.io/api/mcp`: 9 tools that read your dashboard data, 2 tools for campaign changes (check first, then apply), and 3 tools for a new Meta campaign (read the choices, check, then create).
- **Skills**:
  - `daily-report`: one day's spend, earnings, profit and ROI per app, with the best and worst campaigns.
  - `losing-campaigns`: campaigns that lose money over the last full days, with a suggestion for each. Changes nothing.
  - `change-campaign`: the safe way to pause, start, or change a budget or CPI, one campaign at a time, with your yes first.
  - `create-meta-campaign`: a new Meta (Facebook / Instagram) campaign — ad account, app, goal, budget, countries, Page, text and image — checked first, created only with your yes.
  - `setup-help`: UTM text, new campaigns and websites, missing earnings.

## How to use

Install in Claude Code with:

```
/plugin install h5-agneya --marketplace kaushikgodhani/h5-agneya-claude-plugin
```

In Claude (claude.ai or the desktop app), add it from the plugin directory or with Customize → Plugins → Add.

1. After installing, connect it: Claude opens the dashboard's sign-in page. Sign in as always and press **Allow**.
2. Ask, for example: "How did yesterday go?", "Which campaigns lost money this week?", "Pause campaign 123456", "Make a Meta traffic campaign for my jobs site in India, ₹500 a day".
3. To end the connection, press **Disconnect** in the dashboard: Settings → Claude.

## Campaign changes and spending limits

Campaign changes are off until an admin allows them for you (Settings → Claude → Members) and you allow them on your connection. Only pause / start, the daily budget and the target cost can be changed (Google Ads: all three; Meta: pause / start and budget), and new Meta campaigns created. Snapchat campaigns cannot be changed through Claude, and new Google Ads campaigns are made in the dashboard.

A new Meta campaign (Traffic, Leads or Sales) is one campaign, one ad set and one single-image ad, in an ad account of your own Meta connection, linking to one of your app's websites with the dashboard's UTM. It is created active (it starts once Meta has reviewed the ad), so it counts as a start: the budget ceiling below holds, and it is one change of the day.

In a chat, Claude checks each change (or new campaign) with the ad network, shows you the values before and after, and applies it only after your yes. If you set up an automation in Claude (for example a scheduled task) that tells it to change campaigns, it can act without asking each time. Either way, the dashboard enforces these ceilings itself on every change:

- **Daily budget per campaign: ₹10,000 by default.** A change that starts a campaign, raises its daily budget or raises its target cost is refused if the campaign's daily budget would be above the ceiling. An admin can set the ceiling from ₹100 to at most ₹1,000,000 a day (Settings → Claude). Budgets in other currencies are converted to rupees first. A campaign without one daily budget the dashboard can read (for example a lifetime budget) cannot be started or raised through Claude.
- **Changes per member: 20 a day by default** (India time). An admin can set 1 to at most 500.
- Pausing, a lower budget and a lower target cost always pass the money ceiling (they still count as changes).
- Ad networks may spend somewhat more than the daily budget on a single day under their own rules (Google Ads: up to twice), averaging out over the month. Ad spend is billed by the ad networks to your own ad accounts, as always.
- Claude shows the ceilings that apply to you (`get_overview`); the dashboard shows them in Settings → Claude, and lists every change in Settings → Claude → Changes.

## Your data

- The connector shows Claude only what you can already see in the dashboard: names and numbers of your apps, websites and campaigns, and who is signed in (your name, email and role; for an admin also which member made each change through Claude). Claude receives the tool answers to reply to you.
- The dashboard never shares your password or your ad accounts' keys with Claude.
- The dashboard records each tool call as a short log line (who, which tool, whether it worked, how long; not your question or the answer) and every campaign change or new campaign made through Claude (Settings → Claude → Changes).
- Privacy policy: https://h5dash.agneya.io/privacy

## Support

Guide: https://h5dash.agneya.io/claude · Questions and problems: https://github.com/kaushikgodhani/h5-agneya-claude-plugin/issues (do not post personal data there)
