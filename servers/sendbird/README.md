# Sendbird MCP server

> Chat users, channels, members, and messages from your AI client. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Sendbird).

- Server URL: https://sendbird.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/sendbird/

## Connect Sendbird to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Sendbird by UsefulAPI, URL https://sendbird.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Sendbird%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsendbird.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http sendbird https://sendbird.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install sendbird@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Sendbird by UsefulAPI' https://sendbird.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add sendbird --url https://sendbird.usefulapi.io/mcp`, then `codex mcp login sendbird`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Sendbird by UsefulAPI, URL https://sendbird.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Sendbird by UsefulAPI, URL https://sendbird.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://sendbird.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Sendbird Application ID** and **Sendbird API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find both in the Sendbird Dashboard → **Settings → Application → General** (Application ID) and **API tokens** (master or secondary token). Your credentials are used only to call the API on your behalf and to derive a private account id; they are never shown to anyone.

## Example requests

- Find chat users in our app whose nickname starts with Jane.
- Which group channels does user jane\_smith belong to?
- Show the last messages in our support group channel.
- Create a group chat channel called Support Team with users jane\_smith and tom\_brown.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr, 100,000 tool calls / month
- Max: $95/mo · $950/yr, 1,000,000 tool calls / month

Each paid plan covers this Sendbird server only.

## Tools (18)

### Read only (10)

- `sendbird_list_users`: List users. List the users in the application. Supports filtering by activity, nickname, ids, and metadata. Platform API: GET /users. Returns { users\[\], next }.
- `sendbird_get_user`: Get a user. Fetch a single user by user\_id.
- `sendbird_list_group_channels`: List group channels. List group channels in the application, with rich filtering (name, members, distinct/public/super mode). Platform API: GET /group\_channels. Returns { channels\[\], next }.
- `sendbird_get_group_channel`: Get a group channel. Fetch a single group channel by URL, optionally with members and receipts.
- `sendbird_list_group_channel_members`: List group channel members. List the members of a group channel. Platform API: GET /group\_channels/{channel\_url}/members. Returns { members\[\], next }.
- `sendbird_list_group_channels_by_user`: List a user's group channels. List the group channels a given user belongs to. Platform API: GET /users/{user\_id}/my\_group\_channels. Returns { channels\[\], next }.
- `sendbird_list_open_channels`: List open channels. List open (public, participant-based) channels. Platform API: GET /open\_channels. Returns { channels\[\], next }.
- `sendbird_get_open_channel`: Get an open channel. Fetch a single open channel by URL.
- `sendbird_list_messages`: List messages. List messages in a channel, anchored at a timestamp or message id. Provide EITHER message\_ts (unix ms) OR message\_id. Platform API: GET /{channel\_type}/{channel\_url}/messages. Returns { messages\[\] }.
- `sendbird_request`: Raw GET request. Power-user escape hatch: issue a raw GET to any Chat Platform API v3 path not wrapped by a dedicated tool (e.g. /group\_channels/{url}/messages/{id}, /report, /applications/settings\_global). READ-ONLY — GET only. Platform API: GET {path}.

### Changes data (4)

- `sendbird_send_message`: Send a message. MUTATES Sendbird data: sends a message into a channel as a user (MESG) or as an admin (ADMM). File/multipart messages are not supported.
- `sendbird_create_user`: Create a user. MUTATES Sendbird data: creates a new user.
- `sendbird_update_user`: Update a user. MUTATES Sendbird data: partially updates a user's profile. Only provided fields change.
- `sendbird_create_group_channel`: Create a group channel. MUTATES Sendbird data: creates a group channel with the given members.

### Your UsefulAPI plan (4)

- `sendbird_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `sendbird_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Sendbird tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `sendbird_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Sendbird (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `sendbird_cancel_subscription`: Cancel the paid plan. Cancel every paid Sendbird subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run sendbird\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Sendbird in Claude or ChatGPT?

Find chat users by nickname or id. See which channels a user is in. Read the latest messages of a channel. Browse open channels. Create users and group channels, update users, send messages. See [what you can do](https://usefulapi.io/sendbird/#uses) for the details.

### Is this an official Sendbird product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Sendbird. The server calls the Sendbird API with your own Sendbird access, so it sees only the data that your account can see.

### How do I connect Sendbird to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Sendbird by UsefulAPI** and the URL `https://sendbird.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Sendbird Application ID** and **Sendbird API token**. Then turn on **Sendbird by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http sendbird https://sendbird.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/sendbird/#connect).

### How do I connect Sendbird to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Sendbird by UsefulAPI** and the URL `https://sendbird.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Sendbird Application ID** and **Sendbird API token**. Then install **Sendbird by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Sendbird MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Sendbird Application ID** and **Sendbird API token**. See [Before you connect](https://usefulapi.io/sendbird/#setup) for where to find them.

### Do I put my Sendbird key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Sendbird Application ID** and **Sendbird API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Sendbird credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Sendbird API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Sendbird.

### Can the AI change my Sendbird data?

Yes, if you approve it. 4 of the 14 Sendbird tools can create or change data. The other 10 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`sendbird_usage_status` is free). They do not change the limits of the Sendbird API, which still apply. Each subscription covers this Sendbird server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `sendbird_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `sendbird_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `sendbird_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Sendbird tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `sendbird_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Sendbird MCP server page](https://usefulapi.io/sendbird/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
