---
name: daily-report
description: Daily report from the H5 Agneya dashboard. Use when the user asks how yesterday or today went, for a daily summary, or for spend, earnings, profit and ROI per app. Reads only, changes nothing.
---

# Daily report

Give the user a short report of one full day from their H5 Agneya dashboard. This report only reads data.

## Steps

1. Call `get_overview`. Note the user's time zone, currency and how fresh the data is. All dates below are in that time zone.
2. Pick the day. Use yesterday unless the user names a day. Today is not finished, so if the user asks for today, say the numbers are so far and still moving.
3. Call `get_performance` with `from` = the day before, `to` = the day, `by` = `["app","date"]`. This gives each app for both days, so you can show the change.
4. Call `get_campaigns` for the day, `sort` = `profit`, `limit` = 5 (best campaigns). Call it again with `sort` = `roi` and `lowest_first` = true, `limit` = 5 (worst campaigns).
5. Call `get_unassigned_campaigns` for the day. Campaigns there spent money that is missing from the app numbers.

## How to write the report

- Start with one line: total spend, earnings, profit and ROI for the day, and the change from the day before.
- Then a small table per app: spend, earnings, profit, ROI. Show losses (negative profit) clearly.
- Then the best 5 and the worst 5 campaigns, with spend, earnings and ROI.
- Campaign earnings are only those that came with the campaign's UTM, so the campaigns of an app do not add up to the app's total. Do not compare them.
- A campaign with a UTM `warning` has missing earnings: say "earnings missing, check the UTM" and do not call it a loss.
- If there are unassigned campaigns, say how much they spent and that they can be assigned in the dashboard: Apps Management → the campaigns number of the app → Assign.
- Use the user's currency as the tools give it. Do not convert amounts yourself.
- Keep it short. No advice unless the user asks; if they ask what to do about a losing campaign, use the losing-campaigns skill.
