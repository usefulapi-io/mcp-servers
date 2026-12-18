# Guru MCP server

> Search and read cards, list collections and create team cards in Guru. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Guru).

- Server URL: https://guru.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/guru/

## Connect Guru to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Guru by UsefulAPI, URL https://guru.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Guru%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fguru.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http guru https://guru.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install guru@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Guru by UsefulAPI' https://guru.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add guru --url https://guru.usefulapi.io/mcp`, then `codex mcp login guru`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Guru by UsefulAPI, URL https://guru.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Guru by UsefulAPI, URL https://guru.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://guru.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Guru login email** and **Guru API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

A **user token** can read and write cards. A **collection token** can only read. Your token is used only to call the Guru API on your behalf; it is never shown to anyone.

## Example requests

- Find the Guru cards about our refund policy and summarize them.
- List the collections I can access and the team members in each one.
- Create a team card titled 'Onboarding checklist' in the Sales collection.
- Show me the cards in the 'Product updates' folder, with their full detail.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Guru server only.

## Tools (11)

### Read only (6)

- `guru_whoami`: Get the connected Guru user. Return the Guru user or collection behind the connected token, with its team. Use it to check the login.
- `guru_search_cards`: Search cards. Search Guru knowledge cards by text. Returns at most 50 cards per call; use nextToken from the result to get the next page.
- `guru_get_card`: Get a card. Return one Guru card with its teams and collaborators, by card id.
- `guru_list_collections`: List collections. List the collections the connected user can access. Use the collection id with guru\_create\_card.
- `guru_list_folder_items`: List folder items. List the cards and folders directly inside one folder. Up to 50 items per call; use nextToken for more.
- `guru_list_team_members`: List team members. List the team members in the connected Guru team. Up to 50 per call; use nextToken for more.

### Changes data (1)

- `guru_create_card`: Create a card (writes to Guru). Create a new Guru card with a title and HTML or Markdown content. Shares it privately or with the team only (never public). Needs a user token: a collection token cannot write.

### Your UsefulAPI plan (4)

- `guru_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `guru_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Guru tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `guru_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Guru (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `guru_cancel_subscription`: Cancel the paid plan. Cancel every paid Guru subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run guru\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Guru in Claude or ChatGPT?

Find cards about a policy and read them. Browse a folder of cards. List the team members of the connected team. Create a team card in a collection. See [what you can do](https://usefulapi.io/guru/#uses) for the details.

### Is this an official Guru product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Guru. The server calls the Guru API with your own Guru access, so it sees only the data that your account can see.

### How do I connect Guru to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Guru by UsefulAPI** and the URL `https://guru.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Guru login email** and **Guru API token**. Then turn on **Guru by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http guru https://guru.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/guru/#connect).

### How do I connect Guru to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Guru by UsefulAPI** and the URL `https://guru.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Guru login email** and **Guru API token**. Then install **Guru by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Guru MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Guru login email** and **Guru API token**. See [Before you connect](https://usefulapi.io/guru/#setup) for where to find them.

### Do I put my Guru key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Guru login email** and **Guru API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Guru credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Guru API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Guru.

### Can the AI change my Guru data?

Yes, if you approve it. 1 of the 7 Guru tools can create or change data. The other 6 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`guru_usage_status` is free). They do not change the limits of the Guru API, which still apply. Each subscription covers this Guru server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `guru_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `guru_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `guru_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Guru tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `guru_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Guru MCP server page](https://usefulapi.io/guru/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
