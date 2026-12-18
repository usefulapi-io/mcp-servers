# Smarty MCP server

> Verify US and international addresses, look up ZIP Codes and read property data in Smarty. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Smarty).

- Server URL: https://smarty.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/smarty/

## Connect Smarty to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Smarty by UsefulAPI, URL https://smarty.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Smarty%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsmarty.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http smarty https://smarty.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install smarty@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Smarty by UsefulAPI' https://smarty.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add smarty --url https://smarty.usefulapi.io/mcp`, then `codex mcp login smarty`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Smarty by UsefulAPI, URL https://smarty.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Smarty by UsefulAPI, URL https://smarty.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://smarty.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Smarty Auth ID** and **Smarty Auth Token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find both values in your Smarty dashboard. Each tool call uses one lookup on your Smarty plan, and connecting makes one test lookup that may count against it. Your values are used only to call Smarty on your behalf; they are never shown to anyone.

## Example requests

- Is 1600 Amphitheatre Pkwy, Mountain View, CA a deliverable USPS address? Give me the standard form.
- Which ZIP Codes are valid for Provo, Utah?
- What census tract and block is 1 Rosedale St, Baltimore, MD 21229 in?
- Check this Brazilian address and tell me the standard form: Rua Padre Antonio D'Angelo 121, Sao Paulo SP 02516-040.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Smarty server only.

## Tools (11)

### Read only (7)

- `smarty_verify_us_address`: Verify a US address. Check one US address against USPS reference data and return the standardized form, delivery and ZIP+4, and the match and DPV codes. Each call uses one Smarty lookup. Use smarty\_reverse\_geocode\_us for coordinates and smarty\_us\_address\_property for property data.
- `smarty_lookup_us_zipcode`: Look up US ZIP Codes. Find the valid city, state and ZIP Code combinations for a city and state, or confirm a ZIP Code. Send city with state, or zipcode alone. Each call uses one Smarty lookup.
- `smarty_reverse_geocode_us`: Find US addresses near coordinates. Find the US street addresses near a latitude and longitude. Returns an empty result when no address is near the point. Each call uses one Smarty lookup.
- `smarty_verify_international_address`: Verify an international address. Check one address outside the US against Smarty's international reference data and return the standardized form and the match status. Each call uses one Smarty lookup. US addresses belong in smarty\_verify\_us\_address.
- `smarty_us_address_property`: US property and financial data. Return property and financial data for one US address from Smarty's enrichment data (owner and assessment fields, when the plan includes them). Each call uses one Smarty lookup.
- `smarty_us_address_geo_reference`: US census geography for an address. Return the census geographic reference of one US address: tract, block, and FIPS codes. Each call uses one Smarty lookup.
- `smarty_us_address_secondary_units`: List units at a US address. List the secondary units (apartments, suites, floors) of one US building address, for example to identify multi-unit buildings. Each call uses one Smarty lookup.

### Your UsefulAPI plan (4)

- `smarty_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `smarty_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Smarty tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `smarty_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Smarty (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `smarty_cancel_subscription`: Cancel the paid plan. Cancel every paid Smarty subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run smarty\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Smarty in Claude or ChatGPT?

Verify a US address before shipping. Verify an address outside the US. Find the valid ZIP Codes of a city. Find addresses near a map point. Research a US property and its units. See [what you can do](https://usefulapi.io/smarty/#uses) for the details.

### Is this an official Smarty product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Smarty. The server calls the Smarty API with your own Smarty access, so it sees only the data that your account can see.

### How do I connect Smarty to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Smarty by UsefulAPI** and the URL `https://smarty.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Smarty Auth ID** and **Smarty Auth Token**. Then turn on **Smarty by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http smarty https://smarty.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/smarty/#connect).

### How do I connect Smarty to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Smarty by UsefulAPI** and the URL `https://smarty.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Smarty Auth ID** and **Smarty Auth Token**. Then install **Smarty by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Smarty MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Smarty Auth ID** and **Smarty Auth Token**. See [Before you connect](https://usefulapi.io/smarty/#setup) for where to find them.

### Do I put my Smarty key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Smarty Auth ID** and **Smarty Auth Token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Smarty credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Smarty API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Smarty.

### Can the AI change my Smarty data?

All 7 Smarty tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`smarty_usage_status` is free). They do not change the limits of the Smarty API, which still apply. Each subscription covers this Smarty server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `smarty_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `smarty_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `smarty_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Smarty tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `smarty_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Smarty MCP server page](https://usefulapi.io/smarty/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
