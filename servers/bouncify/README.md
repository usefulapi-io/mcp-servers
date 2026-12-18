# Bouncify MCP server

> Check Bouncify credits, verify emails and run confirmed bulk verification jobs. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Bouncify).

- Server URL: https://bouncify.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/bouncify/

## Connect Bouncify to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Bouncify by UsefulAPI, URL https://bouncify.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Bouncify%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fbouncify.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http bouncify https://bouncify.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install bouncify@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Bouncify by UsefulAPI' https://bouncify.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add bouncify --url https://bouncify.usefulapi.io/mcp`, then `codex mcp login bouncify`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Bouncify by UsefulAPI, URL https://bouncify.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Bouncify by UsefulAPI, URL https://bouncify.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://bouncify.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Bouncify API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create an API key in your **Bouncify dashboard**. Connecting reads your credit balance without verifying an address. Verification can spend Bouncify credits and requires confirmation. Optional API IP restrictions must permit your integration. A changed API key creates a separate UsefulAPI billing identity.

## Example requests

- How many Bouncify verification credits remain?
- Verify this email after I confirm the credit usage.
- Upload this email list without starting verification, then check its job status.
- Start verification of this ready bulk list after I confirm the credit usage.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Bouncify server only.

## Tools (9)

### Read only (2)

- `bouncify_credit_balance`: Read Bouncify credits. Read available Bouncify verification credits without verifying any email.
- `bouncify_bulk_status`: Read Bouncify bulk status. Read one existing job's preparation, verification progress and aggregate result counts. Does not start verification or download address-level results. Wait between polls; API docs specify 120 requests per minute.

### Changes data (3)

- `bouncify_verify_email`: Verify one email with Bouncify. Verify one address with a 30-second vendor timeout. Can spend Bouncify credits and requires confirm:true. Unknown and catch-all results do not guarantee delivery. Never automatically retry an uncertain response.
- `bouncify_create_bulk_list`: Upload a Bouncify email list. Upload 1–1,000 email addresses as a new list with auto\_verify:false. Does not start verification. Creates stored vendor data and requires confirm:true. Use bouncify\_start\_bulk\_verification after the job becomes ready.
- `bouncify_start_bulk_verification`: Start Bouncify bulk verification. Start a ready uploaded list. Can spend credits for every address, cannot be paused or cancelled, and requires confirm:true. Check job status and the dashboard before resubmitting an uncertain request.

### Your UsefulAPI plan (4)

- `bouncify_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `bouncify_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Bouncify tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `bouncify_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Bouncify (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `bouncify_cancel_subscription`: Cancel the paid plan. Cancel every paid Bouncify subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run bouncify\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Bouncify in Claude or ChatGPT?

Check credits before cleaning a list. Verify an email collected at signup. Prepare an email list for verification. Run an approved bulk verification job. See [what you can do](https://usefulapi.io/bouncify/#uses) for the details.

### Is this an official Bouncify product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Bouncify. The server calls the Bouncify API with your own Bouncify access, so it sees only the data that your account can see.

### How do I connect Bouncify to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Bouncify by UsefulAPI** and the URL `https://bouncify.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Bouncify API key**. Then turn on **Bouncify by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http bouncify https://bouncify.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/bouncify/#connect).

### How do I connect Bouncify to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Bouncify by UsefulAPI** and the URL `https://bouncify.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Bouncify API key**. Then install **Bouncify by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Bouncify MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Bouncify API key**. See [Before you connect](https://usefulapi.io/bouncify/#setup) for where to find it.

### Do I put my Bouncify key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Bouncify API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Bouncify credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Bouncify API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Bouncify.

### Can the AI change my Bouncify data?

Yes, if you approve it. 3 of the 5 Bouncify tools can create or change data. The other 2 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`bouncify_usage_status` is free). They do not change the limits of the Bouncify API, which still apply. Each subscription covers this Bouncify server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `bouncify_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `bouncify_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `bouncify_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Bouncify tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `bouncify_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Bouncify MCP server page](https://usefulapi.io/bouncify/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
