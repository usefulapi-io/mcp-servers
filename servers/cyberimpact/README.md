# Cyberimpact MCP server

> Read Cyberimpact members, groups and mailing results; add members, send opt-ins, create mailings. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Cyberimpact).

- Server URL: https://cyberimpact.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/cyberimpact/

## Connect Cyberimpact to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Cyberimpact by UsefulAPI, URL https://cyberimpact.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Cyberimpact%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fcyberimpact.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http cyberimpact https://cyberimpact.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install cyberimpact@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Cyberimpact by UsefulAPI' https://cyberimpact.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add cyberimpact --url https://cyberimpact.usefulapi.io/mcp`, then `codex mcp login cyberimpact`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Cyberimpact by UsefulAPI, URL https://cyberimpact.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Cyberimpact by UsefulAPI, URL https://cyberimpact.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://cyberimpact.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Cyberimpact API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In Cyberimpact open **Developers → API tokens** and create a token (a long text with two dots in it). It acts with your account's rights and can be revoked there at any time. Your token is used only to call the Cyberimpact API on your behalf; it is never shown to anyone. This is a token for integrations, not your Cyberimpact password.

## Example requests

- Which of my last 5 mailings had the best open and click rates?
- List the addresses that hard-bounced in the last 30 days.
- Show how many members are in each of my groups.
- Send an opt-in email to jane@example.com for my Newsletter group.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Cyberimpact server only.

## Tools (29)

### Read only (18)

- `cyberimpact_get_account`: Get account. Check the connection and show which Cyberimpact account the API token belongs to (username, email, account name).
- `cyberimpact_list_members`: List members. List subscribed contacts (members) with name, email, language, consent type, mailing counts and custom fields. status: active (in at least one group, default), orphans (in no group) or all. Filter by the date a member joined or was last updated. Bounced and unsubscribed members have their own tools.
- `cyberimpact_get_member`: Get member. One member by email address or id: all attributes, consent type, mailings received/opened/clicked and custom fields (keyed by custom field id; see cyberimpact\_list\_custom\_fields).
- `cyberimpact_get_member_groups`: Get member's groups. The groups a member belongs to (id, title, public/private, dynamic).
- `cyberimpact_get_member_mailings`: Get member's mailings. The mailings a member received (use it to see what a contact was sent and when).
- `cyberimpact_get_member_consent`: Get member consent. A member's consent record: consent type, relation type, consent date, expiration and proof (for CASL compliance checks).
- `cyberimpact_list_bounced_members`: List bounced members. Members whose last mailing hard-bounced (invalid addresses to clean up), with the bounce date.
- `cyberimpact_list_unsubscribed_members`: List unsubscribed members. Members who unsubscribed, with the unsubscribe date. These contacts must not be mailed again.
- `cyberimpact_list_custom_fields`: List custom fields. The account's custom member fields (id, name, type text/date/integer/decimal). Member customFields are keyed by these ids.
- `cyberimpact_list_groups`: List groups. List the account's groups (mailing lists) with member and mailing counts, public/private and dynamic flags. Use the ids to target mailings and opt-ins.
- `cyberimpact_get_group`: Get group. One group by id with its member count, mailing count and flags.
- `cyberimpact_list_group_members`: List group members. The members of one group, with the same member filters as cyberimpact\_list\_members.
- `cyberimpact_list_mailings`: List mailings. List mailings by state: sent (default, archived ones excluded), scheduled (queued to go out) or archived. Each has id, subject, language, send/schedule date, recipient count and sender. Optionally only mailings sent to one group.
- `cyberimpact_get_mailing`: Get mailing. One mailing by id with its results: sent/delivered/stopped counts, views, clicks, delivery/click/view rates, per-link clicks, recipient groups, sender and body (HTML/text, cut at 20 000 characters).
- `cyberimpact_list_mailing_recipients`: List mailing recipients. Who received a mailing and what happened: kind = all, delivered, stopped, hard\_bounced, soft\_bounced, unsubscribed, opened or clicked. Optionally only recipients from one group.
- `cyberimpact_list_templates`: List templates. List the account's email templates (id, title, created/updated).
- `cyberimpact_get_template`: Get template. One template by id with its HTML and text body (cut at 20 000 characters).
- `cyberimpact_get_batch`: Get batch. Status of a bulk batch job (NEW, PROCESSING or COMPLETED) and its result. Set show\_error\_details to list the per-member errors.

### Changes data (7)

- `cyberimpact_add_member`: Add member. WRITE: add a contact as a subscribed member WITHOUT a confirmation email (implied consent) and put it in the given groups; the contact can then be mailed. Only use it for people who really gave their consent (CASL); to ask the person to confirm first use cyberimpact\_send\_optin. A member that already exists is rejected by the API. Throttled by Cyberimpact; for many contacts use the app's import.
- `cyberimpact_update_member`: Update member. WRITE: change only the given attributes of a member (other attributes stay as they are). The old values of the changed fields are overwritten and not recoverable through the API. Set new\_email to change the address.
- `cyberimpact_add_member_to_groups`: Add member to groups. WRITE: add an existing member to more groups (existing group memberships are kept). Being in a group makes the member a recipient of mailings sent to it. Returns the member's groups after the update.
- `cyberimpact_send_optin`: Send opt-in email. WRITE, SENDS AN EMAIL to the given address: an opt-in confirmation request. The person is added to the groups only after they confirm (the member is created if it does not exist). Use this instead of cyberimpact\_add\_member when you do not have the person's consent yet. Only call it after the user has approved sending to this address, and set confirm\_send to true. Throttled by Cyberimpact.
- `cyberimpact_create_group`: Create group. WRITE: create a new, empty group (mailing list). A public group can be offered on subscription forms; a private one is internal. Groups cannot be deleted through this server.
- `cyberimpact_create_template`: Create template. WRITE: create a new email template from HTML and/or text. It is only saved in the account; nothing is sent.
- `cyberimpact_create_mailing`: Schedule mailing. WRITE, SENDS EMAIL TO CUSTOMERS: create a mailing scheduled to be sent at send\_at to every member of the chosen groups. It goes out for real unless it is cancelled in the Cyberimpact app before send\_at. Only call it after the user has approved the subject, body, sender and groups, and set confirm\_send to true. mail\_from must be a validated sender address of the account. A mailing cannot be deleted through this server.

### Your UsefulAPI plan (4)

- `cyberimpact_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `cyberimpact_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Cyberimpact tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `cyberimpact_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Cyberimpact (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `cyberimpact_cancel_subscription`: Cancel the paid plan. Cancel every paid Cyberimpact subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run cyberimpact\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Cyberimpact in Claude or ChatGPT?

Compare the results of your recent mailings. Find hard-bounced and unsubscribed addresses. See your groups and who is in them. Check one member's groups, mailings and consent. Add or update members and their groups, or send opt-ins. Schedule a mailing to chosen groups. See [what you can do](https://usefulapi.io/cyberimpact/#uses) for the details.

### Is this an official Cyberimpact product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Cyberimpact. The server calls the Cyberimpact API with your own Cyberimpact access, so it sees only the data that your account can see.

### How do I connect Cyberimpact to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Cyberimpact by UsefulAPI** and the URL `https://cyberimpact.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Cyberimpact API token**. Then turn on **Cyberimpact by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http cyberimpact https://cyberimpact.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/cyberimpact/#connect).

### How do I connect Cyberimpact to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Cyberimpact by UsefulAPI** and the URL `https://cyberimpact.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Cyberimpact API token**. Then install **Cyberimpact by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Cyberimpact MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Cyberimpact API token**. See [Before you connect](https://usefulapi.io/cyberimpact/#setup) for where to find it.

### Do I put my Cyberimpact key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Cyberimpact API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Cyberimpact credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Cyberimpact API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Cyberimpact.

### Can the AI change my Cyberimpact data?

Yes, if you approve it. 7 of the 25 Cyberimpact tools can create or change data. The other 18 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`cyberimpact_usage_status` is free). They do not change the limits of the Cyberimpact API, which still apply. Each subscription covers this Cyberimpact server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `cyberimpact_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `cyberimpact_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `cyberimpact_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Cyberimpact tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `cyberimpact_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Cyberimpact MCP server page](https://usefulapi.io/cyberimpact/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
