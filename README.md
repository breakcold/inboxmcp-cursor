# LinkedIn Inbox by Pluggzy

![Pluggzy LinkedIn blue logo](assets/logo-linkedin.svg)

Use the hosted LinkedIn, WhatsApp, Telegram, Instagram and Facebook tools and included skills to manage your inboxes, read messages, research profiles, and prepare outreach. Pluggzy shows proposed replies in chat for approval before sending them.

## Connect your account

After this plugin is available in the marketplace, install Pluggzy and complete its OAuth sign-in in your browser. Connect your own LinkedIn, WhatsApp, Telegram, Instagram or Facebook accounts through Pluggzy, then ask the agent to check your account connection.

The plugin connects to `https://pluggzy.com/mcp` over Streamable HTTP. It runs no local executable and contains no credentials. Use the browser sign-in flow. Do not paste passwords, cookies, or access tokens into chat.

A Pluggzy account and at least one connected LinkedIn, WhatsApp, Telegram, Instagram or Facebook account are required. Users start with a trial (one account of each network) and then need an active subscription for connected-account actions. Payment and subscription management happen on the Pluggzy website through Stripe.

## Try the included workflows

- "Find LinkedIn inbox messages waiting for a reply and draft a response. Do not send it."
- "Research a LinkedIn profile and draft a relevant introduction. Do not send it."
- "Help me prepare LinkedIn outreach messages and connection requests for my approval."

The `inbox` skill lists conversations from every connected account, reads them, and drafts replies on any network. The `whatsapp-telegram-instagram` skill adds reactions, contact profiles, group members, and approved Instagram photo posts. The `facebook` skill covers Messenger, message requests, Facebook Page inboxes, approved posts, comments and reactions as the profile or a Page, and friends and follows. The `linkedin-inbox` skill reads LinkedIn conversations and drafts replies. The `linkedin-research` skill searches people and summarizes profiles. The `linkedin-outreach` skill sends approved messages and invitations, schedules paced batches, checks delivery results, and publishes approved text posts.

## Understand the limits

Sending messages, inviting contacts, sending friend requests, scheduling outreach, commenting, and publishing posts require approval of the exact content and recipients or audience. Reading does not authorize sending or marking a conversation read.

LinkedIn permissions, connection degree, quotas, and cooldowns apply. Pluggzy paces actions and reports remaining limits. The connector cannot cancel, pause, or resume scheduled outreach. It cannot delete a published post, and can edit only Facebook posts. Scheduling a job does not prove delivery.

Pluggzy supports LinkedIn, WhatsApp, Telegram, Instagram and Facebook. It does not read Gmail or other email inboxes.

## Data and support

Tool requests go to Pluggzy. The server accesses LinkedIn, WhatsApp, Telegram, Instagram and Facebook through Unipile. Consult the [privacy policy](https://pluggzy.com/privacy) for current data handling and retention, and the [terms of service](https://pluggzy.com/terms) for service conditions.

Documentation is at [pluggzy.com/docs](https://pluggzy.com/docs). Contact support at support@pluggzy.com.

## Review status

This package is prepared for marketplace review. Package checks and public OAuth discovery do not establish successful installation in Cursor or Grok Bot. Authenticated host discovery and a draft-only workflow still need verification before claiming host compatibility has been tested.

## License

MIT. See [LICENSE](LICENSE).
