# Annature MCP server

> Read envelopes, templates and accounts, run status reports, and create draft envelopes in Annature. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Annature).

- Server URL: https://annature.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/annature/

## Connect Annature to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Annature by UsefulAPI, URL https://annature.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Annature%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fannature.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http annature https://annature.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install annature@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Annature by UsefulAPI' https://annature.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add annature --url https://annature.usefulapi.io/mcp`, then `codex mcp login annature`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Annature by UsefulAPI, URL https://annature.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Annature by UsefulAPI, URL https://annature.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://annature.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Annature API ID** and **Annature private API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In Annature, open **Settings → Developers** and create an API key. Enter both the API ID and private key. Use your own customer credentials; this connector does not use Annature's partner-only organisation provisioning. Your credentials are used for requests to Annature and to identify your organisation.

## Example requests

- Show me envelopes still waiting for signatures, oldest first.
- Find the completed envelopes from the last month.
- Create a draft envelope from this PDF and prepare it for review.
- Create a draft envelope for review before I send it from Annature.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Annature server only.

## Tools (11)

### Read only (6)

- `annature_list_envelopes`: List envelopes. List envelopes for the connected organisation. Supports exact-match filters and cursor pagination; draft envelopes are excluded unless status=draft.
- `annature_get_envelope`: Get envelope. Retrieve one envelope's details, recipients and temporary envelope-level download links by ID. The links expire (normally after 60 minutes); this endpoint does not return each document as a separate record.
- `annature_list_templates`: List templates. List usable templates for the connected organisation, with optional name and ISO 8601 creation-date filters. Annature caps this endpoint at 250 newest templates; it does not provide continuation here.
- `annature_list_accounts`: List accounts. List accounts in the connected organisation. This uses standard customer-key scope and does not access partner-managed organisations. Creation-date filters use ISO 8601.
- `annature_get_organisation`: Get organisation. Get the connected organisation's name, contact details, and default branding.
- `annature_envelope_status_report`: Envelope status report. Envelope status report for an inclusive UTC creation-date range of at most 366 calendar days, including drafts, with sent envelopes that still need signer or viewer action ordered oldest sent first. Reads up to 25 cursor pages for each status group; complete=false means a paging cap was reached or pagination stalled. Returns up to limit rows (default 100, max 500); rows\_left\_out reports rows beyond that output cap. The Free preview shows the five oldest outstanding envelopes first; paid plans get the requested result up to the limit. Report: on the Free plan each list shows only its first 5 rows; Pro, Pro+ and Max show every row.

### Changes data (1)

- `annature_create_draft_envelope`: Create draft envelope. Create an Annature draft envelope without sending invitations. Provide base64 encoded documents and recipients; recipient signature fields are not set here, so configure those in Annature before sending.

### Your UsefulAPI plan (4)

- `annature_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `annature_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Annature tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `annature_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Annature (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `annature_cancel_subscription`: Cancel the paid plan. Cancel every paid Annature subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run annature\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Annature in Claude or ChatGPT?

Find and open envelopes by status. Report sent envelopes that still need action. Check templates and accounts before a new envelope. Prepare a draft envelope for review. See [what you can do](https://usefulapi.io/annature/#uses) for the details.

### Is this an official Annature product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Annature. The server calls the Annature API with your own Annature access, so it sees only the data that your account can see.

### How do I connect Annature to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Annature by UsefulAPI** and the URL `https://annature.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Annature API ID** and **Annature private API key**. Then turn on **Annature by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http annature https://annature.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/annature/#connect).

### How do I connect Annature to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Annature by UsefulAPI** and the URL `https://annature.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Annature API ID** and **Annature private API key**. Then install **Annature by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Annature MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Annature API ID** and **Annature private API key**. See [Before you connect](https://usefulapi.io/annature/#setup) for where to find them.

### Do I put my Annature key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Annature API ID** and **Annature private API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Annature credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Annature API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Annature.

### Can the AI change my Annature data?

Yes, if you approve it. 1 of the 7 Annature tools can create or change data. The other 6 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`annature_usage_status` is free). They do not change the limits of the Annature API, which still apply. Each subscription covers this Annature server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `annature_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `annature_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `annature_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Annature tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `annature_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Annature MCP server page](https://usefulapi.io/annature/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
