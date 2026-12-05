---
name: setup-help
description: Helps set up a new campaign or website on the H5 Agneya dashboard - the UTM text to paste, connecting ad accounts, assigning campaigns to apps, and why earnings are missing. Use for how-to questions about the dashboard and for missing earnings or UTM warnings.
---

# Setup help

Answer how-to questions about the H5 Agneya dashboard with its own help and live checks. This skill reads only.

## Steps

1. For any how-to question, call `search_help` with a short question in English, and answer from what it returns. If nothing fits, say so and point to the dashboard's Help page.
2. For a new campaign, call `get_utm_links`. Give the one UTM text for that ad platform and where to paste it. The same text is used for every campaign on that platform; it is never changed per campaign.
3. For "earnings are missing" or a UTM warning:
   - call `get_campaigns` with `search` for the campaign and look at its UTM warning;
   - compare the campaign's ad link with the UTM text from `get_utm_links`;
   - call `get_unassigned_campaigns`: a campaign not assigned to an app has its spend missing from the app numbers. It is assigned in the dashboard: Apps Management → the campaigns number of the app → Assign.
4. For a website's earnings by address or ad unit, call `get_website_earnings` for that app.

## Notes

- Answer in short steps the user can follow in the dashboard.
- New earnings can take a few hours to show; say how fresh the data is (from `get_overview`) when it matters.
