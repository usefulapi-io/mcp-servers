# Signeasy MCP server

> Read pending and signed envelopes and templates; send reminders and cancel requests in Signeasy. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Signeasy).

- Server URL: https://signeasy.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/signeasy/

## Connect Signeasy to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Signeasy by UsefulAPI, URL https://signeasy.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Signeasy%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsigneasy.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http signeasy https://signeasy.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install signeasy@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Signeasy by UsefulAPI' https://signeasy.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add signeasy --url https://signeasy.usefulapi.io/mcp`, then `codex mcp login signeasy`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Signeasy by UsefulAPI, URL https://signeasy.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Signeasy by UsefulAPI, URL https://signeasy.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://signeasy.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you enter your own Signeasy app's client ID and secret, then sign in with your Signeasy account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create a live app in the Signeasy API dashboard under **Apps \> Live** (live apps need a Signeasy API plan). Add the redirect URL **https://signeasy.usefulapi.io/callback** and the scopes user:read, rs:read, rs:update, signed:read, template:manage and offline_access, then enter the app's client ID and secret here. The secret is stored encrypted and is used only to sign you in and refresh your Signeasy access.

This server reads your profile, pending and signed envelopes, and templates. It can send a signing reminder and cancel a pending envelope when you ask it to. You can revoke access from your Signeasy account settings.

## Example requests

- Which of my envelopes are still waiting for signatures?
- Show me the envelopes that were fully signed this month.
- Send a signing reminder for pending envelope 123456.
- Find the signed copy of the envelope I sent to the client last week.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Signeasy server only.

## Tools (14)

### Read only (8)

- `signeasy_get_account`: Get the signed-in account. Get the profile of the Signeasy user this login belongs to, with the plan and the envelope credits left. Use it to check the connection.
- `signeasy_list_pending_envelopes`: List pending envelopes. List envelopes that still wait for signatures, newest first, one page at a time. Covers the envelopes you sent and the ones waiting for your own signature. Set include\_expired to add expired envelopes.
- `signeasy_get_pending_envelope`: Get a pending envelope. Get the status, recipients, documents and expiry of one pending envelope by its pending\_file\_id.
- `signeasy_list_signed_envelopes`: List signed envelopes. List envelopes that every signer has signed, newest first, one page at a time. Each item has a signed\_file\_id for the other signed-envelope tools.
- `signeasy_get_signed_envelope`: Get a signed envelope. Get the details of one signed envelope by its signed\_file\_id: the signed document, its signers and the signature request it came from.
- `signeasy_get_signed_id_for_pending`: Find the signed envelope of a pending envelope. Find the signed envelope that belongs to a pending envelope. The reply id is the signed\_file\_id that the signed-envelope tools need.
- `signeasy_list_templates`: List templates. List the templates in the account: their names, roles and merge fields. Use a template id with signeasy\_get\_template.
- `signeasy_get_template`: Get a template. Get one template by id: its name, message, roles, fields and merge fields.

### Changes data (2)

- `signeasy_send_reminder`: Send a signing reminder. Email a reminder to the signers who have not signed a pending envelope yet. It sends email to real people. It works only on envelopes sent with embedded\_signing set to false.
- `signeasy_cancel_envelope`: Cancel a signature request. Cancel a pending envelope that is still out for signature. Signers can no longer sign it. Cancel is not undone by this server.

### Your UsefulAPI plan (4)

- `signeasy_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `signeasy_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Signeasy tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `signeasy_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Signeasy (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `signeasy_cancel_subscription`: Cancel the paid plan. Cancel every paid Signeasy subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run signeasy\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Signeasy in Claude or ChatGPT?

Check which envelopes still wait for signatures. Find the signed copy of a finished envelope. Check a template's fields before a new send. Remind the signers who have not signed yet. Cancel a signature request that is no longer needed. See [what you can do](https://usefulapi.io/signeasy/#uses) for the details.

### Is this an official Signeasy product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Signeasy. The server calls the Signeasy API with your own Signeasy access, so it sees only the data that your account can see.

### How do I connect Signeasy to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Signeasy by UsefulAPI** and the URL `https://signeasy.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your own **Signeasy** app's client ID and secret, then sign in and approve the access. Then turn on **Signeasy by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http signeasy https://signeasy.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/signeasy/#connect).

### How do I connect Signeasy to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Signeasy by UsefulAPI** and the URL `https://signeasy.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your own **Signeasy** app's client ID and secret, then sign in and approve the access. Then install **Signeasy by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Signeasy MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in with your own Signeasy API app (see [Before you connect](https://usefulapi.io/signeasy/#setup)). You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

A Signeasy account with API access and your own Signeasy API app (its client ID and secret). See [Before you connect](https://usefulapi.io/signeasy/#setup) for how to create it.

### Do I add an Authorization header to the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you enter your own Signeasy app's client ID and secret, then sign in with your Signeasy account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Signeasy credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Signeasy API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. You can revoke the access in Signeasy at any time.

### Can the AI change my Signeasy data?

Yes, if you approve it. 2 of the 10 Signeasy tools can create or change data. The other 8 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`signeasy_usage_status` is free). They do not change the limits of the Signeasy API, which still apply. Each subscription covers this Signeasy server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `signeasy_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `signeasy_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `signeasy_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Signeasy tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `signeasy_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Signeasy MCP server page](https://usefulapi.io/signeasy/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
