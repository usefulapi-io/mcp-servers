# Raisely MCP server

> Read campaigns, donations, profiles and supporters; record offline donations and upsert users. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Raisely).

- Server URL: https://raisely.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/raisely/

## Connect Raisely to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Raisely by UsefulAPI, URL https://raisely.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Raisely%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fraisely.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http raisely https://raisely.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install raisely@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Raisely by UsefulAPI' https://raisely.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add raisely --url https://raisely.usefulapi.io/mcp`, then `codex mcp login raisely`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Raisely by UsefulAPI, URL https://raisely.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Raisely by UsefulAPI, URL https://raisely.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://raisely.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Raisely campaign Private API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Raisely campaign admin → **Settings → Developers**. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- How much has each of our campaigns raised so far?
- List the donations received in the last 7 days with donor names and amounts.
- Show the giving history for donor Jane Smith.
- Add a supporter named Jane Smith with the email jane.smith@example.com.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr, 100,000 tool calls / month
- Max: $95/mo · $950/yr, 1,000,000 tool calls / month

Each paid plan covers this Raisely server only.

## Tools (27)

### Read only (19)

- `raisely_get_authenticated_user`: Get authenticated user. Verify credentials and show the currently authenticated user plus their privileges. Raisely API: GET /authenticate. Use this first to confirm RAISELY\_API\_KEY works. Returns { data:{...} }.
- `raisely_list_campaigns`: List campaigns. List fundraising campaigns. Raisely API: GET /campaigns. Returns the list envelope { data:\[...\], pagination }.
- `raisely_get_campaign`: Get a campaign. Fetch a single campaign by id or path/slug. Raisely API: GET /campaigns/{campaign}. Returns { data:{...} }.
- `raisely_list_profiles`: List fundraising profiles. List fundraising profiles (individual/team fundraising pages). Raisely API: GET /profiles. Filter via `params` (e.g. campaign, type, sort, order). Returns { data:\[...\], pagination }.
- `raisely_get_profile`: Get a fundraising profile. Fetch a single fundraising profile by path (a URL slug OR the uuid — a string either way). Raisely API: GET /profiles/{path}. Returns { data:{...} }.
- `raisely_list_donations`: List donations. List donations. Raisely API: GET /donations. Filter via `params` (e.g. campaign, status, sort, order). Returns { data:\[...\], pagination }.
- `raisely_get_donation`: Get a donation. Fetch a single donation by uuid. Raisely API: GET /donations/{uuid}. Returns { data:{...} }.
- `raisely_list_users`: List users. List users (donors/supporters/fundraisers). Raisely API: GET /users. Filter via `params`. Returns { data:\[...\], pagination }.
- `raisely_get_user`: Get a user. Fetch a single user (donor/supporter) by uuid. Raisely API: GET /users/{uuid}. Returns { data:{...} }.
- `raisely_list_subscriptions`: List subscriptions. List subscriptions (recurring donations). Raisely API: GET /subscriptions. Filter via `params`. Returns { data:\[...\], pagination }.
- `raisely_get_subscription`: Get a subscription. Fetch a single subscription (recurring donation) by uuid. Raisely API: GET /subscriptions/{uuid}. Returns { data:{...} }.
- `raisely_list_posts`: List posts. List posts (campaign/profile updates). Raisely API: GET /posts. Filter via `params`. Returns { data:\[...\], pagination }.
- `raisely_list_orders`: List orders. List orders (ticket/product purchases). Raisely API: GET /orders. Filter via `params`. Returns { data:\[...\], pagination }.
- `raisely_list_segments`: List segments. List saved audience segments. Raisely API: GET /segments. Returns { data:\[...\], pagination }.
- `raisely_list_tags`: List tags. List tags used to label records. Raisely API: GET /tags. Returns { data:\[...\], pagination }.
- `raisely_list_campaign_donations`: List a campaign's donations. Convenience: list donations for a specific campaign. Raisely API: GET /campaigns/{campaign}/donations. Returns { data:\[...\], pagination }.
- `raisely_list_campaign_profiles`: List a campaign's profiles. Convenience: list fundraising profiles for a specific campaign. Raisely API: GET /campaigns/{campaign}/profiles. Returns { data:\[...\], pagination }.
- `raisely_list_user_donations`: List a user's donations. Convenience: a donor's giving history. Raisely API: GET /users/{uuid}/donations. Returns { data:\[...\], pagination }.
- `raisely_request`: Raw read request. Power-user escape hatch: GET any Raisely API path not wrapped by a dedicated tool. READ-ONLY — only GET is allowed. Pass the FULL API path after the base, starting with a slash, INCLUDING any query string, e.g. "/subscriptions/{uuid}/donations" or "/donations?limit=50". Returns the parsed JSON.

### Changes data (4)

- `raisely_create_donation`: Record a donation. MUTATES Raisely data: records a donation (use for OFFLINE/manual donations — e.g. cash or cheque). Raisely API: POST /donations with the body wrapped as { data: {...} }. Required by the API: amount (integer, in cents/smallest currency unit), currency (3-letter code), email (donor), type (ONLINE or OFFLINE), method (payment gateway, e.g. OFFLINE). Link it to a campaign/profile via campaignUuid/profileUuid. Everything else (firstName, lastName, message, date, items, public, private, ...) goes through `fields`. Returns the created donation.
- `raisely_upsert_user`: Upsert a user. MUTATES Raisely data: creates OR updates a supporter/donor, matched by email (safer than a plain create — no duplicates). Raisely API: POST /users/upsert with the body wrapped as { data: {...} }. Typed: email (the match key), firstName, lastName; everything else (phoneNumber, address, public, private, ...) via `fields`. Returns the upserted user.
- `raisely_update_profile`: Update a fundraising profile. MUTATES Raisely data: updates a fundraising profile's goal/name/story. Raisely API: PATCH /profiles/{path} with the body wrapped as { data: {...} } (only included fields change). Use `fields` for goal, name, description/story, public, private, and any other documented field. Set overwriteCustomFields:true to overwrite (rather than preserve) unspecified custom fields. The path is never sent in the body.
- `raisely_create_post`: Create a post. MUTATES Raisely data: publishes a post (a campaign/profile update). Raisely API: POST /posts with the body wrapped as { data: {...} }. Required by the API: path (the post's URL slug), body (the content), photoUrl. Link it to a profile via profileUuid (pass through `fields`). Extra fields (title, date, ...) via `fields`. Returns the created post.

### Your UsefulAPI plan (4)

- `raisely_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `raisely_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Raisely tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `raisely_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Raisely (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `raisely_cancel_subscription`: Cancel the paid plan. Cancel every paid Raisely subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run raisely\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Raisely in Claude or ChatGPT?

Compare our fundraising campaigns. List recent donations for a campaign. Show the giving history of a donor. Review recurring donations. Record an offline donation. Look up or add a supporter. See [what you can do](https://usefulapi.io/raisely/#uses) for the details.

### Is this an official Raisely product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Raisely. The server calls the Raisely API with your own Raisely access, so it sees only the data that your account can see.

### How do I connect Raisely to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Raisely by UsefulAPI** and the URL `https://raisely.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Raisely campaign Private API key**. Then turn on **Raisely by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http raisely https://raisely.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/raisely/#connect).

### How do I connect Raisely to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Raisely by UsefulAPI** and the URL `https://raisely.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Raisely campaign Private API key**. Then install **Raisely by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Raisely MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Raisely campaign Private API key**. See [Before you connect](https://usefulapi.io/raisely/#setup) for where to find it.

### Do I put my Raisely key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Raisely campaign Private API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Raisely credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Raisely API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Raisely.

### Can the AI change my Raisely data?

Yes, if you approve it. 4 of the 23 Raisely tools can create or change data. The other 19 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`raisely_usage_status` is free). They do not change the limits of the Raisely API, which still apply. Each subscription covers this Raisely server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `raisely_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `raisely_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `raisely_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Raisely tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `raisely_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Raisely MCP server page](https://usefulapi.io/raisely/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
