---
name: losing-campaigns
description: Finds H5 Agneya campaigns that lose money over the last few full days and suggests what to do. Use when the user asks which campaigns lose money, have a bad ROI, or should be paused or cut. Suggests only; changes nothing without the user's yes.
---

# Losing campaigns

Find campaigns that spend more than they earn, check that the loss is real, and suggest a step for each. Do not change anything here.

## Steps

1. Call `get_overview` for the user's time zone, currency and data freshness.
2. Use the last 3 full days (not today) unless the user names other days.
3. Call `get_campaigns` for those days with `status` = `active`, `sort` = `roi`, `lowest_first` = true, `limit` = 20. If the user names an app or a network, pass `app` or `network`.
4. Keep the campaigns with negative profit. Leave out:
   - campaigns with a `warning` about their UTM: their earnings are missing, so the loss is not real. List them apart and say the UTM must be fixed first (the setup-help skill explains how);
   - campaigns marked `earnings_not_complete`: wait until the earnings are in;
   - campaigns with very small spend, where a few conversions change the ROI a lot. Mention them in one line.
5. For the worst few, call `get_campaign_details` with `by` = `date` to see if the loss is every day or only one bad day.

## What to suggest

For each losing campaign, one line: name, spend, earnings, profit, ROI, and one suggestion:
- loses every day and a lot: pause it;
- loses a little, or got worse lately: lower the daily budget, or (Google Ads only) lower the target cost (CPI);
- one bad day only: wait a day and check again.

Then ask which ones the user wants to change. Never change a campaign in this skill. When the user says yes to a change, follow the change-campaign skill for each campaign, one at a time.
