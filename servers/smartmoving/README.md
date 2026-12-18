# SmartMoving MCP server

> Read leads, quotes, jobs and crew schedules; create leads, customers and follow-ups in SmartMoving. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by SmartMoving).

- Server URL: https://smartmoving.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/smartmoving/

## Connect SmartMoving to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name SmartMoving by UsefulAPI, URL https://smartmoving.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=SmartMoving%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsmartmoving.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http smartmoving https://smartmoving.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install smartmoving@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'SmartMoving by UsefulAPI' https://smartmoving.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add smartmoving --url https://smartmoving.usefulapi.io/mcp`, then `codex mcp login smartmoving`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name SmartMoving by UsefulAPI, URL https://smartmoving.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name SmartMoving by UsefulAPI, URL https://smartmoving.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://smartmoving.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **SmartMoving Open API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Turn on the API in SmartMoving: **Settings → Integrations → Integration Library**, click **Manage** on the SmartMoving API Integration card, then toggle the API on in the **API** tab to see your API key. Read-only calls need the Growth or Pro plan (Basic API). Creating records needs the Premium API tier ($149/month). Your key is used only to call the SmartMoving API on your behalf and is never shown to anyone.

## Example requests

- Show me the leads that came in this week and their referral sources.
- Find the customer Jane Smith and list her opportunities and their quote numbers.
- Which jobs are assigned to crew member Mike on the 15th of December?
- Add a call follow-up for tomorrow to opportunity 4821 for our sales person.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this SmartMoving server only.

## Tools (26)

### Read only (19)

- `smartmoving_list_customers`: List customers. List customers ordered by name. Optionally filter by the service dates of their opportunities. Basic API tier.
- `smartmoving_get_customer`: Get a customer. Get one customer by id: name, phone numbers, email and address. Basic API tier.
- `smartmoving_list_customer_opportunities`: List a customer's opportunities. List the opportunities (quotes and bookings) of one customer, optionally for one branch. Basic API tier.
- `smartmoving_list_leads`: List leads. List leads created in a date range. By default only New and In Progress leads are returned; lost and bad leads need the include flags. Basic API tier.
- `smartmoving_get_lead`: Get a lead. Get one lead by id: contact, origin and destination, move size, branch, status and referral source. Basic API tier.
- `smartmoving_get_opportunity`: Get an opportunity. Get the details of one opportunity (quote or booking) by id. Optional include flags add payments, job addresses, charges and tasks. Basic API tier.
- `smartmoving_get_opportunity_by_quote_number`: Get an opportunity by quote number. Find one opportunity by its quote number. Basic API tier.
- `smartmoving_get_opportunity_payments`: List an opportunity's payments. List the payments recorded for one opportunity. Basic API tier.
- `smartmoving_list_opportunity_jobs`: List an opportunity's jobs. List the jobs (moves) booked under one opportunity. Basic API tier.
- `smartmoving_get_job`: Get a job. Get one job by its opportunity id and job id: arrival window, dates, addresses and status. Premium API tier.
- `smartmoving_list_crew_member_jobs`: List jobs of a crew member. List the jobs assigned to one crew member, filtered by service date. Basic API tier.
- `smartmoving_list_crew_members`: List crew members. List the crew members configured in the account, with role, branch and status. Basic API tier.
- `smartmoving_get_crew_member`: Get a crew member. Get one crew member by id: contact details, role, branch and status. Basic API tier.
- `smartmoving_list_branches`: List branches. List the company branches with dispatch location and phone number. Basic API tier.
- `smartmoving_list_referral_sources`: List referral sources. List the account's referral sources (how leads arrive). Can add private sources and active lead providers. Basic API tier.
- `smartmoving_list_move_sizes`: List move sizes. List the move sizes stored in the company, with description, cubic feet and weight. Basic API tier.
- `smartmoving_list_lost_reasons`: List lost reasons. List the company's lost lead and opportunity reasons. Basic API tier.
- `smartmoving_list_follow_ups`: List follow-ups. List all follow-ups (tasks to call, e-mail or text a customer) of one opportunity. Premium API tier.
- `smartmoving_get_follow_up`: Get a follow-up. Get one follow-up of an opportunity by its id. Premium API tier.

### Changes data (3)

- `smartmoving_create_customer`: Create a customer. Create a customer with a name and optional contact details. Premium API tier (write). Reference: POST /api/premium/customers. Phone type: 0 Mobile, 1 Home, 2 Office, 3 Other.
- `smartmoving_create_lead`: Create a lead. Submit one new lead. Give at least one name field (full\_name, first\_name or last\_name) and either referral\_source or referral\_source\_id. Premium API tier (write).
- `smartmoving_create_follow_up`: Create a follow-up. Add one follow-up to an opportunity, with a due date and an assigned user. Premium API tier (write). Reference: POST /api/premium/opportunities/{opportunityId}/followups. Type: 0 Email, 1 Call, 2 Text, 3 Other, 4 CMET.

### Your UsefulAPI plan (4)

- `smartmoving_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `smartmoving_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the SmartMoving tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `smartmoving_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for SmartMoving (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `smartmoving_cancel_subscription`: Cancel the paid plan. Cancel every paid SmartMoving subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run smartmoving\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with SmartMoving in Claude or ChatGPT?

Review this week's leads and their sources. Find a customer's quotes and payments. Check which jobs a crew member has on a day. Add a follow-up call to an opportunity. Add a new lead from a web form. See [what you can do](https://usefulapi.io/smartmoving/#uses) for the details.

### Is this an official SmartMoving product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by SmartMoving. The server calls the SmartMoving API with your own SmartMoving access, so it sees only the data that your account can see.

### How do I connect SmartMoving to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **SmartMoving by UsefulAPI** and the URL `https://smartmoving.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **SmartMoving Open API key**. Then turn on **SmartMoving by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http smartmoving https://smartmoving.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/smartmoving/#connect).

### How do I connect SmartMoving to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **SmartMoving by UsefulAPI** and the URL `https://smartmoving.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **SmartMoving Open API key**. Then install **SmartMoving by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted SmartMoving MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **SmartMoving Open API key**. See [Before you connect](https://usefulapi.io/smartmoving/#setup) for where to find it.

### Do I put my SmartMoving key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **SmartMoving Open API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my SmartMoving credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the SmartMoving API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in SmartMoving.

### Can the AI change my SmartMoving data?

Yes, if you approve it. 3 of the 22 SmartMoving tools can create or change data. The other 19 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`smartmoving_usage_status` is free). They do not change the limits of the SmartMoving API, which still apply. Each subscription covers this SmartMoving server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `smartmoving_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `smartmoving_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `smartmoving_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a SmartMoving tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `smartmoving_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [SmartMoving MCP server page](https://usefulapi.io/smartmoving/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
