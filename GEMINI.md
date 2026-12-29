# LinkedIn Ads by AdPlug

These tools read and change the person's LinkedIn Ads accounts through AdPlug.

## Start here

Call `adplug_get_status` once per conversation. If LinkedIn Ads isn't connected, show the person the steps it returns and stop there. Call it again only after they say they've connected it.

Then call `linkedin_ads_list_accounts` to find the account. If more than one fits and the person didn't say which, ask.

## Which tool to use

- Results, lead forms and demographics (job title, seniority, company): `linkedin_ads_performance`, with `report_type`.
- Campaigns, ads, lead forms and audiences: `linkedin_ads_list` and `linkedin_ads_get`.
- Names differ: a campaign in LinkedIn's Campaign Manager is a `campaign_group` here, and an ad set is a `campaign`.
- Targeting options and audience size: `linkedin_ads_targeting_lookup`.
- Competitors' ads: `linkedin_ad_library_search`.

## Before any change

1. Preview it with `linkedin_ads_preview_mutation`.
2. Show the person the preview and wait for a clear yes.
3. Run `linkedin_ads_execute_mutation` with the same `operation` and `params` as the preview.

`linkedin_ads_send_conversion_event` has no preview. Show the person the events first, and wait for their yes.
