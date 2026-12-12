---
name: getting-started
description: Use when the user sets up Pluggzy or asks what is connected - list connected accounts and what each can do, connect or reconnect a LinkedIn, WhatsApp, Telegram, Instagram, Facebook, Threads, TikTok, YouTube, Pinterest, Google Business Profile, WordPress, or Instagram Business account, check an account's status and limits, check the plan, trial, or billing, or upload an image or video for a post or message. Never ask for passwords or codes in chat.
---

# Getting started

Read [account access and limits](../../references/account-and-limits.md) before using tools.

## See what is connected

Call `list_accounts`. Report each account's network, name, and `status`, and what its `can` list says it can do. With no account connected, offer to connect the network the user wants. If the result says `limited_to_one`, this connection can use only one account: explain that reconnecting the app to Pluggzy without choosing a single account lifts it.

## Connect or reconnect an account

Use `connect_account` with `provider`: `linkedin`, `whatsapp`, `telegram`, `instagram`, `instagrambusiness`, `facebook` (`messenger` connects the same Facebook account), `facebookpages`, `threads`, `tiktok`, `youtube`, `pinterest`, `googlebusiness`, or `wordpress`. `mode` is `auto` (the default: reconnect the current account if it needs it, otherwise add one if none is connected), `new` (add another account of that network), or `reconnect` (log the current account back in, with `account` when several of that network are connected).

Before sharing the link, tell the user what the result says about the free trial or price, and that the link works for the time it states. The user finishes in their browser:

- LinkedIn, Instagram, and Facebook open a login page. Facebook may ask the user to approve the login in the Facebook app, lets them pick the Pages to bring, and offers to unlock past Messenger chats with their recovery code or PIN; skipping keeps new messages only. Messenger, the profile, and the Pages are one Facebook login, billed once.
- WhatsApp and Telegram show a QR code to scan from the phone app, and WhatsApp can use a pairing code instead.
- Threads, TikTok, YouTube, Pinterest, Google Business Profile, WordPress, Instagram Business, and Facebook Pages open the network's own page, where the user approves access. For Facebook Pages, the user then picks the Pages to connect, each its own account.

Never ask for passwords, codes, QR codes, recovery codes, or PINs in chat: they belong on the connect page only. When the user says they are done, call `list_accounts` to confirm the account and its status.

Instagram connects two ways. `instagram` uses the account's login: all its DMs, starting conversations, profiles, and photo posts. `instagrambusiness` connects a Business or Creator account through Instagram's official access with no password shared: replies within Instagram's windows, comments, insights, and posts, Reels, carousels, and Stories. It is the steadier choice for a professional account, and the same account can be connected both ways.

Facebook connects two ways too. `facebook` is the personal login: Messenger, friends, groups, and the Pages it manages. `facebookpages` connects Pages through Facebook's official access with no password shared, one account per Page: Page Messenger replies within Facebook's windows, message requests, comments, reviews, and posts. It is the steadier choice for a business Page.

## Check status and limits

Call `account_status` with the `account` before planning several actions on one account, and report `blocked_reason`, the remaining allowances, and `ready_in_seconds` for the actions the user plans. A disconnected account needs `connect_account` with `mode: "reconnect"`.

## Plan and billing

When a tool says the trial or subscription ended, or the user asks about their plan, call `pluggzy_billing`. Report the plan it returns and give its link to the billing page, where the user subscribes, updates their card, gets invoices, or cancels. Payment happens on Stripe in their browser, never in chat. Where the app shows cards, the plan also comes as a card with its one next step (subscribe, add a card, update the card, or manage the plan), and the card checks the plan again once the user has paid. Prices are in the workspace's own currency: quote them only as the tool returns them, never from memory.

## Send feedback

When the user wants to report a bug, ask for a feature, or tell the Pluggzy team something, call `send_feedback` with their words and a `kind`. When a Pluggzy tool misbehaves in a way the user can't fix, you may report it yourself with `source: "assistant"`, saying what was tried, what happened, and what was expected. Leave out private conversation content unless the user asked to include it. The team reads feedback later; it is not a support chat, so don't promise a reply.

## Upload an image or video

Files attached in the chat can't reach Pluggzy. When the user wants a photo or video in a post, comment, or message and it isn't already at a public `https` link, call `upload_media`: give the user its link, wait until they say the file is uploaded, then pass its `media_id` (`media_ids` on `create_post`, `media_id` on `send_message`, `start_chat`, and `comment`). If you made the file yourself and can run commands with internet access (a code sandbox, a terminal), upload it yourself with the `upload_command` it returns, and use the `media_id` once it answers `ok`.

Each link takes one file: call `upload_media` again for each image of a carousel. Images are JPEG, PNG, or WebP, at most 8 MB. Videos are MP4, MOV, or WebM, at most 5 GB on the upload page (100 MB through `upload_command`), and go only in posts on publishing accounts; messages, comments, and LinkedIn, Instagram, and Facebook posts take images. An upload can be used for 24 hours, in as many posts as needed, and a scheduled post keeps its own copy until it goes out.

## Where to go next

- Messages across networks: [Inbox](../inbox/SKILL.md).
- Posts and the post calendar: [Social publishing](../social-publishing/SKILL.md).
- LinkedIn: [LinkedIn inbox](../linkedin-inbox/SKILL.md), [LinkedIn research](../linkedin-research/SKILL.md), [LinkedIn outreach](../linkedin-outreach/SKILL.md).
- [WhatsApp, Telegram and Instagram](../whatsapp-telegram-instagram/SKILL.md), [Facebook](../facebook/SKILL.md), [Instagram Business](../instagram-business/SKILL.md).
