# Handwrytten MCP server

> Read cards, fonts and orders; manage recipient and default sender addresses in Handwrytten. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Handwrytten).

- Server URL: https://handwrytten.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/handwrytten/

## Connect Handwrytten to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Handwrytten by UsefulAPI, URL https://handwrytten.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Handwrytten%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fhandwrytten.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http handwrytten https://handwrytten.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install handwrytten@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Handwrytten by UsefulAPI' https://handwrytten.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add handwrytten --url https://handwrytten.usefulapi.io/mcp`, then `codex mcp login handwrytten`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Handwrytten by UsefulAPI, URL https://handwrytten.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Handwrytten by UsefulAPI, URL https://handwrytten.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://handwrytten.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Handwrytten API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Handwrytten → **Integrations** (app.handwrytten.com/integrations). Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which handwriting fonts and cards can I use for a thank-you note?
- Save this new client as a recipient address in Handwrytten.
- What is my basket count and my account billing details?
- Show the stamp options and their prices for an order.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Handwrytten server only.

## Tools (25)

### Read only (17)

- `handwrytten_get_account`: Get account status. Show the account behind the API key: login, test mode on or off, and last sign-in. Good first call.
- `handwrytten_list_cards`: List cards. List stationery cards you can send, optionally from one category, as short summaries (id, name, category, price, size). The full catalogue is large (about 1,000 cards of 3 KB each), so this tool pages its own output: call again with next\_offset and the same filters until next\_offset is null. Use handwrytten\_get\_card for one card's full details and images.
- `handwrytten_get_card`: Get a card. Show one card by id: name, size, category and images.
- `handwrytten_list_card_categories`: List card categories. List the card categories and their ids.
- `handwrytten_list_fonts`: List handwriting fonts. List the handwriting styles (fonts) you can pick for a note, with their labels.
- `handwrytten_list_signatures`: List signatures. List the saved signatures on the account.
- `handwrytten_list_recipient_addresses`: List recipient addresses. List the saved recipient addresses (people you send notes to).
- `handwrytten_list_sender_addresses`: List sender addresses. List the saved sender (return) addresses on the account.
- `handwrytten_get_account_billing`: Get account billing. Show the billing info and subscription of the account. Handwrytten API: GET /profile/address (the spec calls it 'Default Sender Address Info'; its reply holds billing\_info and subscription).
- `handwrytten_get_order`: Get an order. Show one order by id: status, card, recipient and tracking details.
- `handwrytten_get_basket_count`: Count basket items. Count the items in the open basket (not yet sent).
- `handwrytten_list_stamp_options`: List stamp options. List the postage stamp options and their prices.
- `handwrytten_list_countries`: List countries. List the countries with their ids. Use the id as country\_id in address tools.
- `handwrytten_list_states`: List states. List the states or provinces of one country.
- `handwrytten_list_inserts`: List inserts. List the optional inserts (extra paper) you can add to an envelope.
- `handwrytten_list_bundles`: List bundles. List the product bundles you can order.
- `handwrytten_list_gift_cards`: List gift cards. List the gift cards you can include with a note.

### Changes data (4)

- `handwrytten_add_recipient_address`: Add a recipient address. Save a new recipient address to the address book. It does not send anything.
- `handwrytten_update_recipient_address`: Update a recipient address. Change a saved recipient address. Fields you leave out keep their value. It does not send anything.
- `handwrytten_delete_recipient_address`: Delete a recipient address. Permanently delete a saved recipient address. This cannot be undone.
- `handwrytten_set_default_sender_address`: Set default sender address. Make one saved sender address the default for new orders. This replaces the current default. It does not send anything.

### Your UsefulAPI plan (4)

- `handwrytten_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `handwrytten_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Handwrytten tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `handwrytten_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Handwrytten (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `handwrytten_cancel_subscription`: Cancel the paid plan. Cancel every paid Handwrytten subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run handwrytten\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Handwrytten in Claude or ChatGPT?

Browse cards, fonts and stamp options. Check the account, the basket and an order. Save a new client as a recipient address. Update or delete a saved recipient address. Set the default sender address. See [what you can do](https://usefulapi.io/handwrytten/#uses) for the details.

### Is this an official Handwrytten product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Handwrytten. The server calls the Handwrytten API with your own Handwrytten access, so it sees only the data that your account can see.

### How do I connect Handwrytten to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Handwrytten by UsefulAPI** and the URL `https://handwrytten.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Handwrytten API key**. Then turn on **Handwrytten by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http handwrytten https://handwrytten.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/handwrytten/#connect).

### How do I connect Handwrytten to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Handwrytten by UsefulAPI** and the URL `https://handwrytten.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Handwrytten API key**. Then install **Handwrytten by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Handwrytten MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Handwrytten API key**. See [Before you connect](https://usefulapi.io/handwrytten/#setup) for where to find it.

### Do I put my Handwrytten key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Handwrytten API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Handwrytten credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Handwrytten API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Handwrytten.

### Can the AI change my Handwrytten data?

Yes, if you approve it. 4 of the 21 Handwrytten tools can create or change data. The other 17 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`handwrytten_usage_status` is free). They do not change the limits of the Handwrytten API, which still apply. Each subscription covers this Handwrytten server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `handwrytten_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `handwrytten_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `handwrytten_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Handwrytten tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `handwrytten_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Handwrytten MCP server page](https://usefulapi.io/handwrytten/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
