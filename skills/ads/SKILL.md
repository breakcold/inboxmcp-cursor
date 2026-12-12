---
name: ads
description: Use when the user wants to see or run their paid ads - spend, results, CTR, CPC, ROAS, their campaigns, their best ads, day-by-day figures, pausing or resuming a campaign, changing a campaign's budget, boosting a published post as an ad, or creating a campaign with one image ad - on Meta (Facebook and Instagram), Google, LinkedIn, TikTok, Pinterest, X, Reddit, Microsoft, or ChatGPT Ads.
---

# Ads

Read [account access and limits](../../references/account-and-limits.md) before using tools. Ads run on ad accounts: in `list_accounts`, an account whose `can` includes `ads`. Connect one from the Pluggzy dashboard (**Connect an account**, then Meta Ads, Google Ads, LinkedIn Ads, TikTok Ads, Pinterest Ads, X Ads, Reddit Ads, Microsoft Ads or ChatGPT Ads). ChatGPT Ads asks for an API key on the connect page: never ask for it in the chat.

## Eight tools

Each tool does one thing. Pass `account` (the `account_id` from `list_accounts`) when the user has several ad accounts connected.

Reads (they change nothing):

- `ads_list_accounts`: the platform ad accounts the connection manages (Meta `act_…`, TikTok advertisers, Google Ads customers…), with `ad_account_id`, name, currency and which one is selected.
- `ads_list_campaigns`: campaigns with status, budget, spend, impressions and clicks over `from_date`/`to_date` (YYYY-MM-DD), and the `campaign_id` the status and budget changes need. Narrow with `status`, `campaign_id` and `limit` (1-100).
- `ads_daily_metrics`: day-by-day spend, impressions, clicks and results for the ad account (last 90 days unless dates are given); `compare_previous: true` adds the period before.
- `ads_top_ads`: ads ranked by `sort_by` (`spend`, `impressions`, `clicks`, `conversions` or `roas`) between `from_date` and `to_date` (both required), each with its creative and campaign.

When the connection reaches several platform ad accounts, pass `ad_account_id` from `ads_list_accounts` to pick one.

Changes:

- `ads_set_campaign_status`: `status: "paused"` or `"active"` on one `campaign_id`. Pausing stops spend at once and never needs a yes. Resuming spends money: tell the user which campaign will run again and its budget, and set `user_confirmed: true` only after they agree.
- `ads_set_campaign_budget`: a campaign's `amount` and `type` (`daily` or `lifetime`). Works on Meta campaign budgets, Google daily budgets, and Reddit and ChatGPT Ads daily or lifetime budgets. It always spends money: tell the user the campaign, the old and the new budget with its currency, and set `user_confirmed: true` only after they agree.
- `ads_boost_post`: turns a published post into an ad, with its campaign. Needs `ad_account_id`, `post_id` (the post's id on the network, from `list_posts`), `name` and `budget_amount`; optional `goal` (`engagement` by default, or `traffic`, `awareness`, `video_views`), `link_url`, `budget_type` (`daily` by default, or `lifetime`, which needs `end_date`), the start and end dates, `countries` (ISO codes such as `["FR"]`) and `status`. Works on Meta, Google, LinkedIn, TikTok, Pinterest, X and Reddit, not Microsoft Ads or ChatGPT Ads.
- `ads_create_campaign`: creates a campaign with one image ad. Needs `ad_account_id`, `name`, `headline`, `text`, `link_url` and `budget_amount`; `image_url` is needed on Meta, Google, Pinterest and LinkedIn. Optional `goal` (`traffic` by default, or `awareness`, `engagement`), `call_to_action` (`LEARN_MORE` by default, or `SHOP_NOW`, `SIGN_UP`, `BOOK_TRAVEL`, `CONTACT_US`, `DOWNLOAD`, `GET_QUOTE`, `SUBSCRIBE`), `budget_type`, the start and end dates, `countries` and `status`. Works on all nine networks.

Boosting and creating always need a yes, even for a paused ad. Before calling, tell the user the ad account, the budget with its currency and whether it's daily or lifetime, the dates, the countries, and the ad itself (the post, or the headline, text, link, image and button). Leave `status` at `paused` (the default) unless the user asked for the ad to go live; say it starts paused and that they can resume it with `ads_set_campaign_status`. Set `user_confirmed: true` only after they agree.

Without the yes, a change answers `confirmation_required` and nothing runs: ask the user, then call again. A user's earlier yes never carries over: not to a different campaign, amount, post or ad, and not to the next boost or campaign.

## Where to start

- How are my ads doing: `ads_daily_metrics`, with `compare_previous: true` for "compared to last week".
- Which campaign spends or performs worst: `ads_list_campaigns` over the period, then compare.
- Best ads: `ads_top_ads` with the ranking the user asked for.
- Pause the worst campaign: find its `campaign_id` with `ads_list_campaigns`, then `ads_set_campaign_status` with `status: "paused"`.
- Boost a post: find it with `list_posts` on the account that published it, then `ads_boost_post` on the ad account, once the user agreed to the budget, dates and countries.
- New campaign: draft the headline, text and button with the user, ask for the link and image, then `ads_create_campaign` once they agreed to the ad and the budget.

## Not available here

Targeting beyond countries, audiences, ad sets, bids, conversions, lead forms, product catalogs, ad rules, dry runs, video ads, ads with several creatives, and editing an ad's targeting or creative after launch aren't MCP tools, and the Pluggzy dashboard doesn't do them either (it only shows figures). Tell the user to do them in the network's own ads manager (Meta Ads Manager, Google Ads, LinkedIn Campaign Manager, TikTok Ads Manager…); don't try to approximate them with the eight tools.

On ChatGPT Ads, the four reads and `ads_boost_post` answer `unsupported`; `ads_set_campaign_status`, `ads_set_campaign_budget` and `ads_create_campaign` work. On Microsoft Ads, `ads_boost_post` answers `unsupported`.

## Rules

- Budgets are whole units of the ad account's currency (5 = 5 €), never cents. Say the currency.
- Figures are the network's own: say the period, and that recent days may still change. A Meta range further back than 90 days can answer `backfill_pending` until it's imported.
- Ratios (CTR, CPC, CPM, ROAS) compare only within one network: each counts clicks and conversions its own way.
- Pluggzy adds no pacing or daily caps of its own on ad accounts. Only the network's own rate limits apply: when one asks to slow down, the refusal says how long to wait, to the second.
