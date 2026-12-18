# Apicbase MCP server

> Read recipes, ingredients, suppliers, stock and purchase orders in Apicbase. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Apicbase).

- Server URL: https://apicbase.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/apicbase/

## Connect Apicbase to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Apicbase by UsefulAPI, URL https://apicbase.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Apicbase%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fapicbase.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http apicbase https://apicbase.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install apicbase@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Apicbase by UsefulAPI' https://apicbase.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add apicbase --url https://apicbase.usefulapi.io/mcp`, then `codex mcp login apicbase`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Apicbase by UsefulAPI, URL https://apicbase.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Apicbase by UsefulAPI, URL https://apicbase.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://apicbase.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you enter your own Apicbase app's client ID and secret, then sign in with your Apicbase account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the application in Apicbase under **Library Settings \> API Settings** (the library needs the API module). Set the redirect URI to **https://apicbase.usefulapi.io/callback**, then enter the application's client ID and client secret on the login page. The secret is stored encrypted and is used only to sign you in and refresh your Apicbase access.

This server reads your library: outlets, users, suppliers, ingredients, recipes, menus, stock, purchase orders, waste events and search. It never changes data. It sees only what your Apicbase user can see. The API module must be enabled for your library (ask your Apicbase sales contact). It works on the library you connected. If you switch to another library in Apicbase, calls fail until you switch back or connect again. You can revoke access any time in Apicbase.

## Example requests

- Which recipes changed this week, and what does each one cost to make?
- List the suppliers of my library and their ordering details.
- Show the open purchase orders for the Main outlet.
- Search my library for everything that contains 'butter'.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Apicbase server only.

## Tools (26)

### Read only (22)

- `apicbase_get_active_library`: Get the active library. The library these tools read (id, name, status) and the signed-in user's name. Start here to check the connection.
- `apicbase_list_libraries`: List libraries. Every library the signed-in user can access (id, name, status). Switching libraries in Apicbase changes the active library.
- `apicbase_get_currency`: Get the default currency. The library's default currency (code, symbol, name). Monetary values are shown in this currency.
- `apicbase_list_custom_fields`: List custom field definitions. The custom fields defined in the library, with their type and the model they apply to. Use them to read custom values on other records.
- `apicbase_list_outlets`: List outlets. The outlets (locations) of the library, one page at a time, with their details.
- `apicbase_list_users`: List users. The users of the library, one page at a time. The reply includes each user's name and email.
- `apicbase_get_user`: Get a user. One user of the library by id, with the roles and outlets they hold.
- `apicbase_list_user_roles`: List user roles. The user roles defined in the library. Roles set what each user may do in Apicbase.
- `apicbase_list_suppliers`: List suppliers. The suppliers of the library, one page at a time.
- `apicbase_get_supplier`: Get a supplier. One supplier by id, with its contact and ordering details.
- `apicbase_list_supplier_packages`: List supplier packages. The supplier packages (how a supplier sells a stock item: package size, article number, price), one page at a time.
- `apicbase_list_ingredients`: List ingredients. The ingredients of the library, one page at a time. Filter by name, supplier or the last change date.
- `apicbase_get_ingredient`: Get an ingredient. One ingredient by id, with its composition and allergen data.
- `apicbase_list_recipes`: List recipes. The recipes of the library, one page at a time. Filter by name, outlet or the last change date.
- `apicbase_get_recipe`: Get a recipe. One recipe by id: its yield, sell price, outlet prices and nutrition summary. Ingredient lines are in the reply.
- `apicbase_get_recipe_financials`: Get recipe financials. The food cost and margin of one recipe, optionally for one outlet.
- `apicbase_list_menus`: List menus. The menus of the library, one page at a time. Filter by name or the last change date.
- `apicbase_list_stock_items`: List stock items. The stock items of the library (what is counted and ordered), one page at a time.
- `apicbase_list_waste_events`: List waste events. The waste events recorded for one outlet (stock thrown away), one page at a time.
- `apicbase_list_purchase_orders`: List purchase orders. The purchase orders of the library, one page at a time. Filter by supplier, outlet or status.
- `apicbase_get_purchase_order`: Get a purchase order. One purchase order by id, with its lines.
- `apicbase_global_search`: Search the library. Search ingredients, recipes, menus, stock items, purchase orders and more for a text. The reply groups the hits by type.

### Your UsefulAPI plan (4)

- `apicbase_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `apicbase_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Apicbase tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `apicbase_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Apicbase (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `apicbase_cancel_subscription`: Cancel the paid plan. Cancel every paid Apicbase subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run apicbase\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Apicbase in Claude or ChatGPT?

Check the food cost of a recipe. Find everything that contains an ingredient. Compare the supplier packages of a stock item. Review the purchase orders of an outlet. Check the waste recorded at an outlet. See [what you can do](https://usefulapi.io/apicbase/#uses) for the details.

### Is this an official Apicbase product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Apicbase. The server calls the Apicbase API with your own Apicbase access, so it sees only the data that your account can see.

### How do I connect Apicbase to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Apicbase by UsefulAPI** and the URL `https://apicbase.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your own **Apicbase** app's client ID and secret, then sign in and approve the access. Then turn on **Apicbase by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http apicbase https://apicbase.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/apicbase/#connect).

### How do I connect Apicbase to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Apicbase by UsefulAPI** and the URL `https://apicbase.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your own **Apicbase** app's client ID and secret, then sign in and approve the access. Then install **Apicbase by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Apicbase MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in with your own Apicbase API app (see [Before you connect](https://usefulapi.io/apicbase/#setup)). You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

A Apicbase account with API access and your own Apicbase API app (its client ID and secret). See [Before you connect](https://usefulapi.io/apicbase/#setup) for how to create it.

### Do I add an Authorization header to the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you enter your own Apicbase app's client ID and secret, then sign in with your Apicbase account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Apicbase credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Apicbase API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. You can revoke the access in Apicbase at any time.

### Can the AI change my Apicbase data?

All 22 Apicbase tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`apicbase_usage_status` is free). They do not change the limits of the Apicbase API, which still apply. Each subscription covers this Apicbase server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `apicbase_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `apicbase_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `apicbase_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Apicbase tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `apicbase_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Apicbase MCP server page](https://usefulapi.io/apicbase/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
