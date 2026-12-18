# Bouncer MCP server

> Verify emails and domains, run batch checks and read results, and check credits in Bouncer. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Bouncer).

- Server URL: https://bouncer.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/bouncer/

## Connect Bouncer to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Bouncer by UsefulAPI, URL https://bouncer.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Bouncer%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fbouncer.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http bouncer https://bouncer.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install bouncer@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Bouncer by UsefulAPI' https://bouncer.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add bouncer --url https://bouncer.usefulapi.io/mcp`, then `codex mcp login bouncer`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Bouncer by UsefulAPI, URL https://bouncer.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Bouncer by UsefulAPI, URL https://bouncer.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://bouncer.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Bouncer API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Bouncer → **API** (left menu) → **Generate API Key**. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Are these 500 signup emails deliverable before I import them?
- How many Bouncer credits do I have left?
- Is example.com a catch-all domain?
- Check jane@acme.com before I add her to the list.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Bouncer server only.

## Tools (12)

### Read only (5)

- `bouncer_get_credits`: Get credit balance. Return how many Bouncer verification credits the account has left. Free to call; limited to 10 requests per minute.
- `bouncer_verify_email`: Verify one email. Verify one email address in real time: syntax, domain, mailbox deliverability, disposable, role and full-mailbox checks. Spends 1 credit. Returns status (deliverable, risky, undeliverable, unknown), reason, score and any didYouMean suggestion.
- `bouncer_verify_domain`: Verify a domain. Check a domain's MX records and whether it is a catch-all domain. Spends 1 credit.
- `bouncer_get_batch`: Get batch status. Get a batch's status (queued, running, completed), processed count, credits used and per-status statistics.
- `bouncer_get_batch_results`: Get batch results. Download every result of a completed batch as JSON. Check bouncer\_get\_batch first and wait for status completed.

### Changes data (3)

- `bouncer_verify_emails_sync`: Verify emails (synchronous batch). Verify 1 to 9,999 emails in one call that returns when the results are known. Spends credits. Send such calls one after another, with 5 seconds to 10 minutes between calls. Bouncer keeps results 24 hours; after that, a repeat check spends credits again.
- `bouncer_create_batch`: Start a batch verification. Start an asynchronous batch verification of 1 to 9,999 emails. Returns a batchId. Spends credits as results arrive. Then poll bouncer\_get\_batch until status is completed, and read bouncer\_get\_batch\_results.
- `bouncer_finish_batch`: Finish a batch. Final step after every email is in the batch. Bouncer stops checking the emails not yet verified and returns their credits; calling this early leaves those emails unverified. Results are ready once bouncer\_get\_batch shows completed.

### Your UsefulAPI plan (4)

- `bouncer_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `bouncer_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Bouncer tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `bouncer_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Bouncer (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `bouncer_cancel_subscription`: Cancel the paid plan. Cancel every paid Bouncer subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run bouncer\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Bouncer in Claude or ChatGPT?

Check one address before you add it. Check whether a domain accepts any address. Verify a small list in one call. Run a large batch and collect results. Check remaining credits. See [what you can do](https://usefulapi.io/bouncer/#uses) for the details.

### Is this an official Bouncer product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Bouncer. The server calls the Bouncer API with your own Bouncer access, so it sees only the data that your account can see.

### How do I connect Bouncer to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Bouncer by UsefulAPI** and the URL `https://bouncer.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Bouncer API key**. Then turn on **Bouncer by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http bouncer https://bouncer.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/bouncer/#connect).

### How do I connect Bouncer to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Bouncer by UsefulAPI** and the URL `https://bouncer.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Bouncer API key**. Then install **Bouncer by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Bouncer MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Bouncer API key**. See [Before you connect](https://usefulapi.io/bouncer/#setup) for where to find it.

### Do I put my Bouncer key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Bouncer API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Bouncer credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Bouncer API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Bouncer.

### Can the AI change my Bouncer data?

Yes, if you approve it. 3 of the 8 Bouncer tools can create or change data. The other 5 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`bouncer_usage_status` is free). They do not change the limits of the Bouncer API, which still apply. Each subscription covers this Bouncer server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `bouncer_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `bouncer_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `bouncer_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Bouncer tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `bouncer_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Bouncer MCP server page](https://usefulapi.io/bouncer/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
