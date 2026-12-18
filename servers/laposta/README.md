# Laposta MCP server

> Read Laposta lists, members, campaigns and reports; add members and build campaigns. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Laposta).

- Server URL: https://laposta.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/laposta/

## Connect Laposta to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Laposta by UsefulAPI, URL https://laposta.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Laposta%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Flaposta.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http laposta https://laposta.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install laposta@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Laposta by UsefulAPI' https://laposta.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add laposta --url https://laposta.usefulapi.io/mcp`, then `codex mcp login laposta`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Laposta by UsefulAPI, URL https://laposta.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Laposta by UsefulAPI, URL https://laposta.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://laposta.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Laposta API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Laposta under **Account → Integrations → API** (free accounts can have 3 keys). The key gives access to the whole account, so a dedicated key for this connection is easy to revoke later. We use your key only to call the Laposta API for you and, as a one-way hash, to identify your account for billing. Nobody else sees it.

**Before you connect:** with Full access, the AI can add and change members (also their subscription state), create campaign drafts, change campaign content and send test emails. Some changes cannot be undone, and a double opt-in list emails new members a confirmation. The AI can never delete members, lists or campaigns, or send a campaign. Choose **Read only** to block all changes. Your data can be processed outside the Netherlands ([Privacy Policy](https://usefulapi.io/privacy)).

## Example requests

- How many active subscribers does each of my Laposta lists have?
- Show the open and click rates of my last five newsletters.
- Find the subscriber maartje@example.com and show what she opened recently.
- Add jan@example.com to my newsletter list and unsubscribe piet@example.com.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per account, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per account, 100,000 tool calls / month
- Max: $95/mo · $950/yr per account, 1,000,000 tool calls / month

Each paid plan covers this Laposta server only.

## Tools (22)

### Read only (13)

- `laposta_list_lists`: List mailing lists. List all mailing lists of the Laposta account with member counts (active, unsubscribed, cleaned). Use the list\_id in the other tools.
- `laposta_get_list`: Get a mailing list. Get one mailing list: name, state, notification addresses and member counts.
- `laposta_list_fields`: List a list's fields. List the custom fields of a mailing list (name, custom\_name used as the key in custom\_fields, datatype, required, options). Call this before adding or updating a member.
- `laposta_list_segments`: List a list's segments. List the segments of a mailing list (a segment id can be a campaign recipient together with its list).
- `laposta_list_members`: List members of a list. List the members (subscribers) of a mailing list, one page at a time. Filter by state, free-text search (email and field values) or label. Contains personal data: only fetch what the task needs.
- `laposta_get_member`: Get a member. Get one member of a list by member id or email address: state, signup/confirm dates and custom field values.
- `laposta_get_member_history`: Get a member's event history. The event history of one member (subscribed, confirmed, opened, clicked, bounced, unsubscribed, automations ...), newest first by default. Optionally limited to one campaign or a date range. Paged by cursor.
- `laposta_list_campaigns`: List campaigns. List the account's campaigns (name, subject, sender, recipient lists, delivery moments). Use limit/offset to page.
- `laposta_get_campaign`: Get a campaign. Get one campaign: name, subject, preview text, sender, reply-to, recipients, delivery moments and web version URL.
- `laposta_get_campaign_content`: Get a campaign's content. Get the plain-text content of a campaign (and its import\_url if it was imported). Set include\_html to also get the full HTML (large).
- `laposta_get_campaign_history`: Get a campaign's event history. Recipient events of one campaign (delivered, opened, clicked, bounced, unsubscribed ...), newest first by default, optionally within a date range. Paged by cursor. For totals use laposta\_get\_report.
- `laposta_list_reports`: List campaign reports. Result figures of all campaigns: sent, accepted, opened, clicked, bounced, unsubscribed, with ratios. Use limit/offset to page.
- `laposta_get_report`: Get a campaign report. Result figures of one campaign: sent, accepted, unique opens and clicks, bounces, complaints, unsubscribes and their ratios.

### Changes data (5)

- `laposta_add_member`: Add a member to a list. WRITE: add one email address to a mailing list (subscribe). On a double opt-in list Laposta sends the confirmation email to that address. The address must have given consent. With upsert, an existing active member's fields are overwritten; an unsubscribed member is re-activated unless suppress\_reactivation is set.
- `laposta_update_member`: Update a member. WRITE: change a member's custom field values and/or email address, or unsubscribe the member (state: unsubscribed). Only the fields you pass change. Re-subscribing a person is not offered here: do it in the Laposta app or with laposta\_add\_member upsert only when they asked for it.
- `laposta_create_campaign`: Create a campaign draft. WRITE: create a new regular campaign (a draft: it is NOT filled, scheduled or sent). Fill it with laposta\_set\_campaign\_content, check it with laposta\_send\_test\_email and send it in the Laposta app. The from\_email must be an approved sender address of the account.
- `laposta_set_campaign_content`: Set a campaign's content. WRITE: replace a campaign's content with your HTML, or let Laposta import it from a URL (html wins if both are given). Does not send anything. The reply's report lists problems Laposta found (javascript, missing unsubscribe link, missing images).
- `laposta_send_test_email`: Send a campaign test email. WRITE: send a test copy of a campaign (it must have content and not be sent yet) to ONE email address. Does not send the campaign to its recipients.

### Your UsefulAPI plan (4)

- `laposta_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `laposta_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Laposta tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `laposta_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Laposta (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `laposta_cancel_subscription`: Cancel the paid plan. Cancel every paid Laposta subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run laposta\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Laposta in Claude or ChatGPT?

Count subscribers on each mailing list. Compare the results of recent newsletters. See what one subscriber has done. Review a campaign before it goes out. Subscribe or unsubscribe people. Prepare a newsletter draft and send a test. See [what you can do](https://usefulapi.io/laposta/#uses) for the details.

### Is this an official Laposta product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Laposta. The server calls the Laposta API with your own Laposta access, so it sees only the data that your account can see.

### How do I connect Laposta to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Laposta by UsefulAPI** and the URL `https://laposta.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Laposta API key**. Then turn on **Laposta by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http laposta https://laposta.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/laposta/#connect).

### How do I connect Laposta to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Laposta by UsefulAPI** and the URL `https://laposta.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Laposta API key**. Then install **Laposta by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Laposta MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Laposta API key**. See [Before you connect](https://usefulapi.io/laposta/#setup) for where to find it.

### Do I put my Laposta key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Laposta API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Laposta credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Laposta API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Laposta.

### Can the AI change my Laposta data?

Yes, if you approve it. 5 of the 18 Laposta tools can create or change data. The other 13 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`laposta_usage_status` is free). They do not change the limits of the Laposta API, which still apply. Each subscription covers this Laposta server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `laposta_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `laposta_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `laposta_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Laposta tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `laposta_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Laposta MCP server page](https://usefulapi.io/laposta/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
