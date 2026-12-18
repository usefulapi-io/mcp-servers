# Sendlane MCP server

> Manage Sendlane lists, contacts, tags and custom fields; read campaign and SMS reports. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Sendlane).

- Server URL: https://sendlane.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/sendlane/

## Connect Sendlane to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Sendlane by UsefulAPI, URL https://sendlane.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Sendlane%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsendlane.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http sendlane https://sendlane.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install sendlane@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Sendlane by UsefulAPI' https://sendlane.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add sendlane --url https://sendlane.usefulapi.io/mcp`, then `codex mcp login sendlane`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Sendlane by UsefulAPI, URL https://sendlane.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Sendlane by UsefulAPI, URL https://sendlane.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://sendlane.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Sendlane API v2 token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In Sendlane open the **API** section, choose **Generate a v2 access token** and copy it (it is shown once). Your token is used only to call the Sendlane API on your behalf; it is never shown to anyone.

## Example requests

- Show opens, clicks and unsubscribes for email campaign ID 1042.
- Which contacts joined my newsletter list in the last 7 days?
- Who unsubscribed from my main list recently?
- Which tags do we have and how many contacts carry each one?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Sendlane server only.

## Tools (35)

### Read only (22)

- `sendlane_list_lists`: List lists. List the audience lists of the account: id, name, description, status, created date.
- `sendlane_get_list`: Get list. One audience list by id.
- `sendlane_list_list_contacts`: List contacts of a list. Contacts on one list: email, name, phone, subscribed/suppressed state, tags, custom fields, lifetime value.
- `sendlane_list_list_unsubscribed`: List unsubscribed contacts of a list. Contacts that unsubscribed from one list.
- `sendlane_list_contacts`: List contacts. All contacts of the account: email, name, phone, lists, tags, custom fields, subscribed/suppressed state. Filter by creation time with from/to.
- `sendlane_get_contact`: Get contact. One contact by id, with lists, tags, custom fields, consent, lifetime value and subscribed/suppressed state.
- `sendlane_list_unsubscribed_contacts`: List unsubscribed contacts. Contacts that unsubscribed from the account.
- `sendlane_get_contact_subscriptions`: Get contact subscriptions. The list subscriptions of one contact: list, subscribed/suppressed state, who added it and when.
- `sendlane_get_contact_tags`: Get contact tags. The tags on one contact.
- `sendlane_get_contact_custom_fields`: Get contact custom fields. The custom field values of one contact.
- `sendlane_list_tags`: List tags. The contact tags of the account: id, name, audience count.
- `sendlane_get_tag`: Get tag. One tag by id.
- `sendlane_list_tag_contacts`: List contacts with a tag. Contacts that carry one tag.
- `sendlane_list_custom_fields`: List custom fields. The custom contact fields of the account: id, name, type. Use the ids when setting field values.
- `sendlane_list_segments`: List segments. The segments of the account: id, name, list, match rule, last count.
- `sendlane_list_segment_contacts`: List contacts of a segment. Contacts in one segment: id, email, name, phone.
- `sendlane_list_campaigns`: List campaigns. Email campaigns: id, name, status, scheduled and sent time, automation.
- `sendlane_get_campaign`: Get campaign. One email campaign by id.
- `sendlane_get_campaign_report`: Get campaign report. Statistics of one email campaign: sent, opens, clicks (unique too), bounced, suppressed, unsubscribed, spam, revenue. from/to limit the period.
- `sendlane_list_sms_messages`: List SMS messages. SMS messages (campaign and automation): id, name, campaign status, automation.
- `sendlane_get_sms_report`: Get SMS report. Statistics of one SMS message: sent, delivered, clicks, failed, replies, unsubscribed, credits, revenue. from/to limit the period.
- `sendlane_list_sender_profiles`: List sender profiles. The sender profiles (from name, from/reply email, postal address, default flag).

### Changes data (9)

- `sendlane_create_list`: Create list. WRITE: create an audience list. Not idempotent: calling it twice makes two lists.
- `sendlane_update_list`: Update list. WRITE: rename a list and/or change its description (a full update: name is required, an omitted description may be cleared).
- `sendlane_add_contacts_to_list`: Add contacts to a list. WRITE: add one or more contacts (up to 100) to a list; a contact that does not exist is created. Each needs an email or a phone. Sendlane accepts the request for processing (HTTP 202). Only add people who agreed to receive marketing.
- `sendlane_remove_contact_from_list`: Remove a contact from a list. WRITE: remove one contact from one list (the contact stays in the account).
- `sendlane_unsubscribe_contact`: Unsubscribe a contact. WRITE: unsubscribe one contact from email marketing. The contact stops receiving campaigns.
- `sendlane_create_tag`: Create tag. WRITE: create a contact tag.
- `sendlane_add_contact_tags`: Tag a contact. WRITE: put one or more existing tags on a contact.
- `sendlane_remove_contact_tag`: Untag a contact. WRITE: remove one tag from a contact (the tag itself is kept).
- `sendlane_set_contact_custom_fields`: Set contact custom fields. WRITE: add custom field values to a contact. Field ids come from sendlane\_list\_custom\_fields.

### Your UsefulAPI plan (4)

- `sendlane_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `sendlane_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Sendlane tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `sendlane_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Sendlane (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `sendlane_cancel_subscription`: Cancel the paid plan. Cancel every paid Sendlane subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run sendlane\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Sendlane in Claude or ChatGPT?

Check opens, clicks and revenue of a campaign. See who joined or left a list. Look at one contact's lists, tags and fields. Review tags and segments with their sizes. Add contacts to a list, tag them and set custom fields. Unsubscribe or remove a contact. See [what you can do](https://usefulapi.io/sendlane/#uses) for the details.

### Is this an official Sendlane product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Sendlane. The server calls the Sendlane API with your own Sendlane access, so it sees only the data that your account can see.

### How do I connect Sendlane to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Sendlane by UsefulAPI** and the URL `https://sendlane.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Sendlane API v2 token**. Then turn on **Sendlane by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http sendlane https://sendlane.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/sendlane/#connect).

### How do I connect Sendlane to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Sendlane by UsefulAPI** and the URL `https://sendlane.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Sendlane API v2 token**. Then install **Sendlane by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Sendlane MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Sendlane API v2 token**. See [Before you connect](https://usefulapi.io/sendlane/#setup) for where to find it.

### Do I put my Sendlane key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Sendlane API v2 token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Sendlane credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Sendlane API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Sendlane.

### Can the AI change my Sendlane data?

Yes, if you approve it. 9 of the 31 Sendlane tools can create or change data. The other 22 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`sendlane_usage_status` is free). They do not change the limits of the Sendlane API, which still apply. Each subscription covers this Sendlane server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `sendlane_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `sendlane_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `sendlane_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Sendlane tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `sendlane_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Sendlane MCP server page](https://usefulapi.io/sendlane/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
