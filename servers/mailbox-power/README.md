# Mailbox Power MCP server

> Read contacts, groups and automations; manage contacts and groups in Mailbox Power. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Mailbox Power).

- Server URL: https://mailbox-power.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/mailbox-power/

## Connect Mailbox Power to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Mailbox Power by UsefulAPI, URL https://mailbox-power.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Mailbox%20Power%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fmailbox-power.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http mailbox-power https://mailbox-power.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install mailbox-power@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Mailbox Power by UsefulAPI' https://mailbox-power.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add mailbox-power --url https://mailbox-power.usefulapi.io/mcp`, then `codex mcp login mailbox-power`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Mailbox Power by UsefulAPI, URL https://mailbox-power.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Mailbox Power by UsefulAPI, URL https://mailbox-power.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://mailbox-power.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Mailbox Power API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in the Mailbox Power app: **Integrations → API Key**. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- List my automations and tell me which one sends a thank-you card.
- Add Jane Doe to my new-client group with her birthday in March.
- Who is in my Clients group, and how many contacts are there?
- Enroll contact 12345 in my birthday automation.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Mailbox Power server only.

## Tools (17)

### Read only (4)

- `mailboxpower_list_contacts`: List contacts. List the contacts in the account with name, address, birthday and group ids. The vendor returns every contact in one response; this tool returns at most `limit` of them and reports the total.
- `mailboxpower_list_groups`: List contact groups. List the contact groups with their id, name, contact count and the public sign-up link. Good first call to get group ids.
- `mailboxpower_list_group_contacts`: List contacts in a group. List the contacts in one contact group. The vendor documents groupId in a request body on a GET; this tool sends it as a query parameter, which is not verified against a live key.
- `mailboxpower_list_automations`: List automations. List the automations built in the account (welcome, thank-you, birthday, drip, and others) with id, type, status and name. Use the id with mailboxpower\_enroll\_contact\_in\_automation.

### Changes data (9)

- `mailboxpower_create_contact`: Create contact. Create a contact in the account, optionally in a group. Check mailboxpower\_list\_contacts first to avoid duplicates; set forcenew to create the contact even when a match exists.
- `mailboxpower_update_contact`: Update contact. Update a contact by id. Send every field you want to keep: the vendor may clear fields you omit (not verified against a live key).
- `mailboxpower_delete_contact`: Delete contact. Delete a contact by id. The contact is removed from the account.
- `mailboxpower_create_group`: Create contact group. Create a contact group with a name and an optional message for its public sign-up page. Mailbox Power API: POST /api/v3/groups (JSON).
- `mailboxpower_rename_group`: Rename contact group. Rename a contact group, and optionally replace its sign-up page message. Omit linkmessage to leave it unchanged if the vendor allows (not verified).
- `mailboxpower_delete_group`: Delete contact group. Delete a contact group. The vendor unlinks its contacts but keeps them in the account.
- `mailboxpower_add_contact_to_group`: Add contact to group. Add one contact to one contact group.
- `mailboxpower_remove_contact_from_group`: Remove contact from group. Remove one contact from one contact group. The contact stays in the account.
- `mailboxpower_enroll_contact_in_automation`: Enroll contact in automation. Enroll one contact in one automation. The automation then sends its mail (physical cards and products) to the contact, and the account pays for it. Confirm with the user before calling.

### Your UsefulAPI plan (4)

- `mailboxpower_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `mailboxpower_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Mailbox Power tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `mailboxpower_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Mailbox Power (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `mailboxpower_cancel_subscription`: Cancel the paid plan. Cancel every paid Mailbox Power subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run mailboxpower\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Mailbox Power in Claude or ChatGPT?

Review contact groups and their members. Look up contacts with addresses and birthdays. Review the automations in the account. Add a new client to a group. Update a contact's details. Enroll a contact in an automation. See [what you can do](https://usefulapi.io/mailbox-power/#uses) for the details.

### Is this an official Mailbox Power product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Mailbox Power. The server calls the Mailbox Power API with your own Mailbox Power access, so it sees only the data that your account can see.

### How do I connect Mailbox Power to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Mailbox Power by UsefulAPI** and the URL `https://mailbox-power.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Mailbox Power API key**. Then turn on **Mailbox Power by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http mailbox-power https://mailbox-power.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/mailbox-power/#connect).

### How do I connect Mailbox Power to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Mailbox Power by UsefulAPI** and the URL `https://mailbox-power.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Mailbox Power API key**. Then install **Mailbox Power by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Mailbox Power MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Mailbox Power API key**. See [Before you connect](https://usefulapi.io/mailbox-power/#setup) for where to find it.

### Do I put my Mailbox Power key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Mailbox Power API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Mailbox Power credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Mailbox Power API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Mailbox Power.

### Can the AI change my Mailbox Power data?

Yes, if you approve it. 9 of the 13 Mailbox Power tools can create or change data. The other 4 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`mailboxpower_usage_status` is free). They do not change the limits of the Mailbox Power API, which still apply. Each subscription covers this Mailbox Power server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `mailboxpower_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `mailboxpower_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `mailboxpower_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Mailbox Power tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `mailboxpower_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Mailbox Power MCP server page](https://usefulapi.io/mailbox-power/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
