# Samita MCP server

> Read wholesale and volume pricing rules and their tiers in Samita. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Samita).

- Server URL: https://sami-wholesale-pricing-b2b.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/sami-wholesale-pricing-b2b/

## Connect Samita to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Samita by UsefulAPI, URL https://sami-wholesale-pricing-b2b.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Samita%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsami-wholesale-pricing-b2b.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http sami-wholesale-pricing-b2b https://sami-wholesale-pricing-b2b.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install sami-wholesale-pricing-b2b@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Samita by UsefulAPI' https://sami-wholesale-pricing-b2b.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add sami-wholesale-pricing-b2b --url https://sami-wholesale-pricing-b2b.usefulapi.io/mcp`, then `codex mcp login sami-wholesale-pricing-b2b`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Samita by UsefulAPI, URL https://sami-wholesale-pricing-b2b.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Samita by UsefulAPI, URL https://sami-wholesale-pricing-b2b.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://sami-wholesale-pricing-b2b.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Shopify shop domain** and **Samita API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the key in the Samita Wholesale B2B app for your store (the API needs the Gold plan and a production store). Your key is used only to call the Samita API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which wholesale pricing rules are active in my store?
- Show the volume pricing tiers for rule 1234.
- Which of my B2B price rules are drafts?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Samita server only.

## Tools (10)

### Read only (4)

- `samita_list_wholesale_pricings`: List wholesale pricing rules. List wholesale pricing rules (B2B price rules) of the store, with title, status and the customers and products each rule applies to. Samita's endpoint docs allow about 1 request per 5 minutes per store, so do not call this in a loop.
- `samita_get_wholesale_pricing`: Get a wholesale pricing rule. Get one wholesale pricing rule by id, with its customer and product rules and discount groups. Samita's endpoint docs allow about 1 request per 5 minutes per store, so do not call this in a loop.
- `samita_list_volume_pricings`: List volume pricing rules. List volume pricing rules (quantity or amount discount tiers) of the store, with title, status, type and the products each rule applies to. Samita's endpoint docs allow about 1 request per 5 minutes per store, so do not call this in a loop.
- `samita_get_volume_pricing`: Get a volume pricing rule. Get one volume pricing rule by id, with its type (quantity or amount), product rules and tier ranges. Samita's endpoint docs allow about 1 request per 5 minutes per store, so do not call this in a loop.

### Changes data (2)

- `samita_create_wholesale_pricing`: Create a wholesale pricing rule. WRITE: create a wholesale pricing rule: who gets it (all, logged-in, guests or customer tags), which products (all, products, collections or product tags), and the discount (percent, amount off, or a fixed price), for the whole rule or per variant. Previews until confirm is true: show the preview to the user and ask before confirm true. Refuses a title that already exists (use samita\_update\_wholesale\_pricing). Uses 2 requests of the store's daily Samita API quota (a title check and the create); the preview uses none. Needs an API key with Create permission. Samita has no rule priority field in its API.
- `samita_update_wholesale_pricing`: Update a wholesale pricing rule. WRITE: change one wholesale pricing rule, including activate or draft (status). Groups you leave out keep their saved value; a group you pass REPLACES the saved group completely (Samita merges nothing inside it): to add a product, pass every product id; to change one variant price, pass the whole discount\_for\_variants list (at most 16 products x 20 variants); active\_date {} removes the schedule, and an active\_date with only start\_at removes the end date. The changes are checked with the stored rule. Previews until confirm is true: the preview reads the rule (1 request of the daily Samita API quota) and shows the current and new values; show them to the user and ask before confirm true (2 more requests: read and update). Needs an API key with Update permission.

### Your UsefulAPI plan (4)

- `samita_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `samita_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Samita tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `samita_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Samita (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `samita_cancel_subscription`: Cancel the paid plan. Cancel every paid Samita subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run samita\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Samita in Claude or ChatGPT?

Review wholesale pricing rules and their customers. Check the volume pricing tiers of a rule. Find draft rules across both rule sets. See [what you can do](https://usefulapi.io/sami-wholesale-pricing-b2b/#uses) for the details.

### Is this an official Samita product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Samita. The server calls the Samita API with your own Samita access, so it sees only the data that your account can see.

### How do I connect Samita to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Samita by UsefulAPI** and the URL `https://sami-wholesale-pricing-b2b.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Shopify shop domain** and **Samita API key**. Then turn on **Samita by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http sami-wholesale-pricing-b2b https://sami-wholesale-pricing-b2b.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/sami-wholesale-pricing-b2b/#connect).

### How do I connect Samita to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Samita by UsefulAPI** and the URL `https://sami-wholesale-pricing-b2b.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Shopify shop domain** and **Samita API key**. Then install **Samita by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Samita MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Shopify shop domain** and **Samita API key**. See [Before you connect](https://usefulapi.io/sami-wholesale-pricing-b2b/#setup) for where to find them.

### Do I put my Samita key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Shopify shop domain** and **Samita API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Samita credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Samita API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Samita.

### Can the AI change my Samita data?

Yes, if you approve it. 2 of the 6 Samita tools can create or change data. The other 4 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`samita_usage_status` is free). They do not change the limits of the Samita API, which still apply. Each subscription covers this Samita server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `samita_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `samita_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `samita_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Samita tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `samita_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Samita MCP server page](https://usefulapi.io/sami-wholesale-pricing-b2b/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
