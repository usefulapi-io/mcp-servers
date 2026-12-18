# Brewfather MCP server

> Read batches, readings, recipes and ingredient stock in Brewfather. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Brewfather).

- Server URL: https://brewfather.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/brewfather/

## Connect Brewfather to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Brewfather by UsefulAPI, URL https://brewfather.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Brewfather%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fbrewfather.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http brewfather https://brewfather.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install brewfather@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Brewfather by UsefulAPI' https://brewfather.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add brewfather --url https://brewfather.usefulapi.io/mcp`, then `codex mcp login brewfather`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Brewfather by UsefulAPI, URL https://brewfather.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Brewfather by UsefulAPI, URL https://brewfather.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://brewfather.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Brewfather User ID** and **Brewfather API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find your User ID and create an API key in Brewfather → **Settings → API keys**. Choose only the read scopes you need (batches.read, recipes.read, inventory.read). Your key is never shown to anyone.

## Example requests

- Which of my batches are fermenting right now, and what is the latest gravity reading for each?
- List my recipes that use Citra hops, with their style and batch size.
- How much Maris Otter do I have in inventory? Show items below 500 g.
- Show the brew-tracker status of my batch from last Saturday.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Brewfather server only.

## Tools (19)

### Read only (15)

- `brewfather_list_batches`: List batches. List brewing batches with name, batch number, status, brewer, brew date and recipe name. Filter by status.
- `brewfather_get_batch`: Get a batch. Get one batch with its measured values, status, dates and recipe.
- `brewfather_get_batch_readings`: List batch readings. List every stored reading (gravity, temperature, pressure) for one batch. Use the last-reading tool when only the latest value is needed.
- `brewfather_get_batch_last_reading`: Get the latest batch reading. Get the latest gravity, temperature and pressure reading of one batch.
- `brewfather_get_batch_brew_tracker`: Get the brew tracker. Get the stored brew-tracker status of one batch (current stage and position). Brewfather saves it only at certain events, so it can lag.
- `brewfather_list_recipes`: List recipes. List recipes with name, author, type, equipment and style.
- `brewfather_get_recipe`: Get a recipe. Get one recipe with its ingredients (fermentables, hops, yeasts, miscs), mash, fermentation and calculated values.
- `brewfather_list_fermentables`: List fermentables in inventory. List fermentables in the inventory with stock amount, supplier and type. Lists only items added or edited by hand, or with stock.
- `brewfather_get_fermentable`: Get a fermentable inventory item. Get one fermentable inventory item with its full details and stock amount.
- `brewfather_list_hops`: List hops in inventory. List hops in the inventory with stock amount, supplier and type. Lists only items added or edited by hand, or with stock.
- `brewfather_get_hop`: Get a hop inventory item. Get one hop inventory item with its full details and stock amount.
- `brewfather_list_miscs`: List miscellaneous ingredients in inventory. List miscellaneous ingredients in the inventory with stock amount, supplier and type. Lists only items added or edited by hand, or with stock.
- `brewfather_get_misc`: Get a misc inventory item. Get one misc inventory item with its full details and stock amount.
- `brewfather_list_yeasts`: List yeasts in inventory. List yeasts in the inventory with stock amount, supplier and type. Lists only items added or edited by hand, or with stock.
- `brewfather_get_yeast`: Get a yeast inventory item. Get one yeast inventory item with its full details and stock amount.

### Your UsefulAPI plan (4)

- `brewfather_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `brewfather_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Brewfather tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `brewfather_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Brewfather (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `brewfather_cancel_subscription`: Cancel the paid plan. Cancel every paid Brewfather subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run brewfather\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Brewfather in Claude or ChatGPT?

Check fermenting batches and their latest readings. Review the full readings of one batch. Review a recipe and its ingredients. Check ingredient stock. See [what you can do](https://usefulapi.io/brewfather/#uses) for the details.

### Is this an official Brewfather product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Brewfather. The server calls the Brewfather API with your own Brewfather access, so it sees only the data that your account can see.

### How do I connect Brewfather to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Brewfather by UsefulAPI** and the URL `https://brewfather.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Brewfather User ID** and **Brewfather API key**. Then turn on **Brewfather by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http brewfather https://brewfather.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/brewfather/#connect).

### How do I connect Brewfather to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Brewfather by UsefulAPI** and the URL `https://brewfather.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Brewfather User ID** and **Brewfather API key**. Then install **Brewfather by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Brewfather MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Brewfather User ID** and **Brewfather API key**. See [Before you connect](https://usefulapi.io/brewfather/#setup) for where to find them.

### Do I put my Brewfather key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Brewfather User ID** and **Brewfather API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Brewfather credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Brewfather API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Brewfather.

### Can the AI change my Brewfather data?

All 15 Brewfather tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`brewfather_usage_status` is free). They do not change the limits of the Brewfather API, which still apply. Each subscription covers this Brewfather server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `brewfather_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `brewfather_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `brewfather_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Brewfather tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `brewfather_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Brewfather MCP server page](https://usefulapi.io/brewfather/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
