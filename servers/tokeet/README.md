# Tokeet MCP server

> Read Tokeet rentals, rates, guests, tasks and expenses; add guests, notes and tasks. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Tokeet).

- Server URL: https://tokeet.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/tokeet/

## Connect Tokeet to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Tokeet by UsefulAPI, URL https://tokeet.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Tokeet%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ftokeet.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http tokeet https://tokeet.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install tokeet@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Tokeet by UsefulAPI' https://tokeet.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add tokeet --url https://tokeet.usefulapi.io/mcp`, then `codex mcp login tokeet`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Tokeet by UsefulAPI, URL https://tokeet.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Tokeet by UsefulAPI, URL https://tokeet.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://tokeet.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Tokeet API key** and **Tokeet account id**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In Tokeet open **Settings → Account Info**. The API key (click **Generate Key** if there is none; a new key disables the old one) and the account id are shown at the top of the first table. They are used only to call the Tokeet API on your behalf; they are never shown to anyone.

## Example requests

- Which of my rentals are free next weekend?
- Show my open tasks, like cleanings and check-ins, and who they are assigned to.
- Show my recorded expenses with their amounts and rental names.
- Add a note to guest Jane Smith saying she prefers a late check-in.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per account, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per account, 100,000 tool calls / month
- Max: $95/mo · $950/yr per account, 1,000,000 tool calls / month

Each paid plan covers this Tokeet server only.

## Tools (28)

### Read only (18)

- `tokeet_get_current_user`: Get current user. The Tokeet user the API key belongs to (name, email, role). Login data is never returned.
- `tokeet_list_users`: List users. List the team members (users) of the Tokeet account.
- `tokeet_get_user`: Get user. One team member by id.
- `tokeet_list_rentals`: List rentals. List the rental properties in the account, sorted by name.
- `tokeet_get_rental`: Get rental. One rental property by id (its pkey from tokeet\_list\_rentals).
- `tokeet_list_rentals_by_owner`: List rentals by owner. List the rentals assigned to one owner. GET /rental/owner/{owner\_pkey} (Tokeet documents no paging for it: all of the owner's rentals come back).
- `tokeet_get_rental_availability`: Get rental availability. The open and blocked dates of one rental over the next two years.
- `tokeet_list_rates`: List rental rates. All standard, dynamic and promotional rates of one rental. Read-only: rates cannot be changed with this server.
- `tokeet_list_guests`: List guests. List guests (personal data: name, emails, phones, address, notes, interactions), one page at a time. Filter by partial name, booking source/channel, and whether they have bookings.
- `tokeet_get_guest`: Get guest. One guest by id: contact details, notes, interactions and preferences.
- `tokeet_get_guest_by_email`: Get guest by email. The guest whose primary email is exactly this address.
- `tokeet_list_tasks`: List tasks. List the tasks (to-dos, e.g. cleanings and check-ins) in the account, sorted by task name.
- `tokeet_get_task`: Get task. One task by id.
- `tokeet_list_expenses`: List expenses. List the expenses recorded in the account (date, rental, category, amount, paid/unpaid status), by creation date. Read-only.
- `tokeet_get_expense`: Get expense. One expense by id.
- `tokeet_list_templates`: List message templates. List the message/email templates in the account, optionally of one type.
- `tokeet_get_template`: Get message template. One message template by id.
- `tokeet_list_triggers`: List automation triggers. List the automation triggers (event, rental, template, delay) in the account. Read-only: triggers cannot be changed with this server.

### Changes data (6)

- `tokeet_create_guest`: Create guest. WRITE: create a guest record (name and email required, the rest optional). Nothing is sent to the guest. Tokeet cannot recover deleted data and this server cannot delete guests.
- `tokeet_update_guest`: Update guest. WRITE: change fields of a guest (name, address, birthday, spouse, kids, drink, hobby, sport). Only the fields you pass are sent, and each one OVERWRITES the stored value (an address object replaces the whole address). Emails and phones have their own endpoints and are not changed here.
- `tokeet_add_guest_note`: Add guest note. WRITE: add an internal note to a guest record (not visible to or sent to the guest).
- `tokeet_record_guest_interaction`: Record guest interaction. WRITE: log an interaction you had with a guest (phone call, meeting or comment) in the guest's history. Nothing is sent to the guest. `date` is an epoch timestamp: use the same unit as the dates you see on existing interactions from tokeet\_get\_guest.
- `tokeet_create_task`: Create task. WRITE: create a task (to-do) in the account, optionally linked to an inquiry and assigned to a user. `due` is an epoch timestamp: use the same unit as the `due` of existing tasks from tokeet\_list\_tasks. No message is sent to anyone by this call.
- `tokeet_update_task`: Update task. WRITE: change a task: rename, move to another list, reschedule, edit notes, reassign, or mark it completed (status 2) or active (1). Only the fields you pass are sent and each OVERWRITES the stored value.

### Your UsefulAPI plan (4)

- `tokeet_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `tokeet_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Tokeet tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `tokeet_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Tokeet (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `tokeet_cancel_subscription`: Cancel the paid plan. Cancel every paid Tokeet subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run tokeet\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Tokeet in Claude or ChatGPT?

Check which rentals are available on which dates. Review the rates of a rental. Look up a guest by email or name. Review, create or update tasks. Review expenses by rental and category. Add a guest, a note or a logged interaction. See [what you can do](https://usefulapi.io/tokeet/#uses) for the details.

### Is this an official Tokeet product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Tokeet. The server calls the Tokeet API with your own Tokeet access, so it sees only the data that your account can see.

### How do I connect Tokeet to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Tokeet by UsefulAPI** and the URL `https://tokeet.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Tokeet API key** and **Tokeet account id**. Then turn on **Tokeet by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http tokeet https://tokeet.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/tokeet/#connect).

### How do I connect Tokeet to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Tokeet by UsefulAPI** and the URL `https://tokeet.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Tokeet API key** and **Tokeet account id**. Then install **Tokeet by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Tokeet MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Tokeet API key** and **Tokeet account id**. See [Before you connect](https://usefulapi.io/tokeet/#setup) for where to find them.

### Do I put my Tokeet key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Tokeet API key** and **Tokeet account id**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Tokeet credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Tokeet API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Tokeet.

### Can the AI change my Tokeet data?

Yes, if you approve it. 6 of the 24 Tokeet tools can create or change data. The other 18 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`tokeet_usage_status` is free). They do not change the limits of the Tokeet API, which still apply. Each subscription covers this Tokeet server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `tokeet_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `tokeet_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `tokeet_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Tokeet tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `tokeet_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Tokeet MCP server page](https://usefulapi.io/tokeet/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
