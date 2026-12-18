# NeverBounce MCP server

> Business email verification, credits and bulk jobs. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by NeverBounce).

- Server URL: https://neverbounce.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/neverbounce/

## Connect NeverBounce to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name NeverBounce by UsefulAPI, URL https://neverbounce.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=NeverBounce%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fneverbounce.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http neverbounce https://neverbounce.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install neverbounce@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'NeverBounce by UsefulAPI' https://neverbounce.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add neverbounce --url https://neverbounce.usefulapi.io/mcp`, then `codex mcp login neverbounce`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name NeverBounce by UsefulAPI, URL https://neverbounce.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name NeverBounce by UsefulAPI, URL https://neverbounce.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://neverbounce.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **NeverBounce API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create a **Custom Integration** app in the NeverBounce dashboard (Apps → Custom Integration) and copy the key (`secret_...`) from its overview page. Use a V4 key; old V3 credentials do not work. Verifying addresses and starting jobs spends your NeverBounce credits. Use a dedicated Custom Integration key; only connect systems authorized to process these business contacts. Requested addresses, job results and account-credit information pass to your chosen AI client and its LLM provider; verifying addresses sends them to NeverBounce and spends vendor credits. Three write tools verify one address, create a bulk job, or start/sample a job; they do not send email. Single checks are for point-of-entry use, not loops over lists. Review NeverBounce data-contribution privacy settings and terms, which govern its use of business contact data. Reset this app key in NeverBounce to stop access. Billing is per key and changes if it is reset.

## Example requests

- How many NeverBounce verification credits do I have left?
- Show the progress and bounce estimate of my latest bulk verification job.
- Create a bulk job from the business email addresses I provide, without starting verification.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per Custom Integration API key, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per Custom Integration API key, 100,000 tool calls / month
- Max: $95/mo · $950/yr per Custom Integration API key, 1,000,000 tool calls / month

Each paid plan covers this NeverBounce server only.

## Tools (12)

### Read only (5)

- `neverbounce_get_account_info`: Get account info and credits. Credits left (paid and free), credits used, and how many verification jobs are completed, queued, processing or under review. Free: it spends no credits.
- `neverbounce_list_jobs`: List verification jobs. Bulk verification jobs of the account (most recent first as NeverBounce returns them) with id, status, filename, timestamps, totals per result (valid, invalid, catchall, disposable, unknown, duplicates, bad\_syntax), bounce estimate and percent complete. Filter by id, exact filename or status.
- `neverbounce_get_job`: Get job status. One verification job: status (waiting, parsing, running, complete, failed, under\_review...), failure reason, timestamps, totals (records, billable = credits it will use, processed, valid, invalid, catchall, disposable, unknown, duplicates, bad\_syntax), bounce estimate and percent complete. Poll this until status is complete.
- `neverbounce_get_job_results`: Get job results (paged). Per-address results of a job: the submitted row (data) and its verification (result, flags, suggested\_correction, address info). Paged; use neverbounce\_download\_job\_results for a CSV. The job must be complete.
- `neverbounce_download_job_results`: Download job results as CSV. The results of a complete job as CSV text (the submitted columns plus email\_status), cut at 200000 characters with a note when longer (use neverbounce\_get\_job\_results to page through large jobs). By default every result type is included; set a type to false to leave it out.

### Changes data (3)

- `neverbounce_verify_email`: Verify one email address. WRITE: SPENDS 1 of your NeverBounce credits per call. Verifies ONE e-mail address and returns result (valid, invalid, disposable, catchall or unknown), flags (e.g. has\_dns\_mx, role\_account, free\_email\_host), a suggested correction for typos like gmal.com, and optionally the parsed address parts. NeverBounce's usage rules: use this for a single address at the point of entry; do NOT call it in a loop over a list or database (the account can be locked) - use neverbounce\_create\_job for lists.
- `neverbounce_create_job`: Create a bulk verification job. WRITE: creates a bulk verification job from up to 100 e-mail addresses given in this call, and has NeverBounce parse it. It does NOT start the verification and spends NO credits; run neverbounce\_start\_job afterwards (that spends 1 credit per billable address). Put ALL the addresses of one list into ONE job: NeverBounce's rules allow 10 concurrent jobs and 50 runs a day, and many small jobs in a short time can get the account locked. Returns the job\_id.
- `neverbounce_start_job`: Start a verification job. WRITE: STARTS a created job and SPENDS 1 credit per billable address (shown as total.billable in neverbounce\_get\_job); it cannot be stopped or undone. Safety: you must pass max\_credits, and the job is refused when its billable count is above it or above 1000 (start bigger jobs in the NeverBounce dashboard). The job must be in status waiting or waiting\_analyzed. With run\_sample true it only runs the free sample analysis (estimated bounce rate) and spends nothing.

### Your UsefulAPI plan (4)

- `neverbounce_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `neverbounce_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the NeverBounce tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `neverbounce_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for NeverBounce (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `neverbounce_cancel_subscription`: Cancel the paid plan. Cancel every paid NeverBounce subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run neverbounce\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with NeverBounce in Claude or ChatGPT?

Check remaining verification credits. Review a bulk verification job. Prepare a business contact list. Verify a newly entered business email. See [what you can do](https://usefulapi.io/neverbounce/#uses) for the details.

### Is this an official NeverBounce product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by NeverBounce. The server calls the NeverBounce API with your own NeverBounce access, so it sees only the data that your account can see.

### How do I connect NeverBounce to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **NeverBounce by UsefulAPI** and the URL `https://neverbounce.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **NeverBounce API key**. Then turn on **NeverBounce by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http neverbounce https://neverbounce.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/neverbounce/#connect).

### How do I connect NeverBounce to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **NeverBounce by UsefulAPI** and the URL `https://neverbounce.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **NeverBounce API key**. Then install **NeverBounce by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted NeverBounce MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **NeverBounce API key**. See [Before you connect](https://usefulapi.io/neverbounce/#setup) for where to find it.

### Do I put my NeverBounce key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **NeverBounce API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my NeverBounce credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the NeverBounce API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in NeverBounce.

### Can the AI change my NeverBounce data?

Yes, if you approve it. 3 of the 8 NeverBounce tools can create or change data. The other 5 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`neverbounce_usage_status` is free). They do not change the limits of the NeverBounce API, which still apply. Each subscription covers this NeverBounce server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `neverbounce_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `neverbounce_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `neverbounce_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a NeverBounce tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `neverbounce_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [NeverBounce MCP server page](https://usefulapi.io/neverbounce/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
