# Cobot MCP server

> Read memberships, invoices and bookings; check members in and book resources in Cobot. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Cobot).

- Server URL: https://cobot.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/cobot/

## Connect Cobot to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Cobot by UsefulAPI, URL https://cobot.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Cobot%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fcobot.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http cobot https://cobot.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install cobot@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Cobot by UsefulAPI' https://cobot.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add cobot --url https://cobot.usefulapi.io/mcp`, then `codex mcp login cobot`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Cobot by UsefulAPI, URL https://cobot.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Cobot by UsefulAPI, URL https://cobot.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://cobot.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you sign in with your Cobot account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

This server reads your space's memberships, contacts, invoices, resources, bookings, events, check-ins and help desk data, and it can check members in and out, book resources for a membership and open help desk issues when you ask it to. It can do only what your Cobot user is allowed to do. You can revoke access any time in Cobot.

## Example requests

- Which members checked in at our space today?
- Which meeting rooms are free tomorrow afternoon?
- List the unpaid invoices from last month.
- Open a help desk issue: the printer on the second floor is offline.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Cobot server only.

## Tools (33)

### Read only (25)

- `cobot_get_current_user`: Get current user. Get the signed-in Cobot user, and the spaces they administer or belong to. Use this first to find a space id.
- `cobot_get_space`: Get a space. Get one space by id.
- `cobot_get_space_subscription`: Get the space subscription. Get the space's Cobot subscription.
- `cobot_list_memberships`: List memberships. List the space's memberships in a date range (admins only).
- `cobot_search_memberships`: Search memberships. Search the space's current memberships by text (admins only), such as a name, company or email.
- `cobot_get_membership`: Get a membership. Get one membership by id. Admins of the space and the member themselves can read it.
- `cobot_list_membership_plans`: List membership plans. List the plan history of a space in a date range: each membership's plans while it was active.
- `cobot_list_teams`: List teams. List the teams of a space (admins only).
- `cobot_list_contacts`: List contacts. List the contacts of a space (admins only).
- `cobot_search_contacts`: Search contacts. Search the space's contacts by name, email, company or tag (admins only).
- `cobot_get_contact`: Get a contact. Get one contact by id (admins only).
- `cobot_list_invoices`: List invoices. List the space's invoices, filtered by member, date range, date field or paid status (admins only).
- `cobot_get_invoice`: Get an invoice. Get one invoice by id (admins only).
- `cobot_list_products`: List products. List the products a space sells for bookings or external bookings.
- `cobot_list_resources`: List resources. List the space's resources, filtered by usage.
- `cobot_get_resource_availability`: Get resource availability. Get when one resource is free in a time range.
- `cobot_list_bookings`: List bookings. List the bookings of a space in a time range (admins and members).
- `cobot_get_booking`: Get a booking. Get one booking by id.
- `cobot_list_events`: List events. List a space's events in a time range, published and/or draft (drafts are admins only).
- `cobot_get_event`: Get an event. Get one event by id.
- `cobot_list_event_attendances`: List event attendees. List who attends an event.
- `cobot_list_check_ins`: List check-ins for a membership. List one membership's check-ins that start in a time range.
- `cobot_list_current_check_ins`: List current check-ins. List the check-ins still valid for the membership that owns a check-in token (admins only).
- `cobot_list_booking_credits`: List booking credits. List one membership's booking credits.
- `cobot_list_drop_in_passes`: List drop-in passes. List the space's drop-in passes valid in a date range (admins only).

### Changes data (4)

- `cobot_check_in_membership`: Check a membership in. Check a member in at a space with their check-in token. Fails when the membership is paused or a rule blocks it.
- `cobot_check_out_membership`: Check a membership out. Check out a membership that is checked in at a space (admins only).
- `cobot_book_resource_as_member`: Book a resource for a membership. Book a resource for a membership. Creates a booking for the membership.
- `cobot_create_issue`: Create a help desk issue. Open a help desk issue in a space (for a fault or request). Members open it as themselves; admins open it as the admin.

### Your UsefulAPI plan (4)

- `cobot_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `cobot_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Cobot tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `cobot_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Cobot (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `cobot_cancel_subscription`: Cancel the paid plan. Cancel every paid Cobot subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run cobot\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Cobot in Claude or ChatGPT?

Find a member and review their check-ins. Find an available resource for a time slot. Book a resource for a membership. Check a member in or out. Review invoices for a date range. Open a help desk issue. See [what you can do](https://usefulapi.io/cobot/#uses) for the details.

### Is this an official Cobot product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Cobot. The server calls the Cobot API with your own Cobot access, so it sees only the data that your account can see.

### How do I connect Cobot to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Cobot by UsefulAPI** and the URL `https://cobot.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the **Cobot** login page: sign in and approve the access. Then turn on **Cobot by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http cobot https://cobot.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/cobot/#connect).

### How do I connect Cobot to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Cobot by UsefulAPI** and the URL `https://cobot.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the **Cobot** login page: sign in and approve the access. Then install **Cobot by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Cobot MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

A Cobot account. You sign in to Cobot and approve the access. You do not need an API key.

### Do I add an Authorization header to the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you sign in with your Cobot account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Cobot credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Cobot API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. You can revoke the access in Cobot at any time.

### Can the AI change my Cobot data?

Yes, if you approve it. 4 of the 29 Cobot tools can create or change data. The other 25 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`cobot_usage_status` is free). They do not change the limits of the Cobot API, which still apply. Each subscription covers this Cobot server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `cobot_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `cobot_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `cobot_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Cobot tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `cobot_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Cobot MCP server page](https://usefulapi.io/cobot/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
