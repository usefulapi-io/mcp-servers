# Sarbacane MCP server

> Read Sarbacane campaigns, stats, lists and blacklists; manage contacts and draft email campaigns. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Sarbacane).

- Server URL: https://sarbacane.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/sarbacane/

## Connect Sarbacane to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Sarbacane by UsefulAPI, URL https://sarbacane.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Sarbacane%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsarbacane.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http sarbacane https://sarbacane.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install sarbacane@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Sarbacane by UsefulAPI' https://sarbacane.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add sarbacane --url https://sarbacane.usefulapi.io/mcp`, then `codex mcp login sarbacane`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Sarbacane by UsefulAPI, URL https://sarbacane.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Sarbacane by UsefulAPI, URL https://sarbacane.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://sarbacane.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Account id** and **API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In Sarbacane Suite open **Settings → API**, enable the API and create a key; the account id is shown next to it (see [developers.sarbacane.com](https://developers.sarbacane.com/authentification/)). API access depends on your plan. Your credentials are used only to call the Sarbacane API on your behalf; they are never shown to anyone.

## Example requests

- Show the open and click statistics of my latest email campaign.
- How many email and SMS credits do I have left?
- Add jane@example.com to my newsletter list with her first name.
- Create a draft campaign for the October newsletter and attach my customers list.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per account, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per account, 100,000 tool calls / month
- Max: $95/mo · $950/yr per account, 1,000,000 tool calls / month

Each paid plan covers this Sarbacane server only.

## Tools (25)

### Read only (12)

- `sarbacane_get_credits`: Get remaining credits. The account's remaining credits per type (email campaigns, SMS, eye tracking, Sendkit emails) with expiry date and subscription type.
- `sarbacane_list_users`: List account users. Users and pending invitations of the Sarbacane account (name, email, role, team).
- `sarbacane_list_lists`: List contact lists. All contact lists of the account, with their ids. Use the ids for contacts, fields and campaigns.
- `sarbacane_list_list_fields`: List a list's custom fields. The custom fields (columns) of a contact list: id, caption and type (STRING, BOOL, INT, DATE). Field ids are the keys used when writing contacts.
- `sarbacane_list_contacts`: List contacts in a list. Contacts of one list (personal data: email, phone, custom fields). Filter by email, phone, a text search across fields, or the modification date.
- `sarbacane_list_blacklists`: List blacklists. All blacklists (suppression lists) of the account, with their ids.
- `sarbacane_list_blacklist_entries`: List blacklist entries. Entries of a blacklist by kind: bounces (invalid addresses), unsubscribers or complaints (personal data: email, phone). Filter by email, phone or modification date.
- `sarbacane_list_campaigns`: List campaigns. Campaigns of the account (id, name, kind, created/edited, recipient count). Filter by state or a text in the name or subject.
- `sarbacane_get_campaign`: Get campaign details. One campaign: state, kind, blacklists, send ids, sent date. The send id is needed to see content.
- `sarbacane_get_campaign_report`: Get campaign statistics. Statistics of a campaign per send: delivered count, opens, openers, clicks, clickers, unsubscribers, devices and operating systems.
- `sarbacane_list_campaign_recipients`: List a campaign's recipients. Recipients attached to a campaign (personal data: email, phone).
- `sarbacane_list_webhooks`: List webhooks. Webhook subscriptions of the account: url, display name and subscribed event kinds.

### Changes data (9)

- `sarbacane_create_list`: Create a contact list. WRITE: create a new contact list with a name, optionally linked to team (group) ids. Each call creates a new list, even with the same name. Add contacts with sarbacane\_create\_contact.
- `sarbacane_create_contact`: Add a contact to a list. WRITE: add a contact to a contact list. Give an email, a phone number or both, and optional custom field values. Adds a new record; use sarbacane\_upsert\_contact to update an existing contact.
- `sarbacane_upsert_contact`: Add or update a contact. WRITE: add a contact to a list, or update it when the same email/phone pair already exists (custom field values are overwritten).
- `sarbacane_add_unsubscriber`: Add an unsubscribed contact to a blacklist. WRITE: record an email and/or phone as unsubscribed in a blacklist, so campaigns using that blacklist skip it. Cannot be undone with these tools.
- `sarbacane_create_email_campaign`: Create an email campaign (draft). WRITE: create a new email campaign as a DRAFT. It is never sent by these tools: add content (sarbacane\_set\_campaign\_content or sarbacane\_import\_campaign\_template) and a contact list (sarbacane\_set\_campaign\_list), then send it from Sarbacane.
- `sarbacane_create_sms_campaign`: Create an SMS campaign. WRITE: create a new SMS campaign. This tool never sends it: a person sends it from Sarbacane.
- `sarbacane_set_campaign_content`: Set a draft campaign's content. WRITE: set the HTML (and optional plain-text) content of an email campaign's send, replacing what was there. Without send\_id the campaign's only send is used (an A/B test campaign has several: pass one).
- `sarbacane_import_campaign_template`: Import a template into a draft campaign. WRITE: load a saved template's content into an email campaign, replacing its content.
- `sarbacane_set_campaign_list`: Attach a contact list to a draft campaign. WRITE: import a contact list's contacts as the recipients of a campaign. It does not send the campaign.

### Your UsefulAPI plan (4)

- `sarbacane_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `sarbacane_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Sarbacane tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `sarbacane_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Sarbacane (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `sarbacane_cancel_subscription`: Cancel the paid plan. Cancel every paid Sarbacane subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run sarbacane\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Sarbacane in Claude or ChatGPT?

Check how a campaign performed. Check your remaining credits. Look at contact lists and their fields. Review bounces, unsubscribers and complaints. Add or update contacts, or record an unsubscribe. Prepare a draft email campaign. See [what you can do](https://usefulapi.io/sarbacane/#uses) for the details.

### Is this an official Sarbacane product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Sarbacane. The server calls the Sarbacane API with your own Sarbacane access, so it sees only the data that your account can see.

### How do I connect Sarbacane to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Sarbacane by UsefulAPI** and the URL `https://sarbacane.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Account id** and **API key**. Then turn on **Sarbacane by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http sarbacane https://sarbacane.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/sarbacane/#connect).

### How do I connect Sarbacane to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Sarbacane by UsefulAPI** and the URL `https://sarbacane.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Account id** and **API key**. Then install **Sarbacane by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Sarbacane MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Account id** and **API key**. See [Before you connect](https://usefulapi.io/sarbacane/#setup) for where to find them.

### Do I put my Sarbacane key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Account id** and **API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Sarbacane credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Sarbacane API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Sarbacane.

### Can the AI change my Sarbacane data?

Yes, if you approve it. 9 of the 21 Sarbacane tools can create or change data. The other 12 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`sarbacane_usage_status` is free). They do not change the limits of the Sarbacane API, which still apply. Each subscription covers this Sarbacane server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `sarbacane_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `sarbacane_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `sarbacane_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Sarbacane tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `sarbacane_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Sarbacane MCP server page](https://usefulapi.io/sarbacane/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
