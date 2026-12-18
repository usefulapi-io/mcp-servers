# Roadmunk MCP server

> Read roadmaps, items and milestones; create and update items and milestones in Roadmunk. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Roadmunk).

- Server URL: https://roadmunk.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/roadmunk/

## Connect Roadmunk to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Roadmunk by UsefulAPI, URL https://roadmunk.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Roadmunk%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Froadmunk.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http roadmunk https://roadmunk.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install roadmunk@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Roadmunk by UsefulAPI' https://roadmunk.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add roadmunk --url https://roadmunk.usefulapi.io/mcp`, then `codex mcp login roadmunk`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Roadmunk by UsefulAPI, URL https://roadmunk.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Roadmunk by UsefulAPI, URL https://roadmunk.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://roadmunk.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Roadmunk API access token** and **Region**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

An account admin creates it in Roadmunk → **Account Settings → Integrations → API Tokens**. API tokens need the Business plan or higher. The token has admin-level access to the whole account. It is used only to call the API on your behalf and to derive a private account id.

## Example requests

- List my roadmaps and tell me which ones changed this month.
- Show all items on the Q1 product roadmap that have no end date.
- Create a milestone called 'Public beta' on the Platform roadmap for 2027-03-01.
- Which users have the reviewer role in our Roadmunk account?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Roadmunk server only.

## Tools (18)

### Read only (10)

- `roadmunk_get_account`: Get account details. Get the Roadmunk account: company name, billing contact and plan (package limits). Good first call to confirm the connection. GraphQL: account.
- `roadmunk_list_users`: List users. List users of the account with role and last login. Optionally filter by role or a search string. GraphQL: users.
- `roadmunk_get_user`: Get a user. Get one user by id. GraphQL: user(userID).
- `roadmunk_list_roadmaps`: List roadmaps. List roadmaps with title and last update (milliseconds since Unix epoch). Optionally search by title. Archived roadmaps are left out unless asked. GraphQL: roadmaps.
- `roadmunk_get_roadmap`: Get a roadmap. Get one roadmap by id, with its first 50 fields, items and milestones (hasMore says if more exist). Use roadmunk\_list\_items / roadmunk\_list\_milestones for more. GraphQL: roadmap(roadmapID).
- `roadmunk_list_items`: List or search roadmap items. Search roadmap items by text, optionally inside one roadmap. An item has dates or a bucket (time period), not both. GraphQL: items.
- `roadmunk_get_item`: Get a roadmap item. Get one item by id with its field values, key dates, parent and sub-items (first 50 of each; if hasMore is true, pass a higher nested\_offset to read the next 50 of every list). GraphQL: item(itemID).
- `roadmunk_list_milestones`: List or search milestones. Search milestones by text, optionally inside one roadmap. A milestone has one date. GraphQL: milestones.
- `roadmunk_get_milestone`: Get a milestone. Get one milestone by id with its field values (first 50; if hasMore is true, pass a higher fields\_offset). GraphQL: milestone(milestoneID).
- `roadmunk_get_field`: Get a field definition. Get one roadmap or account field by id: name, type and, for list fields, the allowed values (first 100; if hasMore is true, pass a higher values\_offset); for number fields the format. GraphQL: field(fieldID).

### Changes data (4)

- `roadmunk_create_item`: Create a roadmap item (WRITE). WRITE: create a new item on a roadmap. Changes live data (Roadmunk has no test environment). Give dates OR a bucket, not both. GraphQL: createItem.
- `roadmunk_update_item`: Update a roadmap item (WRITE). WRITE: change an item. Only the arguments you pass change. Changes live data. GraphQL: updateItem.
- `roadmunk_create_milestone`: Create a milestone (WRITE). WRITE: create a milestone on a roadmap. Changes live data. GraphQL: createMilestone.
- `roadmunk_update_milestone`: Update a milestone (WRITE). WRITE: change a milestone. Only the arguments you pass change. Changes live data. GraphQL: updateMilestone.

### Your UsefulAPI plan (4)

- `roadmunk_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `roadmunk_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Roadmunk tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `roadmunk_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Roadmunk (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `roadmunk_cancel_subscription`: Cancel the paid plan. Cancel every paid Roadmunk subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run roadmunk\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Roadmunk in Claude or ChatGPT?

Summarize a roadmap for a status update. Find items by keyword. Add a new item to a roadmap. Move an item after a plan change. Track and plan milestones. See [what you can do](https://usefulapi.io/roadmunk/#uses) for the details.

### Is this an official Roadmunk product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Roadmunk. The server calls the Roadmunk API with your own Roadmunk access, so it sees only the data that your account can see.

### How do I connect Roadmunk to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Roadmunk by UsefulAPI** and the URL `https://roadmunk.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Roadmunk API access token** and **Region**. Then turn on **Roadmunk by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http roadmunk https://roadmunk.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/roadmunk/#connect).

### How do I connect Roadmunk to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Roadmunk by UsefulAPI** and the URL `https://roadmunk.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Roadmunk API access token** and **Region**. Then install **Roadmunk by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Roadmunk MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Roadmunk API access token** and **Region**. See [Before you connect](https://usefulapi.io/roadmunk/#setup) for where to find them.

### Do I put my Roadmunk key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Roadmunk API access token** and **Region**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Roadmunk credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Roadmunk API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Roadmunk.

### Can the AI change my Roadmunk data?

Yes, if you approve it. 4 of the 14 Roadmunk tools can create or change data. The other 10 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`roadmunk_usage_status` is free). They do not change the limits of the Roadmunk API, which still apply. Each subscription covers this Roadmunk server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `roadmunk_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `roadmunk_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `roadmunk_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Roadmunk tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `roadmunk_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Roadmunk MCP server page](https://usefulapi.io/roadmunk/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
