# Autohost MCP server

> Read reservations, ID-check status and listings; approve or decline verification in Autohost. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Autohost).

- Server URL: https://autohost.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/autohost/

## Connect Autohost to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Autohost by UsefulAPI, URL https://autohost.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Autohost%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fautohost.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http autohost https://autohost.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install autohost@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Autohost by UsefulAPI' https://autohost.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add autohost --url https://autohost.usefulapi.io/mcp`, then `codex mcp login autohost`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Autohost by UsefulAPI, URL https://autohost.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Autohost by UsefulAPI, URL https://autohost.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://autohost.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Autohost API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the key in Autohost → **Settings → API** (Create API Key). Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which reservations need a manual review this week?
- Show me the verification status of the guest checking in tomorrow at our Harbor listing.
- Has the ID check idc-123 been completed yet?
- Is this guest email address valid and deliverable?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Autohost server only.

## Tools (18)

### Read only (13)

- `autohost_get_my_account`: Get my account. Return the Autohost account that the API key belongs to: name, company, and status. Good first call to confirm the connection.
- `autohost_search_reservations`: Search reservations. List reservations with filters: date range (check-in, check-out, created, or updated date), listing, guest email, OTA status, pending manual review, and Guest Portal completion. Use it to find reservation ids.
- `autohost_get_reservation`: Get a reservation. Get one reservation by id. Read only.
- `autohost_get_reservation_summary`: Get reservation summary. Get the summary view of one reservation. Read only.
- `autohost_get_reservation_status`: Get reservation status. Get the verification status of one reservation (verified, review, or pending), its PMS status, the supervised decision, the reason, and the business rules that fired.
- `autohost_get_reservation_screens`: Get reservation screens. List the Guest Portal screens of one reservation and which ones the guest completed.
- `autohost_get_reservation_payments`: Get reservation payments. List the payment records of one reservation. Read only.
- `autohost_get_reservation_notes`: Get reservation notes. List the notes saved on one reservation. Read only.
- `autohost_search_listings`: Search listings. List properties (listings) with their status, name, and building. Use it to find listing ids for reservation searches.
- `autohost_get_listing`: Get a listing. Get one listing by id. Read only.
- `autohost_get_id_check_status`: Get ID check status. Get the status of one ID verification (guest identity check). Read only.
- `autohost_validate_email`: Validate an email address. Check whether an email address is valid and deliverable. Read only; no message is sent to the address.
- `autohost_validate_phone`: Validate a phone number. Check whether a phone number is valid and its line type and country. Read only; no call or message is sent.

### Changes data (1)

- `autohost_set_reservation_verification`: Set supervised verification. Set the supervised verification of ONE reservation to approve or decline, with an optional internal note. This changes the reservation's verification status in Autohost.

### Your UsefulAPI plan (4)

- `autohost_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `autohost_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Autohost tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `autohost_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Autohost (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `autohost_cancel_subscription`: Cancel the paid plan. Cancel every paid Autohost subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run autohost\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Autohost in Claude or ChatGPT?

Find reservations that need a manual review. Check the ID verification of a guest. Validate a guest email address or phone number. Approve or decline a reservation's verification. Review a listing's reservation payments and notes. See [what you can do](https://usefulapi.io/autohost/#uses) for the details.

### Is this an official Autohost product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Autohost. The server calls the Autohost API with your own Autohost access, so it sees only the data that your account can see.

### How do I connect Autohost to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Autohost by UsefulAPI** and the URL `https://autohost.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Autohost API key**. Then turn on **Autohost by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http autohost https://autohost.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/autohost/#connect).

### How do I connect Autohost to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Autohost by UsefulAPI** and the URL `https://autohost.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Autohost API key**. Then install **Autohost by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Autohost MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Autohost API key**. See [Before you connect](https://usefulapi.io/autohost/#setup) for where to find it.

### Do I put my Autohost key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Autohost API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Autohost credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Autohost API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Autohost.

### Can the AI change my Autohost data?

Yes, if you approve it. 1 of the 14 Autohost tools can create or change data. The other 13 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`autohost_usage_status` is free). They do not change the limits of the Autohost API, which still apply. Each subscription covers this Autohost server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `autohost_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `autohost_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `autohost_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Autohost tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `autohost_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Autohost MCP server page](https://usefulapi.io/autohost/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
