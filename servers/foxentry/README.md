# Foxentry MCP server

> Validate companies, e-mails, addresses, names and phones; search for matches in Foxentry. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Foxentry).

- Server URL: https://foxentry.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/foxentry/

## Connect Foxentry to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Foxentry by UsefulAPI, URL https://foxentry.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Foxentry%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ffoxentry.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http foxentry https://foxentry.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install foxentry@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Foxentry by UsefulAPI' https://foxentry.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add foxentry --url https://foxentry.usefulapi.io/mcp`, then `codex mcp login foxentry`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Foxentry by UsefulAPI, URL https://foxentry.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Foxentry by UsefulAPI, URL https://foxentry.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://foxentry.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Foxentry API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the key at **app.foxentry.com** → your project (type Application / API) → **Settings → API keys**. Do not restrict the key to IP addresses: this server calls Foxentry from shared Cloudflare addresses, and a restricted key returns 401. Checks use a little of your project credit. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Find the company name for registration number 00000001 in CZ.
- Check these three e-mail addresses and tell me which ones are deliverable.
- Suggest the full address for 'Vodickova 12, Praha'.
- Correct the spelling of this customer's name and phone number.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Foxentry server only.

## Tools (16)

### Read only (12)

- `foxentry_validate_company`: Validate company data. Check that a company name, country, registration number, tax number and VAT number exist and match each other. Returns a verdict per field and a suggested correction. POST /company/validate. Calls spend credits of the customer's Foxentry project; the cost depends on the operation and tariff.
- `foxentry_search_company`: Search companies. Company autocomplete: find companies by name, registration number, tax number or VAT number. Use it to suggest matches while a user types. POST /company/search. Calls spend credits of the customer's Foxentry project; the cost depends on the operation and tariff.
- `foxentry_get_company`: Get company data. Get company details (name, address, registration and tax numbers, status) by country and registration number. dataScope basic is the default; extended and full return more and cost more. POST /company/get. Calls spend credits of the customer's Foxentry project; the cost depends on the operation and tariff.
- `foxentry_validate_email`: Validate e-mail address. Check an e-mail address: format and typo correction (basic), plus deliverability checks (extended, the default). Also flags disposable and phishing domains. POST /email/validate. Calls spend credits of the customer's Foxentry project; the cost depends on the operation and tariff.
- `foxentry_search_email`: Search e-mail addresses. E-mail autocomplete: suggest full e-mail addresses from a partial value (for example a typo in the domain). POST /email/search. Calls spend credits of the customer's Foxentry project; the cost depends on the operation and tariff.
- `foxentry_validate_location`: Validate address. Check an address (street, number, city, ZIP, country) and return the corrected form and suggestions. POST /location/validate. Calls spend credits of the customer's Foxentry project; the cost depends on the operation and tariff.
- `foxentry_search_location`: Search addresses. Address autocomplete: suggest addresses for a partial street, city, ZIP or full text. POST /location/search. Calls spend credits of the customer's Foxentry project; the cost depends on the operation and tariff.
- `foxentry_get_location`: Get address data. Get full data for one address by its Foxentry id (from foxentry\_search\_location). dataScope basic is the default; full costs more. POST /location/get. Calls spend credits of the customer's Foxentry project; the cost depends on the operation and tariff.
- `foxentry_localize_location`: Find addresses near coordinates. Find the addresses nearest to a GPS point (latitude and longitude). POST /location/localize. Calls spend credits of the customer's Foxentry project; the cost depends on the operation and tariff.
- `foxentry_validate_name`: Validate person name. Check a person's first name, surname or full name for typos and format, and suggest a correction. POST /name/validate. Calls spend credits of the customer's Foxentry project; the cost depends on the operation and tariff.
- `foxentry_validate_phone`: Validate phone number. Check a phone number: its format, country prefix and validity. Give prefix and number, or numberFull with the whole number. POST /phone/validate. Calls spend credits of the customer's Foxentry project; the cost depends on the operation and tariff.
- `foxentry_search_phone`: Search phone prefixes. Phone prefix autocomplete: suggest calling prefixes that match a partial value. POST /phone/search. Calls spend credits of the customer's Foxentry project; the cost depends on the operation and tariff.

### Your UsefulAPI plan (4)

- `foxentry_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `foxentry_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Foxentry tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `foxentry_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Foxentry (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `foxentry_cancel_subscription`: Cancel the paid plan. Cancel every paid Foxentry subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run foxentry\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Foxentry in Claude or ChatGPT?

Check a company's registration and tax numbers. Find a company while you type its name. Check that e-mail addresses are deliverable. Correct and complete customer addresses. Check a customer's name and phone number. See [what you can do](https://usefulapi.io/foxentry/#uses) for the details.

### Is this an official Foxentry product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Foxentry. The server calls the Foxentry API with your own Foxentry access, so it sees only the data that your account can see.

### How do I connect Foxentry to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Foxentry by UsefulAPI** and the URL `https://foxentry.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Foxentry API key**. Then turn on **Foxentry by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http foxentry https://foxentry.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/foxentry/#connect).

### How do I connect Foxentry to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Foxentry by UsefulAPI** and the URL `https://foxentry.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Foxentry API key**. Then install **Foxentry by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Foxentry MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Foxentry API key**. See [Before you connect](https://usefulapi.io/foxentry/#setup) for where to find it.

### Do I put my Foxentry key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Foxentry API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Foxentry credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Foxentry API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Foxentry.

### Can the AI change my Foxentry data?

All 12 Foxentry tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`foxentry_usage_status` is free). They do not change the limits of the Foxentry API, which still apply. Each subscription covers this Foxentry server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `foxentry_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `foxentry_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `foxentry_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Foxentry tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `foxentry_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Foxentry MCP server page](https://usefulapi.io/foxentry/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
