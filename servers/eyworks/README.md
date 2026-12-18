# eyworks MCP server

> Read companies, nurseries, rooms, employees, children and availability in eyworks. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by eyworks).

- Server URL: https://eyworks.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/eyworks/

## Connect eyworks to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name eyworks by UsefulAPI, URL https://eyworks.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=eyworks%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Feyworks.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http eyworks https://eyworks.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install eyworks@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'eyworks by UsefulAPI' https://eyworks.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add eyworks --url https://eyworks.usefulapi.io/mcp`, then `codex mcp login eyworks`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name eyworks by UsefulAPI, URL https://eyworks.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name eyworks by UsefulAPI, URL https://eyworks.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://eyworks.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **eyworks tenant (the part before .eylog.co.uk)**, **Client ID** and **Client secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Your eyworks API licence must be active for each nursery you connect. Ask eyworks support (support@eyworks.co.uk) for these credentials. The secret is used only to request access tokens on your behalf and is never shown to anyone.

## Example requests

- Which nurseries are in our company, and what are their guids?
- How many children are active at our Milton Keynes nursery this month?
- Which rooms does our nursery have, and what is their capacity?
- Show the staff who started at the nursery in January 2026.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this eyworks server only.

## Tools (12)

### Read only (8)

- `eyworks_list_companies`: List companies. List the companies your eyworks API client can access, with their guids. Start here to find the company and nursery ids.
- `eyworks_get_company`: Get a company. Get one company: name, address, legal registration and contact details.
- `eyworks_list_company_nurseries`: List a company's nurseries. List the nurseries of one company that your client can access, with their guids, names and tags.
- `eyworks_get_nursery`: Get a nursery. Get one nursery: address, contact, capacity, opening hours and tags.
- `eyworks_list_rooms`: List a nursery's rooms. List the rooms of one nursery with their capacity and age ranges.
- `eyworks_list_employees`: List a nursery's employees. List the employees of one nursery, with status, start and leave dates. Personal data: use only for the nursery's own purposes.
- `eyworks_list_children`: List a nursery's children. List the child records of one nursery, with status, start and leave dates and date of birth. Personal data about children: use only for the nursery's own purposes.
- `eyworks_get_availability`: Get nursery availability. Get the availability of one nursery, as a nursery-level breakdown. Needs the availability:read scope.

### Your UsefulAPI plan (4)

- `eyworks_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `eyworks_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the eyworks tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `eyworks_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for eyworks (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `eyworks_cancel_subscription`: Cancel the paid plan. Cancel every paid eyworks subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run eyworks\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with eyworks in Claude or ChatGPT?

Find the nurseries of a company. Read the details of a nursery. Check rooms and availability. Count active children at a nursery. Review staff start and leave dates. See [what you can do](https://usefulapi.io/eyworks/#uses) for the details.

### Is this an official eyworks product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by eyworks. The server calls the eyworks API with your own eyworks access, so it sees only the data that your account can see.

### How do I connect eyworks to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **eyworks by UsefulAPI** and the URL `https://eyworks.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **eyworks tenant (the part before .eylog.co.uk)**, **Client ID** and **Client secret**. Then turn on **eyworks by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http eyworks https://eyworks.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/eyworks/#connect).

### How do I connect eyworks to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **eyworks by UsefulAPI** and the URL `https://eyworks.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **eyworks tenant (the part before .eylog.co.uk)**, **Client ID** and **Client secret**. Then install **eyworks by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted eyworks MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **eyworks tenant (the part before .eylog.co.uk)**, **Client ID** and **Client secret**. See [Before you connect](https://usefulapi.io/eyworks/#setup) for where to find them.

### Do I put my eyworks key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **eyworks tenant (the part before .eylog.co.uk)**, **Client ID** and **Client secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my eyworks credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the eyworks API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in eyworks.

### Can the AI change my eyworks data?

All 8 eyworks tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`eyworks_usage_status` is free). They do not change the limits of the eyworks API, which still apply. Each subscription covers this eyworks server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `eyworks_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `eyworks_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `eyworks_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a eyworks tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `eyworks_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [eyworks MCP server page](https://usefulapi.io/eyworks/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
