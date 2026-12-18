# SureLC MCP server

> Read producers, firms, licenses, appointments, contracts and E&O policies in SureLC. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by SureLC).

- Server URL: https://surelc.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/surelc/

## Connect SureLC to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name SureLC by UsefulAPI, URL https://surelc.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=SureLC%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsurelc.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http surelc https://surelc.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install surelc@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'SureLC by UsefulAPI' https://surelc.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add surelc --url https://surelc.usefulapi.io/mcp`, then `codex mcp login surelc`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name SureLC by UsefulAPI, URL https://surelc.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name SureLC by UsefulAPI, URL https://surelc.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://surelc.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **SureLC API key (x-api-key)**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in SureLC → **Account & Settings → API Tokens**. SuranceBay must first enable key management for your admin user. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which of our producers have an E&O policy that expires this month?
- List the appointment requests that are still open for one carrier.
- Show all licenses for the producer with NPN 1234567.
- Which firms in our agency have terminated carrier appointments?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this SureLC server only.

## Tools (29)

### Read only (25)

- `surelc_list_changed_producers`: List changed producers. List producers created or updated recently, with their key data (ids, names, NPN, status). Without `after`, SureLC returns the last 24 hours. Use this to find a producer id.
- `surelc_get_producer`: Get a producer. Get one producer by SureLC id: name, NPN, status, branch and contact details. Personal fields are removed.
- `surelc_get_producer_by_npn`: Find a producer by NPN. Find one producer by National Producer Number (NPN).
- `surelc_list_producers_licenses`: List producer licenses. List license records for all producers, changed after an optional date. Use it to find expiring or missing licenses.
- `surelc_list_producer_licenses`: List one producer's licenses. List the licenses of one producer: state, license number, type and expiry.
- `surelc_list_producer_appointments`: List one producer's appointments. List carrier appointments of one producer. Pass `status` to filter (active, appointed, obsolete, terminated).
- `surelc_list_producer_appointment_requests`: List one producer's appointment requests. List appointment requests of one producer. Pass `carrier_naic` to show only one carrier.
- `surelc_list_producer_training_courses`: List one producer's training courses. List the training courses of one producer, with completion status.
- `surelc_list_producer_errors_and_omissions`: List one producer's errors and omissions. List the errors and omissions (E&O) policies of one producer. Set `active` to true for current policies only.
- `surelc_list_producer_employment_addresses`: List one producer's employment addresses. List the employment (business) addresses of one producer. Residential addresses are not included.
- `surelc_list_firms`: List firms. List all firms (agencies) in the account with their key data.
- `surelc_get_firm`: Get a firm. Get one firm by SureLC id: name, EIN, NPN, status and contact details.
- `surelc_get_firm_by_ein`: Find a firm by EIN. Find one firm by its federal employer identification number (EIN).
- `surelc_get_firm_by_npn`: Find a firm by NPN. Find one firm by its National Producer Number (NPN).
- `surelc_list_firm_appointments`: List a firm's appointments. List carrier appointments of one firm. Pass `status` to filter (active, appointed, obsolete, terminated).
- `surelc_list_firm_licenses`: List a firm's licenses. List the business licenses of one firm.
- `surelc_list_firm_addresses`: List a firm's addresses. List the business addresses of one firm.
- `surelc_list_appointment_requests`: List appointment requests. List appointment requests across the account. Page with `offset` and `limit`.
- `surelc_get_appointment_request`: Get an appointment request. Get one appointment request by id: carrier, product, status and dates.
- `surelc_list_appointment_request_notes`: List notes on an appointment request. List the notes written on one appointment request.
- `surelc_list_contracts`: List contracts. List carrier contracts in the account, changed after an optional date.
- `surelc_list_producer_contracts`: List one producer's contracts. List the carrier contracts of one producer.
- `surelc_list_carriers`: List carriers. List the carriers (insurance companies) known to SureLC, with their NAIC codes and ids.
- `surelc_get_carrier`: Get a carrier. Get one carrier by SureLC carrier id.
- `surelc_list_lookup`: List a reference list. List one reference list used by SureLC: stages, stage statuses, appointment request types, products, company types, W-9 company types or entity types.

### Your UsefulAPI plan (4)

- `surelc_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `surelc_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the SureLC tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `surelc_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for SureLC (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `surelc_cancel_subscription`: Cancel the paid plan. Cancel every paid SureLC subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run surelc\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with SureLC in Claude or ChatGPT?

Find expiring licenses and E&O policies. Check a producer's carrier appointments. Review open appointment requests for a carrier. Review a firm's licenses and appointments. Track a producer's training courses. See [what you can do](https://usefulapi.io/surelc/#uses) for the details.

### Is this an official SureLC product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by SureLC. The server calls the SureLC API with your own SureLC access, so it sees only the data that your account can see.

### How do I connect SureLC to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **SureLC by UsefulAPI** and the URL `https://surelc.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **SureLC API key (x-api-key)**. Then turn on **SureLC by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http surelc https://surelc.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/surelc/#connect).

### How do I connect SureLC to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **SureLC by UsefulAPI** and the URL `https://surelc.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **SureLC API key (x-api-key)**. Then install **SureLC by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted SureLC MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **SureLC API key (x-api-key)**. See [Before you connect](https://usefulapi.io/surelc/#setup) for where to find it.

### Do I put my SureLC key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **SureLC API key (x-api-key)**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my SureLC credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the SureLC API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in SureLC.

### Can the AI change my SureLC data?

All 25 SureLC tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`surelc_usage_status` is free). They do not change the limits of the SureLC API, which still apply. Each subscription covers this SureLC server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `surelc_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `surelc_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `surelc_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a SureLC tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `surelc_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [SureLC MCP server page](https://usefulapi.io/surelc/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
