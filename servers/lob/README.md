# Lob MCP server

> Verify US & international addresses and send physical mail (postcards, letters, checks) via Lob. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Lob).

- Server URL: https://lob.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/lob/

## Connect Lob to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Lob by UsefulAPI, URL https://lob.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Lob%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Flob.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http lob https://lob.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install lob@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Lob by UsefulAPI' https://lob.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add lob --url https://lob.usefulapi.io/mcp`, then `codex mcp login lob`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Lob by UsefulAPI, URL https://lob.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Lob by UsefulAPI, URL https://lob.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://lob.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Lob API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Lob → **Settings → API Keys** ([dashboard.lob.com](https://dashboard.lob.com/settings/api-keys)). Use a `test_` key to avoid real mail/charges. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Is 185 Berry Street, San Francisco CA a deliverable address?
- Which city and state does ZIP code 94107 belong to?
- Show me the postcards I sent recently and their delivery status.
- Which saved addresses do I have in my account?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr, 100,000 tool calls / month
- Max: $95/mo · $950/yr, 1,000,000 tool calls / month

Each paid plan covers this Lob server only.

## Tools (24)

### Read only (14)

- `lob_verify_us_address`: Verify a US address. Validate & standardize a US address, returning deliverability, corrected components, and a confidence score. Pass either a single freeform `address` string OR structured `primary_line`/`city`/`state`/`zip_code`. Non-mutating (no mail sent).
- `lob_verify_intl_address`: Verify an international address. Validate & standardize a non-US address. `country` (2-letter ISO code) is required. Non-mutating (no mail sent).
- `lob_us_zip_lookup`: Look up a US ZIP code. Return the cities and state associated with a US ZIP code. Non-mutating.
- `lob_us_autocomplete`: Autocomplete a US address. Suggest complete US addresses from a partial primary line — useful for address entry. Non-mutating.
- `lob_list_postcards`: List postcards. List sent/scheduled postcards, newest first.
- `lob_get_postcard`: Get a postcard. Retrieve a single postcard by id, including status, PDF url, and expected delivery.
- `lob_list_letters`: List letters. List sent/scheduled letters, newest first.
- `lob_get_letter`: Get a letter. Retrieve a single letter by id, including status, PDF url, and tracking.
- `lob_list_checks`: List checks. List sent/scheduled checks, newest first.
- `lob_get_check`: Get a check. Retrieve a single check by id, including amount, status, and check number.
- `lob_list_self_mailers`: List self-mailers. List sent/scheduled self-mailers, newest first.
- `lob_list_addresses`: List saved addresses. List saved address records, newest first.
- `lob_get_address`: Get a saved address. Retrieve a single saved address record by id.
- `lob_list_templates`: List templates. List saved HTML templates usable as postcard/letter artwork.

### Changes data (6)

- `lob_create_address`: Save an address record. Create a reusable saved address record (does NOT send any mail). Returns an address id (adr\_…) usable as `to`/`from` in mail tools.
- `lob_create_postcard`: Send a postcard (COSTS MONEY). ⚠️ SENDS A REAL POSTCARD and charges your Lob account (use a test\_ key to avoid real mail/charges). `to` and `from` accept an existing address id (adr\_…) or an inline address object. `front`/`back` accept an HTML string, a hosted asset URL, or a template id (tmpl\_…). Cancelable only before `send_date`.
- `lob_create_letter`: Send a letter (COSTS MONEY). ⚠️ SENDS A REAL LETTER and charges your Lob account (use a test\_ key to avoid real mail/charges). `to`/`from` accept an address id (adr\_…) or inline object. `file` accepts an HTML string, a hosted PDF/URL, or a template id (tmpl\_…). `color` is required. Cancelable only before `send_date`. Tracked mail: `extra_service` = certified (U.S. addresses: tracking + proof of delivery), certified\_return\_receipt (certified + the recipient's electronic signature) or registered (international addresses only); extra cost, first class only, not for us\_legal size. The tracking number is on the letter (lob\_get\_letter).
- `lob_create_check`: Send a check (COSTS MONEY). WRITE: ⚠️ SENDS A REAL CHECK and pays from your Lob bank account (use a test\_ key to avoid real money). Ask the user before calling this tool, and set `confirm` to true only after they approve the amount, bank account and recipient. `bank_account` is a verified bank account id (bank\_…) from the Lob dashboard; this tool does not create bank accounts. `to` and `from` accept an address id (adr\_…) or an inline object with a name or company. Pass the same `idempotency_key` when you retry.
- `lob_create_self_mailer`: Send a self-mailer (COSTS MONEY). WRITE: ⚠️ SENDS A REAL SELF-MAILER and charges your Lob account (use a test\_ key to avoid real mail/charges). Ask the user before calling this tool, and set `confirm` to true only after they approve the recipient and artwork. `inside` and `outside` accept an HTML string, a hosted asset URL, or a template id (tmpl\_…). `to` and `from` accept an address id (adr\_…) or an inline object. Pass the same `idempotency_key` when you retry.
- `lob_cancel_postcard`: Cancel a scheduled postcard. Cancel a postcard before its send\_date so it is never mailed (and not billed). Fails if the send window has passed.

### Your UsefulAPI plan (4)

- `lob_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `lob_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Lob tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `lob_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Lob (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `lob_cancel_subscription`: Cancel the paid plan. Cancel every paid Lob subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run lob\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Lob in Claude or ChatGPT?

Check if a US or international address is deliverable. Complete an address or look up a ZIP code. Review sent postcards and letters and their status. Save an address and send a postcard or letter. Cancel a scheduled postcard before it is mailed. See [what you can do](https://usefulapi.io/lob/#uses) for the details.

### Is this an official Lob product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Lob. The server calls the Lob API with your own Lob access, so it sees only the data that your account can see.

### How do I connect Lob to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Lob by UsefulAPI** and the URL `https://lob.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Lob API key**. Then turn on **Lob by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http lob https://lob.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/lob/#connect).

### How do I connect Lob to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Lob by UsefulAPI** and the URL `https://lob.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Lob API key**. Then install **Lob by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Lob MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Lob API key**. See [Before you connect](https://usefulapi.io/lob/#setup) for where to find it.

### Do I put my Lob key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Lob API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Lob credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Lob API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Lob.

### Can the AI change my Lob data?

Yes, if you approve it. 6 of the 20 Lob tools can create or change data. The other 14 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`lob_usage_status` is free). They do not change the limits of the Lob API, which still apply. Each subscription covers this Lob server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `lob_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `lob_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `lob_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Lob tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `lob_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Lob MCP server page](https://usefulapi.io/lob/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
