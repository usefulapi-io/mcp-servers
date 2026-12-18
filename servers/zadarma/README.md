# Zadarma MCP server

> Read balance, tariffs, SIP and PBX status and call logs; send SMS in Zadarma. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Zadarma).

- Server URL: https://zadarma.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/zadarma/

## Connect Zadarma to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Zadarma by UsefulAPI, URL https://zadarma.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Zadarma%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fzadarma.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http zadarma https://zadarma.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install zadarma@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Zadarma by UsefulAPI' https://zadarma.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add zadarma --url https://zadarma.usefulapi.io/mcp`, then `codex mcp login zadarma`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Zadarma by UsefulAPI, URL https://zadarma.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Zadarma by UsefulAPI, URL https://zadarma.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://zadarma.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **API key (user key)** and **Secret key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find both at **my.zadarma.com → API**. Your keys are used only to sign calls to Zadarma on your behalf; they are never shown to anyone.

## Example requests

- What is my Zadarma balance, and what is my current price plan?
- Which SIP numbers on my account are online right now?
- How much does a call to +44 20 3769 1880 cost on my plan?
- Send an SMS to +442037691880 saying the office closes at 5 pm.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Zadarma server only.

## Tools (20)

### Read only (13)

- `zadarma_get_balance`: Get account balance. Get the current account balance and its currency. Good first call to check the account works.
- `zadarma_get_tariff`: Get price plan. Get the account's current price plan (tariff).
- `zadarma_get_call_price`: Get call rate for a number. Get the per-minute call rate in the account's price plan for one phone number (destination, prefix and currency).
- `zadarma_list_sip_numbers`: List SIP numbers. List the SIP numbers (IDs, names and status) on the account.
- `zadarma_get_sip_status`: Get SIP number status. Check whether one SIP number is online.
- `zadarma_list_pbx_extensions`: List PBX extensions. List the extensions of the cloud PBX (number, name and settings).
- `zadarma_get_pbx_extension_status`: Get PBX extension status. Check whether one PBX extension is online.
- `zadarma_list_virtual_numbers`: List virtual numbers. List the virtual (direct) phone numbers rented on the account.
- `zadarma_get_call_statistics`: Get call statistics. Get the call log for a period, optionally for one SIP number. Limited to 3 calls per minute per user: do not poll it. For live PBX data, use webhooks instead.
- `zadarma_get_call_recording_link`: Get call recording link. Get a temporary download link for a call recording. Give the call\_id or the pbx\_call\_id from zadarma\_get\_pbx\_call\_statistics (rows with is\_recorded true); the id field of zadarma\_get\_call\_statistics is not a call\_id. A pbx\_call\_id can return several links.
- `zadarma_get_pbx_call_statistics`: Get PBX call statistics. Get the cloud PBX call log for a period: per call the call\_id, pbx\_call\_id, extension (sip), start time, caller id, destination, disposition (answered, busy, no answer …), seconds and is\_recorded. Use call\_id or pbx\_call\_id with zadarma\_get\_call\_recording\_link and call\_id with zadarma\_get\_call\_transcript. Up to 1000 rows per page (skip/limit). Limited to 3 statistics calls per minute per user: do not poll it; use one wide period and page. Zadarma API: GET /v1/statistics/pbx/ (version 2).
- `zadarma_get_call_transcript`: Get call transcript. Get the speech recognition (transcript) of one recorded PBX call: recognitionStatus, language, and the text as phrases (default) or words with start/end times, per channel. recognitionStatus 'ready for recognize' means no transcript exists yet: start one with zadarma\_start\_call\_transcription (or turn on automatic recognition for the extension in Zadarma). 'in progress' means try again later.
- `zadarma_list_sms_templates`: List SMS templates. List the SMS templates on the account, by category.

### Changes data (3)

- `zadarma_start_call_transcription`: Start call transcription. WRITE: ask Zadarma to start speech recognition of one recorded PBX call. Zadarma requires manual recognition to be enabled in the extension's settings first. Recognition is a Zadarma service that may be charged under the account's price plan; ask the user before starting many. Read the result later with zadarma\_get\_call\_transcript.
- `zadarma_send_sms`: Send SMS. Send an SMS to up to 10 phone numbers. This sends real messages and uses account balance; each send is billed. It is not retried, so check the result before sending again.
- `zadarma_request_callback`: Start callback call. WRITE: ask the user before starting a callback. By default Zadarma calls `from` first, then connects it to `to`. With `predicted` true, Zadarma calls `to` first and connects `from` only if `to` answers. The call uses account balance. It is not retried, so check the reply before starting another.

### Your UsefulAPI plan (4)

- `zadarma_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `zadarma_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Zadarma tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `zadarma_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Zadarma (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `zadarma_cancel_subscription`: Cancel the paid plan. Cancel every paid Zadarma subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run zadarma\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Zadarma in Claude or ChatGPT?

Check the balance and the call rates. See which SIP and PBX extensions are online. Review PBX calls, recordings and transcripts. List the virtual numbers and SMS templates. Send an SMS to up to 10 numbers. See [what you can do](https://usefulapi.io/zadarma/#uses) for the details.

### Is this an official Zadarma product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Zadarma. The server calls the Zadarma API with your own Zadarma access, so it sees only the data that your account can see.

### How do I connect Zadarma to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Zadarma by UsefulAPI** and the URL `https://zadarma.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **API key (user key)** and **Secret key**. Then turn on **Zadarma by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http zadarma https://zadarma.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/zadarma/#connect).

### How do I connect Zadarma to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Zadarma by UsefulAPI** and the URL `https://zadarma.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **API key (user key)** and **Secret key**. Then install **Zadarma by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Zadarma MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **API key (user key)** and **Secret key**. See [Before you connect](https://usefulapi.io/zadarma/#setup) for where to find them.

### Do I put my Zadarma key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **API key (user key)** and **Secret key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Zadarma credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Zadarma API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Zadarma.

### Can the AI change my Zadarma data?

Yes, if you approve it. 3 of the 16 Zadarma tools can create or change data. The other 13 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`zadarma_usage_status` is free). They do not change the limits of the Zadarma API, which still apply. Each subscription covers this Zadarma server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `zadarma_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `zadarma_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `zadarma_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Zadarma tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `zadarma_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Zadarma MCP server page](https://usefulapi.io/zadarma/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
