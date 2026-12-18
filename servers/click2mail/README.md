# Click2Mail MCP server

> Read Click2Mail credit, jobs, costs and tracking; upload documents, create and submit mail jobs. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Click2Mail).

- Server URL: https://click2mail.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/click2mail/

## Connect Click2Mail to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Click2Mail by UsefulAPI, URL https://click2mail.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Click2Mail%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fclick2mail.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http click2mail https://click2mail.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install click2mail@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Click2Mail by UsefulAPI' https://click2mail.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add click2mail --url https://click2mail.usefulapi.io/mcp`, then `codex mcp login click2mail`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Click2Mail by UsefulAPI, URL https://click2mail.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Click2Mail by UsefulAPI, URL https://click2mail.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://click2mail.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Click2Mail username** and **Click2Mail password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Use the login of your **Business** Click2Mail account (production, not the stage site) and switch on API access first: **Profile & Preferences → API access**. The API accepts only the account's username and password, so a dedicated account makes its activity easy to track. Submitting a job spends postage from your account, and this server only does that when you explicitly confirm. Your login is used only to call the Click2Mail API on your behalf; it is never shown to anyone.

## Example requests

- What is my Click2Mail credit balance?
- Show the tracking for job 195795.
- Which of my mailing jobs from March are still in editing status?
- Upload this PDF from a link, build a postcard job for my address list and tell me the cost before I send it.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Click2Mail server only.

## Tools (26)

### Read only (15)

- `click2mail_get_credit`: Get account credit. The prepaid credit balance of the Click2Mail account (`balance`) and whether the balance may go negative (`allowNegative`). Check it before submitting a job paid with User Credit.
- `click2mail_list_return_addresses`: List saved account addresses. The addresses of one type saved on the account (return addresses, billing, business reply, courtesy reply, EDDM mailer addresses) with their ids; use an id as `return_address_id` when creating a job.
- `click2mail_get_product_options`: Get product options. The mail products and valid option combinations (document class, layout, production time, envelope, color, paper, print option, mail class) for the account. Use the exact strings from this reply in click2mail\_create\_job and click2mail\_estimate\_cost.
- `click2mail_estimate_cost`: Estimate mailing cost. Estimate the cost of a mailing from its print options and quantity without creating anything (nothing is charged). Use the exact option strings from click2mail\_get\_product\_options.
- `click2mail_list_documents`: List documents. List the documents uploaded to the account (id, name, class, pages), most recent first. Use a document id when creating a job.
- `click2mail_get_address_list`: Get address list status. Status of an uploaded address list: processing state (3 = CASS-standardized and ready for a job), name and counts.
- `click2mail_get_address_list_info`: Get address list details. Details of an address list: its addresses with the standardization result of each. Click2Mail returns 10 addresses by default: page with limit and offset.
- `click2mail_check_addresses`: Check and correct addresses. Validate and standardize up to 100 US postal addresses (USPS/CASS correction) before mailing. Read-only: nothing is saved or sent.
- `click2mail_list_projects`: List projects. List the account's projects (jobs are grouped by project; jobs without one are grouped by month, e.g. "March 2022"), most recently updated first. Use a project name with click2mail\_list\_project\_jobs.
- `click2mail_list_project_jobs`: List jobs in a project. List the mailing jobs of one project (id, status, description). This is how to see the account's jobs: pick a project from click2mail\_list\_projects.
- `click2mail_list_jobs_by_app_signature`: List jobs by app signature. List the jobs that were created with a given `appSignature` (the label an integration puts on its jobs; click2mail\_create\_job sets it).
- `click2mail_get_job_status`: Get job status. Status of a job: numeric `status` and its `description` (for example 9 = Editing) plus the status URL.
- `click2mail_get_job_info`: Get job details. Full details of a job: print options, document, address list, dates, cost and payment.
- `click2mail_get_job_tracking`: Get job tracking. USPS tracking for a submitted job: per mail piece barcode, address, status, date and location. Tracking updates once a day, so one call per day is enough; nothing is tracked on staging.
- `click2mail_get_job_cost`: Get job cost. The exact cost of a created job (postage, printing, fees) for a payment type. Read it before click2mail\_submit\_job.

### Changes data (7)

- `click2mail_create_address_list`: Create address list. WRITE: upload a recipient address list (up to 500 addresses) to the account. The list is standardized (CASS) by Click2Mail; poll click2mail\_get\_address\_list until status 3, then use its id in click2mail\_create\_job. Creates data only; nothing is mailed or charged.
- `click2mail_upload_document_from_url`: Upload document from URL. WRITE: have Click2Mail fetch a PDF (or other supported file) from a public http(s) URL and store it as a document on the account. Returns the document id for click2mail\_create\_job. Creates data only; nothing is mailed or charged.
- `click2mail_create_job`: Create job (draft). WRITE: create a mailing job from an uploaded document and an address list. The job stays a draft (status Editing): nothing is printed, mailed or charged until click2mail\_submit\_job. Use the exact option strings from click2mail\_get\_product\_options. Returns the job id.
- `click2mail_request_job_proof`: Request job proof. WRITE: ask Click2Mail to render a proof (preview PDF) of a draft job. Free; nothing is mailed or charged. The reply names the proof; it takes a moment to render.
- `click2mail_submit_job`: Submit job (spends money). WRITE, SPENDS MONEY, NOT REVERSIBLE: submit a draft job for printing and USPS mailing. This charges postage and printing to the account (User Credit = prepaid balance, or Invoice) and the physical mail is sent to every recipient. Before calling: read click2mail\_get\_job\_cost and click2mail\_get\_credit, and get the user's explicit go-ahead for this job and amount. `confirm` must be true. Cancellation is only possible for Invoice jobs, before processing starts.
- `click2mail_cancel_job`: Cancel submitted job. WRITE: cancel a SUBMITTED job. The vendor documents this only for jobs paid by invoice and only before processing for mailing has started; otherwise it fails. The mailing is stopped for good, so get the user's explicit go-ahead first; `confirm` must be true. To remove a draft use click2mail\_delete\_job.
- `click2mail_delete_job`: Delete draft job. WRITE: delete a job that has not been submitted (status Editing or PendingProofAcceptence). Submitted jobs cannot be deleted; use click2mail\_cancel\_job.

### Your UsefulAPI plan (4)

- `click2mail_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `click2mail_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Click2Mail tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `click2mail_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Click2Mail (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `click2mail_cancel_subscription`: Cancel the paid plan. Cancel every paid Click2Mail subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run click2mail\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Click2Mail in Claude or ChatGPT?

Check your credit and estimate the cost of a mailing. Find a mailing job and follow its USPS tracking. Check and correct US addresses before mailing. Upload a document and an address list. Create a draft mailing job and request a proof. Submit a draft job for printing and mailing. See [what you can do](https://usefulapi.io/click2mail/#uses) for the details.

### Is this an official Click2Mail product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Click2Mail. The server calls the Click2Mail API with your own Click2Mail access, so it sees only the data that your account can see.

### How do I connect Click2Mail to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Click2Mail by UsefulAPI** and the URL `https://click2mail.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Click2Mail username** and **Click2Mail password**. Then turn on **Click2Mail by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http click2mail https://click2mail.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/click2mail/#connect).

### How do I connect Click2Mail to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Click2Mail by UsefulAPI** and the URL `https://click2mail.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Click2Mail username** and **Click2Mail password**. Then install **Click2Mail by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Click2Mail MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Click2Mail username** and **Click2Mail password**. See [Before you connect](https://usefulapi.io/click2mail/#setup) for where to find them.

### Do I put my Click2Mail key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Click2Mail username** and **Click2Mail password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Click2Mail credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Click2Mail API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Click2Mail.

### Can the AI change my Click2Mail data?

Yes, if you approve it. 7 of the 22 Click2Mail tools can create or change data. The other 15 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`click2mail_usage_status` is free). They do not change the limits of the Click2Mail API, which still apply. Each subscription covers this Click2Mail server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `click2mail_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `click2mail_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `click2mail_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Click2Mail tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `click2mail_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Click2Mail MCP server page](https://usefulapi.io/click2mail/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
