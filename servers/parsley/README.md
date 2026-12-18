# Parsley MCP server

> Read Parsley menu items, nutrition, allergens, ingredients and events; record event sales and waste. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Parsley).

- Server URL: https://parsley.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/parsley/

## Connect Parsley to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Parsley by UsefulAPI, URL https://parsley.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Parsley%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fparsley.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http parsley https://parsley.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install parsley@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Parsley by UsefulAPI' https://parsley.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add parsley --url https://parsley.usefulapi.io/mcp`, then `codex mcp login parsley`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Parsley by UsefulAPI, URL https://parsley.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Parsley by UsefulAPI, URL https://parsley.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://parsley.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Parsley API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Generate an API key in your **Parsley account** (the Open API is switched on per account; if you do not see API keys, ask Parsley support at devel@parsleyapp.com). The key acts with the permissions of the user who created it. Your key is used only to call the Parsley API on your behalf; it is never shown to anyone.

## Example requests

- Which of our recipes contain peanuts or tree nuts?
- Show the nutrition facts and ingredient list for the lemon chicken.
- What events are on the calendar next week and which menu does each use?
- Record 12 portions sold and 2 wasted of the soup of the day on today's cafe event.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per API key, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per API key, 100,000 tool calls / month
- Max: $95/mo · $950/yr per API key, 1,000,000 tool calls / month

Each paid plan covers this Parsley server only.

## Tools (19)

### Read only (11)

- `parsley_list_menu_items`: List menu items. List the recipes, sub-recipes and ingredients in the Parsley account that can be used on events: id, name, item number, price, tags, active flag, chef and last-modified time. Use the ids with parsley\_get\_menu\_item for nutrition, allergens and ingredients, and on events. The API returns the whole list at once; search/limit/offset slice it here (25 per page by default; page with next\_offset).
- `parsley_get_menu_item`: Get menu item (nutrition, allergens, ingredients). One menu item in full: names, description, price, cost, shelf life, serving size, nutrition facts (nutrients), the allergen flags and allergen text, dietary characteristics (meat, pork, corn, poultry) and the ingredient list. The photo link is returned without its access token.
- `parsley_list_menus`: List menus. List the menus (menu plans) in the account: id, name and last-modified time. Use the id with parsley\_get\_menu or when creating an event.
- `parsley_get_menu`: Get menu. One menu with its sections and the menu items in each section, and its serving stations.
- `parsley_list_ingredients`: List ingredients. List the ingredients that can be used in recipes: id, parent id, name, label name, item number, supported units, and whether a recipe uses it. The API returns the whole list at once; search/limit/offset slice it here.
- `parsley_get_ingredient`: Get ingredient (costing and suppliers). One ingredient in full: unit conversions, supported units, tags, the supply options (supplier, SKU, pack size, cost) used for costing and the preparations with yield. Parsley limits this call to 1 request every 3 seconds, so fetch ingredients one at a time.
- `parsley_list_events`: List events. List events (a workday, shift, service or catering event) that fall in a date window: id, name, type (standard, cafe-hot-bar, sale, forecast), date, start and end time, menu id. A bare date means the whole day in the account timezone.
- `parsley_get_event`: Get event. One event with its metadata and all line items (menu item, amount, unit, station, section).
- `parsley_list_serving_stations`: List serving stations. List the serving stations (id, name) that menu items and event line items can be assigned to.
- `parsley_list_chef_tags`: List chef tags. List the chef tags (id, name) that recipes are attributed to. Only meaningful for accounts with Chef IDs enabled.
- `parsley_list_chef_users`: List chef users. List the chef users of the account: id, email, join date, active flag, permission level and the chef tag they are tied to. Only meaningful for accounts with Chef IDs enabled.

### Changes data (4)

- `parsley_create_event`: Create event. WRITE: create an event (a workday, shift, service or catering event) in Parsley with its menu items. This changes the account's production plan and is NOT idempotent: calling it twice creates two events. Returns the new event id. Use parsley\_list\_events first to avoid duplicates.
- `parsley_update_event_covers`: Update event covers. WRITE: set the forecast and/or actual number of covers (guests served) on an event. Only the fields you pass change. actual\_covers works only on cafe/hot bar events. Setting the same values again has no further effect.
- `parsley_record_event_sales`: Record event sales. WRITE: push sold quantities per menu item to a cafe/hot bar event, which feeds Parsley's cost and usage reports. Other event types are refused by Parsley, as is a menu item with no made quantity on the event. Sending the same quantities again overwrites rather than adds.
- `parsley_record_waste_leftover`: Record waste and leftover. WRITE: push waste and/or leftover quantities per menu item to a cafe/hot bar event. If no sold quantity exists, Parsley derives it as made minus waste minus leftover. Parsley refuses amounts above what was made minus sold. Sending the same quantities again overwrites rather than adds.

### Your UsefulAPI plan (4)

- `parsley_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `parsley_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Parsley tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `parsley_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Parsley (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `parsley_cancel_subscription`: Cancel the paid plan. Cancel every paid Parsley subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run parsley\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Parsley in Claude or ChatGPT?

Find recipes that contain an allergen. Get nutrition facts and ingredients of a recipe. See upcoming events and their menus. Check ingredient costing and suppliers. Record sales and waste on a cafe event. Create an event or set its covers. See [what you can do](https://usefulapi.io/parsley/#uses) for the details.

### Is this an official Parsley product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Parsley. The server calls the Parsley API with your own Parsley access, so it sees only the data that your account can see.

### How do I connect Parsley to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Parsley by UsefulAPI** and the URL `https://parsley.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Parsley API key**. Then turn on **Parsley by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http parsley https://parsley.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/parsley/#connect).

### How do I connect Parsley to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Parsley by UsefulAPI** and the URL `https://parsley.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Parsley API key**. Then install **Parsley by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Parsley MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Parsley API key**. See [Before you connect](https://usefulapi.io/parsley/#setup) for where to find it.

### Do I put my Parsley key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Parsley API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Parsley credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Parsley API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Parsley.

### Can the AI change my Parsley data?

Yes, if you approve it. 4 of the 15 Parsley tools can create or change data. The other 11 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`parsley_usage_status` is free). They do not change the limits of the Parsley API, which still apply. Each subscription covers this Parsley server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `parsley_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `parsley_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `parsley_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Parsley tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `parsley_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Parsley MCP server page](https://usefulapi.io/parsley/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
