# Trestle MCP server

> Validate phone numbers, line types and TCPA litigator risk in Trestle. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Trestle).

- Server URL: https://trestle.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/trestle/

## Connect Trestle to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Trestle by UsefulAPI, URL https://trestle.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Trestle%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ftrestle.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http trestle https://trestle.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install trestle@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Trestle by UsefulAPI' https://trestle.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add trestle --url https://trestle.usefulapi.io/mcp`, then `codex mcp login trestle`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Trestle by UsefulAPI, URL https://trestle.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Trestle by UsefulAPI, URL https://trestle.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://trestle.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Trestle API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Copy the key in the Trestle portal ([portal.trestleiq.com](https://portal.trestleiq.com)). Use the results only for identity or lead verification and caller routing, never for credit, insurance, employment, housing or benefits decisions. Your key is used only to call the Trestle API on your behalf and is never shown to anyone.

## Example requests

- Is the phone number +44 20 7946 0958 valid, and is it a mobile or a landline?
- Check whether this lead's number (206) 973-5100 is likely connected: give me the activity score.
- Does this US number belong to a known TCPA litigator before we call it?
- Validate these 20 lead phone numbers one by one and list the ones with an activity score of 30 or below.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Trestle server only.

## Tools (6)

### Read only (2)

- `trestle_validate_phone`: Validate a phone number. Check a phone number with Trestle Phone Validation. Returns whether it is valid, its country and carrier, its line type (Mobile, Landline, FixedVOIP, NonFixedVOIP, TollFree and so on), whether it is prepaid, and a 0-100 activity score (70 or above: likely connected; 30 or below: likely disconnected or unanswered). Does not return the owner's name. Use only for identity or lead verification, or caller routing. Never use the result for credit, insurance, employment, housing or benefits decisions (FCRA), or for marketing.
- `trestle_check_tcpa_litigator`: Check a US number for TCPA litigator risk. Validate a US phone number and run Trestle's TCPA litigator check. Returns add\_ons.litigator\_checks\['phone.is\_litigator\_risk'\]: true when the subscriber is a known TCPA litigator, null when the check could not finish. US numbers only. The check is a paid add-on and works only when it is enabled on the API key; otherwise add\_ons is missing from the reply. Use it to verify leads before you call or text them. Use only for identity or lead verification, or caller routing. Never use the result for credit, insurance, employment, housing or benefits decisions (FCRA), or for marketing. Trestle Phone Validation API: GET /3.0/phone\_intel with add\_ons=litigator\_checks.

### Your UsefulAPI plan (4)

- `trestle_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `trestle_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Trestle tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `trestle_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Trestle (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `trestle_cancel_subscription`: Cancel the paid plan. Cancel every paid Trestle subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run trestle\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Trestle in Claude or ChatGPT?

Confirm a lead's phone number is valid. Review a lead list by activity score. Screen US numbers for TCPA litigator risk. Route inbound calls by line type. See [what you can do](https://usefulapi.io/trestle/#uses) for the details.

### Is this an official Trestle product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Trestle. The server calls the Trestle API with your own Trestle access, so it sees only the data that your account can see.

### How do I connect Trestle to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Trestle by UsefulAPI** and the URL `https://trestle.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Trestle API key**. Then turn on **Trestle by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http trestle https://trestle.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/trestle/#connect).

### How do I connect Trestle to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Trestle by UsefulAPI** and the URL `https://trestle.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Trestle API key**. Then install **Trestle by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Trestle MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Trestle API key**. See [Before you connect](https://usefulapi.io/trestle/#setup) for where to find it.

### Do I put my Trestle key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Trestle API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Trestle credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Trestle API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Trestle.

### Can the AI change my Trestle data?

All 2 Trestle tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`trestle_usage_status` is free). They do not change the limits of the Trestle API, which still apply. Each subscription covers this Trestle server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `trestle_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `trestle_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `trestle_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Trestle tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `trestle_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Trestle MCP server page](https://usefulapi.io/trestle/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
