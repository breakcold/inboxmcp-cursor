---
name: analytics
description: Use when the user wants to know how their social accounts are doing - views, reach, engagement, followers, audience, their best posts, when to post, how fast their Instagram or Facebook Page inbox gets answered, Google searches that show their Business Profile, or one post's performance - on Instagram Business, Facebook Pages, TikTok, YouTube, Pinterest, Google Business Profile, or Threads. Read-only.
---

# Analytics

Read [account access and limits](../../references/account-and-limits.md) before using tools. Every figure comes from the network itself, through one tool, `get_insights`. It only reads: nothing here changes an account.

## Which accounts have figures

Call `list_accounts`: an account whose `can` includes `insights` has figures. That is Instagram Business, Facebook Pages, TikTok, YouTube, Pinterest, Google Business Profile, and Threads (Threads only from its own posts). LinkedIn, WhatsApp, Telegram, WordPress, and Instagram or Facebook connected with their login have none: say so instead of guessing.

## Reports

`get_insights` takes a `report`:

- `overview` (the default): the account's figures over the last `days`, as the network names them, plus a `headline` with the comparable ones (views, reach, engagement, followers, followers gained and lost). Without `account`, every analytics account side by side: the answer to "how are my socials doing?".
- `followers`: the follower count (YouTube: subscribers) day by day, with gained and lost.
- `audience`: followers by country, city, age, and gender, as far as the network reports them. Instagram and TikTok need 100 or more followers; Facebook Pages report country and city only.
- `top_posts`: the best posts of the last `days`, ranked by `sort` (`engagement` by default, or `views`, `reach`, `likes`, `comments`, `shares`, `date`), `limit` at most 25. Without `account`, across every analytics account.
- `timing`: when to post, from the account's own published posts: the best weekday and hour slots (UTC: convert to the user's time zone before suggesting a time), posts per week against engagement, and how fast posts reach their final engagement. Instagram adds the hours its followers are online.
- `inbox` (Instagram Business and Facebook Pages): messages received and sent, the median time to a first reply, and the busiest hours.
- `search_keywords` (Google Business Profile): the searches that showed the profile, by month; `cursor` pages through them.
- `post`: one post's figures, with its `post_id` from `list_posts`, `top_posts`, or the `scheduled_post_id` from `create_post`. Facebook Pages add the reactions by type. `details: true` adds the day-by-day curve and the network's extras (Facebook earnings, YouTube retention and daily views); it takes more reads, so use it when the user asks for depth.

Account figures cover at most 89 `days`; `top_posts` can go back up to 365.

## Reading the figures

- State the period the figures cover (`from`, `to`).
- Networks report late: Instagram and Facebook up to 48 hours, YouTube and Google 2 to 3 days, Pinterest leaves out the last 1 or 2 days. A low last day is usually not finished yet.
- Report a metric listed in `unavailable` as unknown, never as zero. Figures from Threads (`source: "posts"`) come from the posts published in the period, not the whole account.
- Compare networks with the `headline` only, and say that each network counts views its own way.
- When an account is in `failed` with a reconnect message, tell the user to reconnect it to share its figures, as described in [Getting started](../getting-started/SKILL.md).
- Don't present a recommendation as a fact: base advice on posting times or formats on `timing` and `top_posts`, and say how many posts it rests on.
