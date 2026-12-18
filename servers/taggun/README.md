# Taggun MCP server

> Scan receipts with Taggun OCR from a URL or file and read receipt-validation campaigns. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Taggun).

- Server URL: https://taggun.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/taggun/

## Connect Taggun to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Taggun by UsefulAPI, URL https://taggun.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Taggun%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ftaggun.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http taggun https://taggun.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install taggun@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Taggun by UsefulAPI' https://taggun.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add taggun --url https://taggun.usefulapi.io/mcp`, then `codex mcp login taggun`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Taggun by UsefulAPI, URL https://taggun.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Taggun by UsefulAPI, URL https://taggun.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://taggun.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Taggun API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Your key is emailed when you sign up and is always in your **Taggun account dashboard** (taggun.io/account). **Every scan this server runs counts against your own Taggun quota and plan** (free for the first 30 days or 1,000 scans, then billed per scan by Taggun). Your key is used only to call the Taggun API on your behalf; it is never shown to anyone.

## Example requests

- Which merchants are saved as known merchants for matching receipts?
- Read the receipt at https://example.com/receipt.jpg and list tax and total.
- Which receipt validation campaigns have I set up?
- What are the validation rules of my receipt campaigns, such as dates and merchants?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Taggun server only.

## Tools (10)

### Read only (3)

- `taggun_list_campaigns`: List validation campaigns. List the ids of the receipt-validation campaigns stored on your Taggun account (an empty list is normal). Does not use a scan. Needs the Campaign Validation feature; without it Taggun answers that the feature must be enabled.
- `taggun_get_campaign`: Get a validation campaign's rules. The stored validation rules of one campaign (dates, merchants, products, fraud checks, SmartValidate prompts). Does not use a scan.
- `taggun_export_reference_data`: Export account reference data (CSV). Read the reference data stored on your Taggun account as CSV: product\_categories (the category taxonomy), known\_merchants (merchant names and locations used for matching) or product\_codes (expected product codes). Read-only; does not use a scan. The text is cut at 40,000 characters.

### Changes data (3)

- `taggun_scan_receipt_url`: Scan a receipt or invoice from a URL. WRITE: this scan counts against YOUR Taggun quota and plan (free for the first 30 days or 1,000 scans, then billed per scan by Taggun), even if the receipt fails validation; it is never retried automatically. Document content is not logged by this server. Extract structured data (merchant, date, total, tax, and in verbose mode line items) from a receipt or invoice at a public https URL (JPEG, PNG, GIF, HEIF/HEIC or PDF up to 5 pages, max 20 MiB). The URL must be a public host name: no IP addresses, localhost, internal names, credentials or non-default ports.
- `taggun_scan_receipt_base64`: Scan an attached receipt or invoice. WRITE: this scan counts against YOUR Taggun quota and plan (free for the first 30 days or 1,000 scans, then billed per scan by Taggun), even if the receipt fails validation; it is never retried automatically. Document content is not logged by this server. Extract structured data from a receipt or invoice the user attached, or sent as base64 (JPEG, PNG, GIF, HEIC or PDF, up to 1.5 MB; for larger files at a public URL use taggun\_scan\_receipt\_url). Send exactly one of file or content\_base64. file: a file the user attached in the chat, or a public https link to the file. Never invent file contents, hashes or links.
- `taggun_validate_receipt_campaign_url`: Validate a receipt against a stored campaign. WRITE: this scan counts against YOUR Taggun quota and plan (free for the first 30 days or 1,000 scans, then billed per scan by Taggun), even if the receipt fails validation; it is never retried automatically. Document content is not logged by this server. Scan a receipt at a public https URL and check it against the rules of a campaign stored on your Taggun account (dates, merchants, products, balance owing, fraud checks). Returns pass/fail with reasons. Needs the Campaign Validation feature on your Taggun plan; use taggun\_list\_campaigns for the ids. Same URL rules as taggun\_scan\_receipt\_url.

### Your UsefulAPI plan (4)

- `taggun_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `taggun_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Taggun tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `taggun_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Taggun (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `taggun_cancel_subscription`: Cancel the paid plan. Cancel every paid Taggun subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run taggun\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Taggun in Claude or ChatGPT?

Read the data of a receipt or invoice from a link. Read the data of a receipt sent as file data. Check a receipt against a validation campaign. Review the rules of a validation campaign. Export the product categories, merchants or product codes. See [what you can do](https://usefulapi.io/taggun/#uses) for the details.

### Is this an official Taggun product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Taggun. The server calls the Taggun API with your own Taggun access, so it sees only the data that your account can see.

### How do I connect Taggun to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Taggun by UsefulAPI** and the URL `https://taggun.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Taggun API key**. Then turn on **Taggun by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http taggun https://taggun.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/taggun/#connect).

### How do I connect Taggun to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Taggun by UsefulAPI** and the URL `https://taggun.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Taggun API key**. Then install **Taggun by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Taggun MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Taggun API key**. See [Before you connect](https://usefulapi.io/taggun/#setup) for where to find it.

### Do I put my Taggun key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Taggun API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Taggun credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Taggun API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Taggun.

### Can the AI change my Taggun data?

Yes, if you approve it. 3 of the 6 Taggun tools can create or change data. The other 3 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`taggun_usage_status` is free). They do not change the limits of the Taggun API, which still apply. Each subscription covers this Taggun server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `taggun_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `taggun_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `taggun_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Taggun tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `taggun_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Taggun MCP server page](https://usefulapi.io/taggun/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
