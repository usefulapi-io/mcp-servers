# HireHop MCP server

> Read rental jobs, projects, late returns, contacts, inventory catalogs, depots and notes. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by HireHop).

- Server URL: https://hirehop.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/hirehop/

## Connect HireHop to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name HireHop by UsefulAPI, URL https://hirehop.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=HireHop%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fhirehop.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http hirehop https://hirehop.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install hirehop@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'HireHop by UsefulAPI' https://hirehop.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add hirehop --url https://hirehop.usefulapi.io/mcp`, then `codex mcp login hirehop`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name HireHop by UsefulAPI, URL https://hirehop.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name HireHop by UsefulAPI, URL https://hirehop.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://hirehop.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **HireHop API token** and **HireHop host**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In HireHop administrator mode go to **Settings → Users**, select a user, then **Menu → API Token**. HireHop recommends a dedicated API user: logging into that user interactively, changing its email or changing its password invalidates the token. Choose the HireHop host you use and keep the same host when reconnecting to retain your subscription. Your token is used only server-side to access your account. HireHop's limit is 60 API requests per minute and 3 per second; ask for one page at a time.

## Example requests

- Which rental jobs have late returns? Show the customer and return date.
- Find jobs for Acme, then show the details and notes for the job I choose.
- List the jobs in project 12 and summarize their dates and status.
- Show our rental product catalog and depot names.
- What were our revenue, costs and margin this month by customer?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this HireHop server only.

## Tools (19)

### Read only (15)

- `hirehop_get_current_user`: Get connected user. Show the connected HireHop user's ID, company ID, name, email and default depot. Uses the authenticated current-user endpoint; excludes account settings and credentials.
- `hirehop_list_depots`: List depots. List depot IDs, names and whether each is virtual.
- `hirehop_search_jobs`: Search jobs and projects. Search rental jobs and open/closed projects with customer, company, venue or job-name filters. Can filter late returns, money owing or jobs needing an invoice. Returns one page and the vendor's totals; follow pages for a complete report. Dates use depot-local calendar dates.
- `hirehop_get_job`: Get job. Read one rental job's details using its numeric job ID from hirehop\_search\_jobs. GET /api/job\_data.php; returns customer, dates, status and the details available to your user.
- `hirehop_get_project`: Get project. Read a project's details, customer, managers, dates and status. Use its numeric project ID from hirehop\_search\_jobs.
- `hirehop_list_project_jobs`: List project jobs. List a single page of the jobs in a project, with vendor totals. Use subsequent pages for the full project.
- `hirehop_list_contacts`: List contacts. Read or search customer, delivery-address and supplier contacts. One page, with vendor paging totals. Hidden/deleted contacts are excluded.
- `hirehop_list_products`: List rental or tracked sales products. List rental products or tracked sales products and their categories, IDs, names, part numbers and status. This is a catalog, not a date-specific availability report. One page with vendor totals.
- `hirehop_list_notes`: Read record notes. Read a page of notes belonging to a job, project, rental inventory product (stock) or asset. Sales inventory notes are not included. Notes can contain HTML. GET /php\_functions/notes\_list.php. This tool never creates or changes notes.
- `hirehop_get_job_income`: Get job income list. HireHop's Job Income report: the jobs HireHop selects for the date range (at most 366 days) with their job-to-date amounts (a later invoice or payment changes a rerun): per job the net revenue to date (TOTAL), INVOICED, CREDITS, UNINVOICED, COSTS, PROFIT, MARGIN and PAID, with customer, depot, job type, managers, dates and status (0=Enquiry, 1=Provisional, 2=Booked, 3=Prepped, 4=Part Dispatched, 5=Dispatched, 6=Returned Incomplete, 7=Returned, 8=Requires Attention, 9=Cancelled, 10=Not Interested, 11=Completed). HireHop sends the whole list; this tool returns limit rows from offset (default 50): pass next\_offset for the rest. Amounts are as HireHop reports them (the report names no currency).
- `hirehop_get_job_costings`: Get job or project costings. Revenue and costs of ONE job or project for profit and margin: per type (1=sales, 2=hire, 3=custom, 4=labour, 6=calculated, 50=additional late fees less early returns) and per nominal group, the revenue, approved and unapproved purchase order costs and estimated costs, plus totals (base currency). HireHop does not estimate hire item costs. Give job\_id or project\_id.
- `hirehop_get_jobs_totals`: Get jobs totals. Totals of up to 50 jobs by ID: quoted (to today if open-ended), late fees, early-return credit and total (quoted + late - early returns).
- `hirehop_list_purchase_orders`: List purchase orders by date. HireHop's purchase order nominal codes report for a date range (at most 366 days): per purchase order the number, supplier (NAME, COMPANY), kind (0=Sub Hire, 1=Crew, 2=Service, 3=Purchase, 4=Transport, 5=Internal, 6=Travel), status (0=Draft, 1=Awaiting Approval, 2=Approved, 3=Confirmed, 4=Part Received, 5=Received, 6=Part Returned, 7=Returned, 8=Cancelled), net total, nominal code, depot, dates and owner (MAIN\_ID with TYPE 1=job, 6=project). HireHop sends the whole list; this tool returns limit rows from offset (default 50): pass next\_offset for the rest.
- `hirehop_revenue_report`: Revenue and profit report. Revenue, invoiced, uninvoiced, credits, costs, profit, margin % and paid for a date range (at most 366 days), computed here from HireHop's Job Income list in ONE call. The dates select the jobs (as in HireHop's report); amounts are each job's job-to-date totals, so a later invoice, credit or payment changes a rerun. Margin % = profit / (total - credits). Per customer (company and account reference, default), job type, manager, depot, month (by out date) or job, with totals over every kept job. Custom statuses (decimals such as 5.1) count as their base status. Default statuses: Booked to Completed (Booked, Prepped, Part Dispatched, Dispatched, Returned Incomplete, Returned, Requires Attention, Completed); enquiries, provisional, cancelled and not-interested jobs only with statuses. Filters: customer (company name contains), job\_type (exact), manager (manager or manager 2 contains), depot. Rows: most revenue first (months in calendar order). Amounts are as HireHop reports them (no currency is named); an amount HireHop leaves empty is not counted (jobs\_with\_unknown\_amounts), and a sum no job has a value for is null. GET /reports/job\_income\_list.php. Report: on the Free plan each list shows only its first 5 rows; Pro, Pro+ and Max show every row.
- `hirehop_supplier_cost_report`: Supplier cost report. Net purchase order cost for a date range (at most 366 days), computed here from HireHop's purchase order nominal codes report in ONE call: per supplier (default), kind (0=Sub Hire, 1=Crew, 2=Service, 3=Purchase, 4=Transport, 5=Internal, 6=Travel), nominal code, owner job/project or month (by start date), with order counts, share of the total and the total. Default statuses: every status but Draft and Cancelled; pass statuses to change. Filters: supplier (name or company contains), kinds, depot. Rows: most cost first (months in calendar order). Amounts are HireHop's net totals, not converted. GET /reports/nominal\_purchase\_list.php. Report: on the Free plan each list shows only its first 5 rows; Pro, Pro+ and Max show every row.

### Your UsefulAPI plan (4)

- `hirehop_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `hirehop_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the HireHop tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `hirehop_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for HireHop (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `hirehop_cancel_subscription`: Cancel the paid plan. Cancel every paid HireHop subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run hirehop\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with HireHop in Claude or ChatGPT?

Review jobs with late returns. Inspect the jobs within a project. Browse rental products and depots. See [what you can do](https://usefulapi.io/hirehop/#uses) for the details.

### Is this an official HireHop product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by HireHop. The server calls the HireHop API with your own HireHop access, so it sees only the data that your account can see.

### How do I connect HireHop to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **HireHop by UsefulAPI** and the URL `https://hirehop.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **HireHop API token** and **HireHop host**. Then turn on **HireHop by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http hirehop https://hirehop.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/hirehop/#connect).

### How do I connect HireHop to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **HireHop by UsefulAPI** and the URL `https://hirehop.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **HireHop API token** and **HireHop host**. Then install **HireHop by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted HireHop MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **HireHop API token** and **HireHop host**. See [Before you connect](https://usefulapi.io/hirehop/#setup) for where to find them.

### Do I put my HireHop key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **HireHop API token** and **HireHop host**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my HireHop credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the HireHop API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in HireHop.

### Can the AI change my HireHop data?

All 15 HireHop tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`hirehop_usage_status` is free). They do not change the limits of the HireHop API, which still apply. Each subscription covers this HireHop server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `hirehop_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `hirehop_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `hirehop_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a HireHop tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `hirehop_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [HireHop MCP server page](https://usefulapi.io/hirehop/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
