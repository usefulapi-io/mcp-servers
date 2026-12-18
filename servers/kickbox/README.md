# Kickbox MCP server

> Verify e-mail addresses and disposable domains, and run batch checks in Kickbox. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Kickbox).

- Server URL: https://kickbox.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/kickbox/

## Connect Kickbox to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Kickbox by UsefulAPI, URL https://kickbox.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Kickbox%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fkickbox.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http kickbox https://kickbox.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install kickbox@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Kickbox by UsefulAPI' https://kickbox.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add kickbox --url https://kickbox.usefulapi.io/mcp`, then `codex mcp login kickbox`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Kickbox by UsefulAPI, URL https://kickbox.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Kickbox by UsefulAPI, URL https://kickbox.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://kickbox.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Kickbox API key** and **Account region**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create a key in the Kickbox dashboard ([app.kickbox.com](https://app.kickbox.com)) under **API → Manage Keys**, with the Verify and Batch permissions. Production keys start with `live_`, sandbox keys with `test_`. If you sign in at app.eu.kickbox.com, pick the EU region. Your key is used only to call the Kickbox API on your behalf; it is never shown to anyone.

## Example requests

- Is jane@example.com a deliverable email address?
- Check these five addresses and tell me which ones are risky.
- Is mailinator.com a disposable email domain?
- What is the status of my last batch verification?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Kickbox server only.

## Tools (10)

### Read only (3)

- `kickbox_get_batch_status`: Get batch job status. Status of a Kickbox batch verification job: starting, processing (with per-result progress counts), completed (with stats: deliverable, undeliverable, risky, unknown, average sendex, address count, and a signed download\_url that expires after one hour) or failed (with the error). Free.
- `kickbox_get_batch_results`: Get batch job results. The per-address results of a COMPLETED Kickbox batch job: downloads the job's result CSV from the signed link Kickbox issues (no key is sent there) and returns its rows (at most 200, with a truncated flag) next to the job stats. If the job is not completed, returns its status instead. Free. GET /v2/verify-batch/{id}, then the download\_url.
- `kickbox_check_disposable_domain`: Check for a disposable e-mail domain. Check whether a domain (or the domain of an e-mail address) belongs to a known disposable e-mail provider such as mailinator.com. Kickbox's free open endpoint: no credits are spent and no API key is used. GET https://open.kickbox.com/v1/disposable/{domain}.

### Changes data (3)

- `kickbox_verify_email`: Verify an e-mail address. WRITE: spends 1 Kickbox verification credit from YOUR account per call (results of 'unknown' are free; a sandbox test\_ key spends nothing and returns mock results). Verifies one e-mail address in real time and returns result (deliverable, undeliverable, risky, unknown), reason, role/free/disposable/accept\_all flags, a did\_you\_mean typo suggestion, the sendex quality score (0-1) and credits\_remaining. Only verify addresses you have the right to check (Kickbox's terms forbid address harvesting and verifying addresses of people who have not opted in).
- `kickbox_verify_emails`: Verify up to 10 e-mail addresses. WRITE: spends up to 1 Kickbox verification credit PER ADDRESS from YOUR account (at most 10 addresses per call; 'unknown' results are free; a sandbox test\_ key spends nothing). Verifies the addresses in real time, 3 at a time, and returns one entry per address (the verification, or an error for that address) plus credits\_remaining. Stops early if the account runs out of credits. For more than 10 addresses use kickbox\_start\_batch\_verification. Only verify addresses you have the right to check. GET /v2/verify per address.
- `kickbox_start_batch_verification`: Start a batch verification job. WRITE: spends up to 1 Kickbox verification credit PER ADDRESS from YOUR account (capped at 100 addresses per call; unknown results are free; a sandbox test\_ key spends nothing). Starts an asynchronous batch verification job and returns its job id; poll it with kickbox\_get\_batch\_status and read the results with kickbox\_get\_batch\_results. Each call starts a NEW billed job, so do not retry it blindly after an error: the job may already exist. Only verify addresses you have the right to check (Kickbox's terms forbid harvesting and verifying addresses of people who have not opted in). No completion callback is set.

### Your UsefulAPI plan (4)

- `kickbox_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `kickbox_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Kickbox tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `kickbox_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Kickbox (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `kickbox_cancel_subscription`: Cancel the paid plan. Cancel every paid Kickbox subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run kickbox\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Kickbox in Claude or ChatGPT?

Check one address at sign-up. Check a short list of addresses. Verify up to 100 addresses as a batch job. Check whether a domain is disposable. See [what you can do](https://usefulapi.io/kickbox/#uses) for the details.

### Is this an official Kickbox product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Kickbox. The server calls the Kickbox API with your own Kickbox access, so it sees only the data that your account can see.

### How do I connect Kickbox to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Kickbox by UsefulAPI** and the URL `https://kickbox.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Kickbox API key** and **Account region**. Then turn on **Kickbox by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http kickbox https://kickbox.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/kickbox/#connect).

### How do I connect Kickbox to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Kickbox by UsefulAPI** and the URL `https://kickbox.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Kickbox API key** and **Account region**. Then install **Kickbox by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Kickbox MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Kickbox API key** and **Account region**. See [Before you connect](https://usefulapi.io/kickbox/#setup) for where to find them.

### Do I put my Kickbox key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Kickbox API key** and **Account region**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Kickbox credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Kickbox API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Kickbox.

### Can the AI change my Kickbox data?

Yes, if you approve it. 3 of the 6 Kickbox tools can create or change data. The other 3 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`kickbox_usage_status` is free). They do not change the limits of the Kickbox API, which still apply. Each subscription covers this Kickbox server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `kickbox_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `kickbox_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `kickbox_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Kickbox tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `kickbox_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Kickbox MCP server page](https://usefulapi.io/kickbox/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
