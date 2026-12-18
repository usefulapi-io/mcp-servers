# Mautic MCP server

> List contacts, segments and campaigns, and create contacts or add them to segments in Mautic. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Mautic).

- Server URL: https://mautic.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/mautic/

## Connect Mautic to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Mautic by UsefulAPI, URL https://mautic.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Mautic%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fmautic.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http mautic https://mautic.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install mautic@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Mautic by UsefulAPI' https://mautic.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add mautic --url https://mautic.usefulapi.io/mcp`, then `codex mcp login mautic`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Mautic by UsefulAPI, URL https://mautic.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Mautic by UsefulAPI, URL https://mautic.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://mautic.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Mautic instance URL**, **API client id** and **API client secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In Mautic, turn on the API under **Settings → Configuration → API Settings**. Then open **Settings → API Credentials** and create a Client ID and Secret. Use the instance's public `https://` address. Your client secret is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which contacts were added this week and which segments are they in?
- Show the 20 newest contacts with their email and company.
- List the campaigns and the contacts that are in the Welcome campaign.
- Create a contact for Jane Smith at Globex and add her to the Newsletter segment.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Mautic server only.

## Tools (19)

### Read only (9)

- `mautic_current_user`: Get the current user. Return the user who owns the API credential. Use it to check the connection.
- `mautic_list_contacts`: List contacts. List contacts with optional search, paging and sort. Returns a total and the contacts keyed by id.
- `mautic_get_contact`: Get a contact. Return one contact with its fields and owner.
- `mautic_list_contact_fields`: List contact fields. List the contact field aliases of the instance (including custom fields).
- `mautic_get_contact_segments`: Get a contact's segments. List the segments that one contact belongs to.
- `mautic_get_contact_campaigns`: Get a contact's campaigns. List the campaigns that one contact belongs to.
- `mautic_list_segments`: List segments. List the contact segments of the instance.
- `mautic_list_campaigns`: List campaigns. List the campaigns of the instance.
- `mautic_list_campaign_contacts`: List campaign contacts. List the contacts of one campaign. Each row has manually\_removed ("1" = removed by hand, still listed).

### Changes data (6)

- `mautic_create_contact`: Create a contact. Create one contact from the given fields.
- `mautic_update_contact`: Update a contact. Change the given fields of one existing contact; other fields stay as they are. An empty value is skipped unless overwrite\_with\_blank is true.
- `mautic_add_contact_to_segment`: Add a contact to a segment. Add one contact to one segment.
- `mautic_remove_contact_from_segment`: Remove a contact from a segment. Remove one contact from one segment.
- `mautic_add_contact_to_campaign`: Add a contact to a campaign. Add one contact to one campaign.
- `mautic_remove_contact_from_campaign`: Remove a contact from a campaign. Remove one contact from one campaign.

### Your UsefulAPI plan (4)

- `mautic_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `mautic_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Mautic tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `mautic_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Mautic (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `mautic_cancel_subscription`: Cancel the paid plan. Cancel every paid Mautic subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run mautic\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Mautic in Claude or ChatGPT?

Find contacts and see the segments they belong to. Check which contacts run through a campaign. Check contact field names before an update. Create a contact and add it to a segment. Take a contact out of a campaign. See [what you can do](https://usefulapi.io/mautic/#uses) for the details.

### Is this an official Mautic product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Mautic. The server calls the Mautic API with your own Mautic access, so it sees only the data that your account can see.

### How do I connect Mautic to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Mautic by UsefulAPI** and the URL `https://mautic.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Mautic instance URL**, **API client id** and **API client secret**. Then turn on **Mautic by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http mautic https://mautic.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/mautic/#connect).

### How do I connect Mautic to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Mautic by UsefulAPI** and the URL `https://mautic.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Mautic instance URL**, **API client id** and **API client secret**. Then install **Mautic by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Mautic MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Mautic instance URL**, **API client id** and **API client secret**. See [Before you connect](https://usefulapi.io/mautic/#setup) for where to find them.

### Do I put my Mautic key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Mautic instance URL**, **API client id** and **API client secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Mautic credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Mautic API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Mautic.

### Can the AI change my Mautic data?

Yes, if you approve it. 6 of the 15 Mautic tools can create or change data. The other 9 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`mautic_usage_status` is free). They do not change the limits of the Mautic API, which still apply. Each subscription covers this Mautic server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `mautic_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `mautic_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `mautic_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Mautic tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `mautic_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Mautic MCP server page](https://usefulapi.io/mautic/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
