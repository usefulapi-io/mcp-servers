# JobTread MCP server

> Read accounts, job locations, documents and custom fields in JobTread. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by JobTread).

- Server URL: https://jobtread.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/jobtread/

## Connect JobTread to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name JobTread by UsefulAPI, URL https://jobtread.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=JobTread%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fjobtread.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http jobtread https://jobtread.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install jobtread@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'JobTread by UsefulAPI' https://jobtread.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add jobtread --url https://jobtread.usefulapi.io/mcp`, then `codex mcp login jobtread`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name JobTread by UsefulAPI, URL https://jobtread.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name JobTread by UsefulAPI, URL https://jobtread.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://jobtread.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **JobTread grant key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in JobTread under **Profile → Grants**. The key is shown only once, so copy it then. Keys expire after 3 months of inactivity. The read-only tools run with your account's permissions. The key is used only to call the JobTread API on your behalf; it is never shown to anyone.

## Example requests

- Which of our open customer invoices are the largest, and which jobs do they belong to?
- Show the open customer invoices for job 4821, with their cost and price.
- List our vendors and the vendor bills that are still in draft.
- Which custom fields do we use on customer accounts?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this JobTread server only.

## Tools (10)

### Read only (6)

- `jobtread_get_current_grant`: Get the current grant. Show the user and the organizations this grant key can reach. Call it first to find the organization id for the other tools. JobTread API: currentGrant query.
- `jobtread_list_accounts`: List accounts. List the customer and vendor accounts of one organization, optionally only customers or only vendors. Returns id, name and type for each account, and nextPage for the next page. JobTread API: organization.accounts.
- `jobtread_get_account`: Get an account. Get one account by id: name, type, whether it is taxable, its organization and the first 25 custom field values (nextPage for more). JobTread API: account query.
- `jobtread_list_locations`: List locations. List the job locations (addresses) of one organization, with the account each belongs to. Returns nextPage for the next page. JobTread API: organization.locations.
- `jobtread_list_documents`: List documents. List the documents of one organization (bids, orders, bills, invoices), filtered by type and status and sorted by price, highest first. Returns number, status, cost, price and the job. JobTread API: organization.documents.
- `jobtread_list_custom_fields`: List custom fields. List the custom fields an organization defines, with the object type each applies to (account, contact, job and others). Use the field ids with the account custom field values. JobTread API: organization.customFields.

### Your UsefulAPI plan (4)

- `jobtread_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `jobtread_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the JobTread tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `jobtread_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for JobTread (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `jobtread_cancel_subscription`: Cancel the paid plan. Cancel every paid JobTread subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run jobtread\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with JobTread in Claude or ChatGPT?

Find the largest invoices. Check draft vendor bills. Look up a customer account. List job locations and their accounts. Check custom field definitions. See [what you can do](https://usefulapi.io/jobtread/#uses) for the details.

### Is this an official JobTread product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by JobTread. The server calls the JobTread API with your own JobTread access, so it sees only the data that your account can see.

### How do I connect JobTread to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **JobTread by UsefulAPI** and the URL `https://jobtread.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **JobTread grant key**. Then turn on **JobTread by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http jobtread https://jobtread.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/jobtread/#connect).

### How do I connect JobTread to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **JobTread by UsefulAPI** and the URL `https://jobtread.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **JobTread grant key**. Then install **JobTread by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted JobTread MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **JobTread grant key**. See [Before you connect](https://usefulapi.io/jobtread/#setup) for where to find it.

### Do I put my JobTread key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **JobTread grant key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my JobTread credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the JobTread API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in JobTread.

### Can the AI change my JobTread data?

All 6 JobTread tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`jobtread_usage_status` is free). They do not change the limits of the JobTread API, which still apply. Each subscription covers this JobTread server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `jobtread_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `jobtread_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `jobtread_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a JobTread tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `jobtread_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [JobTread MCP server page](https://usefulapi.io/jobtread/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
