# Klaviyo MCP server

> Read lists, profiles, campaigns and flows, and create lists or update profiles in Klaviyo. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Klaviyo).

- Server URL: https://klaviyo.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/klaviyo/

## Connect Klaviyo to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Klaviyo by UsefulAPI, URL https://klaviyo.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Klaviyo%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fklaviyo.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http klaviyo https://klaviyo.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install klaviyo@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Klaviyo by UsefulAPI' https://klaviyo.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add klaviyo --url https://klaviyo.usefulapi.io/mcp`, then `codex mcp login klaviyo`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Klaviyo by UsefulAPI, URL https://klaviyo.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Klaviyo by UsefulAPI, URL https://klaviyo.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://klaviyo.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Klaviyo private API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Klaviyo → **Settings → API keys → Create Private API Key**. A read-only key covers the list, profile, flow and campaign reads; the write tools need a full-access key or a custom key with the write scopes. The key is used only to call the API on your behalf and is never shown to anyone.

## Example requests

- Which of my lists grew the most this month?
- Show me the live flows and their status.
- Find the profile for alice@example.com and list the lists she is in.
- Create a list called VIP Customers and add these two profile ids to it.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Klaviyo server only.

## Tools (23)

### Read only (15)

- `klaviyo_get_account`: Get account. Get the Klaviyo account the private API key belongs to (name, contact information, industry, timezone). Good first call to confirm the connection.
- `klaviyo_list_lists`: List lists. List the account's lists (static audiences used for sends, flow triggers and signup forms), with names and creation dates.
- `klaviyo_get_list`: Get list. Get one list by id, with its name and timestamps.
- `klaviyo_list_profiles_in_list`: List profiles in a list. List the profiles (contacts) that belong to one list, with their email, phone and properties.
- `klaviyo_list_profiles`: List profiles. List profiles (contacts). Filter by email, phone\_number, external\_id or id, e.g. equals(email,"a@example.com"). Returns personal data: use only for the account owner's own contacts.
- `klaviyo_get_profile`: Get profile. Get one profile (contact) by id with its attributes and properties.
- `klaviyo_list_segments`: List segments. List the account's segments (dynamic audiences defined by conditions), with names and timestamps.
- `klaviyo_list_campaigns`: List campaigns. List campaigns with name, status and timestamps. Filter by name, archived, builder, created\_at or updated\_at, e.g. contains(name,"Black Friday").
- `klaviyo_get_campaign`: Get campaign. Get one campaign by id: name, status, send time and audience settings.
- `klaviyo_list_flows`: List flows. List automation flows with name, status (live, draft, manual) and trigger type. Filter by name, status or archived, e.g. equals(status,"live").
- `klaviyo_get_flow`: Get flow. Get one flow by id: name, status, trigger type and timestamps.
- `klaviyo_list_metrics`: List metrics. List the metrics (event types such as Placed Order or Opened Email) that the account tracks. Use the metric ids in klaviyo\_list\_events.
- `klaviyo_list_events`: List events. List tracked events (activity such as orders or email opens). Filter by metric\_id, profile\_id or datetime, e.g. equals(metric\_id,"ABC123"). Returns personal data: use only for the account owner's own contacts.
- `klaviyo_list_templates`: List templates. List the account's email and SMS templates with names and timestamps.
- `klaviyo_list_tags`: List tags. List the account's tags, which group campaigns, flows and lists.

### Changes data (4)

- `klaviyo_create_list`: Create list. Create a new empty list with the given name. Creates a record only; it sends nothing.
- `klaviyo_add_profiles_to_list`: Add profiles to list. Add existing profiles to a list by profile id (max 100 per call). Does not change consent. Adding a profile can trigger flows that start on list membership.
- `klaviyo_create_profile`: Create profile. Create a profile (contact) from email, phone, names, external id and custom properties. It does not subscribe the contact to marketing. Klaviyo returns 409 if the profile exists.
- `klaviyo_update_profile`: Update profile. Update the given fields of one profile by id. Fields you omit stay unchanged.

### Your UsefulAPI plan (4)

- `klaviyo_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `klaviyo_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Klaviyo tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `klaviyo_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Klaviyo (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `klaviyo_cancel_subscription`: Cancel the paid plan. Cancel every paid Klaviyo subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run klaviyo\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Klaviyo in Claude or ChatGPT?

Review campaigns and flows. Check the profiles in a list. Find a contact and its properties. Build a list of selected customers. Add a new contact or correct one. See [what you can do](https://usefulapi.io/klaviyo/#uses) for the details.

### Is this an official Klaviyo product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Klaviyo. The server calls the Klaviyo API with your own Klaviyo access, so it sees only the data that your account can see.

### How do I connect Klaviyo to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Klaviyo by UsefulAPI** and the URL `https://klaviyo.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Klaviyo private API key**. Then turn on **Klaviyo by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http klaviyo https://klaviyo.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/klaviyo/#connect).

### How do I connect Klaviyo to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Klaviyo by UsefulAPI** and the URL `https://klaviyo.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Klaviyo private API key**. Then install **Klaviyo by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Klaviyo MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Klaviyo private API key**. See [Before you connect](https://usefulapi.io/klaviyo/#setup) for where to find it.

### Do I put my Klaviyo key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Klaviyo private API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Klaviyo credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Klaviyo API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Klaviyo.

### Can the AI change my Klaviyo data?

Yes, if you approve it. 4 of the 19 Klaviyo tools can create or change data. The other 15 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`klaviyo_usage_status` is free). They do not change the limits of the Klaviyo API, which still apply. Each subscription covers this Klaviyo server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `klaviyo_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `klaviyo_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `klaviyo_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Klaviyo tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `klaviyo_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Klaviyo MCP server page](https://usefulapi.io/klaviyo/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
