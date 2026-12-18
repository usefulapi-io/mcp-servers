# Finch MCP server

> Read directory, employment, payments, pay statements, deductions and documents in Finch. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Finch).

- Server URL: https://finch.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/finch/

## Connect Finch to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Finch by UsefulAPI, URL https://finch.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Finch%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ffinch.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http finch https://finch.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install finch@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Finch by UsefulAPI' https://finch.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add finch --url https://finch.usefulapi.io/mcp`, then `codex mcp login finch`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Finch by UsefulAPI, URL https://finch.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Finch by UsefulAPI, URL https://finch.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://finch.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you enter your own Finch app's client ID and secret, then sign in with your Finch account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Use your own Finch application: in the [Finch Dashboard](https://dashboard.tryfinch.com) open **Credentials**, add the redirect URI **https://finch.usefulapi.io/callback**, and enter the app's client ID and secret here. Finch bills your Finch account for each connection. A sandbox app (secret starting with `finch-secret-sandbox-`) connects Finch's test employers. Each sign-in creates a connection in your Finch app; disconnect connections you no longer use in the Finch Dashboard. The secret is stored encrypted and used only to sign you in.

This server reads the employer's directory, employment, payroll and benefits data through Finch. It cannot change data. The access token is stored encrypted and used only to call the Finch API on your behalf.

## Example requests

- Which employees started in the last 30 days, and in which departments?
- What were the total gross and net pay in our last three payroll runs?
- Which employees are enrolled in our 401(k) deduction, and how much do they contribute?
- Show the job title and manager for everyone in the Engineering department.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Finch server only.

## Tools (20)

### Read only (16)

- `finch_introspect`: Show the connection. Show the Finch connection behind this access token: provider, products granted, connection status, and entity ids. Call it first to learn which entity\_id to pass to other tools.
- `finch_get_company`: Get company. Read the company profile: legal name, entity type, EIN, primary contact, departments and locations.
- `finch_list_providers`: List providers. List the payroll and HR systems Finch supports, with the products and auth methods each one offers.
- `finch_list_directory`: List directory. List employees in the company directory: ids, names, and employment status. Use the returned individual ids with finch\_get\_individuals and finch\_get\_employment.
- `finch_get_individuals`: Get individuals. Read personal details (name, emails, phone, address, date of birth, gender) for up to 100 individuals. Does not return SSN or income. Finch API: POST /employer/individual (read only).
- `finch_get_employment`: Get employment. Read job details for up to 100 individuals: job title, department, start and end dates, employment type, status, and manager. Finch API: POST /employer/employment (read only).
- `finch_list_payments`: List payments. List payroll and contractor payments whose pay date falls between start\_date and end\_date (inclusive). Each payment has an id for finch\_get\_pay\_statements.
- `finch_get_pay_statements`: Get pay statements. Read the pay statements (per-person gross, net, taxes and deductions) for up to 10 payment ids from finch\_list\_payments. Finch API: POST /employer/pay-statement (read only).
- `finch_list_pay_statement_items`: List pay statement items. List the distinct pay statement item types the employer uses (earnings, taxes, deductions, contributions), optionally filtered by category, name or type. start\_date/end\_date filter by the date an item was LAST seen on a pay date, not by when it was paid: for historical payroll amounts use finch\_list\_payments and finch\_get\_pay\_statements.
- `finch_list_pay_groups`: List pay groups. List the company's pay groups and their pay frequencies.
- `finch_get_pay_group`: Get pay group. Read one pay group by its id: name, pay frequencies and the ids of its member individuals (Finch returns no pay schedule).
- `finch_list_deductions`: List deductions. List the company-wide deductions and contributions (401k, HSA, FSA and similar). Each has an id for the other deduction tools.
- `finch_get_deduction`: Get deduction. Read one company-wide deduction or contribution: type, frequency, description and the company contribution rule.
- `finch_list_enrolled_individuals`: List enrolled individuals. List the individuals currently enrolled in one deduction, with their employee deduction and company contribution amounts. Finch API: GET /employer/benefits/{benefit\_id}/enrolled (the ids), then GET /employer/benefits/{benefit\_id}/individuals (their amounts).
- `finch_list_documents`: List documents. List employee documents that Finch supports (currently W-4 tax withholding forms), optionally for certain individuals or document types. Beta in Finch.
- `finch_get_document`: Get document. Read one company document by its id. Beta in Finch.

### Your UsefulAPI plan (4)

- `finch_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `finch_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Finch tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `finch_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Finch (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `finch_cancel_subscription`: Cancel the paid plan. Cancel every paid Finch subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run finch\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Finch in Claude or ChatGPT?

Review job titles, departments and employment status. Review payroll totals for recent pay dates. See who is enrolled in a 401k or HSA deduction. Map pay groups and their pay frequencies. Confirm the Finch connection and company profile. Read W-4 tax withholding forms (beta). See [what you can do](https://usefulapi.io/finch/#uses) for the details.

### Is this an official Finch product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Finch. The server calls the Finch API with your own Finch access, so it sees only the data that your account can see.

### How do I connect Finch to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Finch by UsefulAPI** and the URL `https://finch.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your own **Finch** app's client ID and secret, then sign in and approve the access. Then turn on **Finch by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http finch https://finch.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/finch/#connect).

### How do I connect Finch to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Finch by UsefulAPI** and the URL `https://finch.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your own **Finch** app's client ID and secret, then sign in and approve the access. Then install **Finch by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Finch MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in with your own Finch API app (see [Before you connect](https://usefulapi.io/finch/#setup)). You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

A Finch account with API access and your own Finch API app (its client ID and secret). See [Before you connect](https://usefulapi.io/finch/#setup) for how to create it.

### Do I add an Authorization header to the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you enter your own Finch app's client ID and secret, then sign in with your Finch account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Finch credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Finch API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. You can revoke the access in Finch at any time.

### Can the AI change my Finch data?

All 16 Finch tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`finch_usage_status` is free). They do not change the limits of the Finch API, which still apply. Each subscription covers this Finch server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `finch_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `finch_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `finch_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Finch tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `finch_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Finch MCP server page](https://usefulapi.io/finch/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
