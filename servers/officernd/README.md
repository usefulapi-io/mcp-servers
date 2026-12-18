# OfficeRnD MCP server

> Browse OfficeRnD members, bookings, memberships, invoices and tickets, with optional write access. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by OfficeRnD).

- Server URL: https://officernd.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/officernd/

## Connect OfficeRnD to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name OfficeRnD by UsefulAPI, URL https://officernd.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=OfficeRnD%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fofficernd.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http officernd https://officernd.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install officernd@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'OfficeRnD by UsefulAPI' https://officernd.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add officernd --url https://officernd.usefulapi.io/mcp`, then `codex mcp login officernd`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name OfficeRnD by UsefulAPI, URL https://officernd.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name OfficeRnD by UsefulAPI, URL https://officernd.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://officernd.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Organization slug**, **Client ID**, **Client secret** and **Scopes**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create an application in OfficeRnD → **Settings → Data & Extensibility → Developer Tools → Add application**, grant it the permissions you need, then click **View** to copy the client ID and client secret. The **organization slug** is under **Settings → My Account** (it's in the Admin Site / Members Portal URLs). Read + write needs the application to also have the create/update permissions for members, bookings, helpdesk tickets and ticket comments. Your credentials are used only to call the OfficeRnD API on your behalf and to derive a private account id; they are never shown to anyone.

## Example requests

- Which meeting rooms are booked tomorrow and by whom?
- Which members have an active membership, and on which plans?
- Show invoices that are still unpaid or pending.
- Who checked in at our coworking space this week, and when?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this OfficeRnD server only.

## Tools (28)

### Read only (16)

- `officernd_get_organization`: Get the organization. Fetch the OfficeRnD organization these credentials belong to — name, slug and region. A cheap way to confirm the setup works.
- `officernd_list_locations`: List locations. List the organization's locations (coworking spaces/buildings) with address, timezone and open/public flags. Location \_ids are needed by most other filters and by officernd\_create\_member.
- `officernd_list_members`: List members. List members (people) of the workspace, filterable by exact email or name, location, company, status and creation/modification date.
- `officernd_get_member`: Get one member. Fetch one member by \_id — contact details, company, location, status, billing details and custom properties.
- `officernd_list_companies`: List companies. List companies (teams/tenants renting space), filterable by exact name or \_id, location and status.
- `officernd_list_resources`: List resources. List bookable/assignable resources — meeting rooms, desks, hot desks, private offices — with capacity, price, rate, floor and amenities. Resource \_ids are needed by officernd\_create\_booking.
- `officernd_list_bookings`: List bookings. List bookings: one entry per one-off booking and one per recurring series (first instance only). Filter by member, company, location, resource, series start window and status. For every individual occurrence in a date window use officernd\_list\_booking\_occurrences.
- `officernd_list_booking_occurrences`: List booking occurrences. List every individual booking occurrence between two times — one-off bookings plus each expanded instance of recurring series. The right tool for calendars, room availability and utilisation. Without pagination the window may be at most 1 year.
- `officernd_get_booking`: Get one booking. Fetch one booking by \_id — resource, member/company, times, recurrence rule, fees, extras, visitors and status.
- `officernd_list_memberships`: List memberships. List memberships (recurring plans sold to members/companies) with plan, price, discount, start/end dates and calculated status.
- `officernd_list_contracts`: List contracts. List contracts (agreements for plans and resources) with totals, dates, notice period, status and lifecycle stage — e.g. find contracts up for renewal or serving notice.
- `officernd_list_checkins`: List check-ins. List member check-ins (who was on site, when, and via which booking or pass) — useful for occupancy and attendance.
- `officernd_list_payments`: List invoices and payments. List billing documents — invoices, credit notes, overpayments — with totals, paid/pending amounts, due dates and status. Filter by member, company, location, document type, status, number and issue/due date (e.g. overdue invoices).
- `officernd_list_tickets`: List helpdesk tickets. List helpdesk tickets (member requests/issues) with subject, message, status (open/new/pending/resolved), priority, severity and assignee.
- `officernd_list_ticket_options`: List ticket options. List the helpdesk ticket options — the configured types, priorities and severities (each with an \_id, category and label). Their \_ids are required by officernd\_create\_ticket.
- `officernd_list_plans`: List plans. List price plans (membership and one-off plans) with \_id, name, code, type, price, deposit, interval and locations. Use a plan \_id for officernd\_create\_membership or officernd\_create\_contract. Needs the Plans read permission (flex.billing.plans.read) on the application.

### Changes data (8)

- `officernd_create_member`: Create a member. WRITE. Add a new member (person) to a location, optionally attached to a company. Needs scope flex.community.members.create.
- `officernd_update_member`: Update a member. WRITE. Update a member's name, email, phone, start date, billing/contact flags, tags or custom properties. Only the fields you pass are changed; `tags` replaces the whole tag list. Needs scope flex.community.members.update.
- `officernd_create_booking`: Create a booking. WRITE. Book a resource (e.g. a meeting room) for a member and/or company. Unless is\_free or is\_tentative is set, the booking is charged per the resource's rate, and the member is notified unless is\_silent. Needs scope flex.space.bookings.create.
- `officernd_create_ticket`: Open a helpdesk ticket. WRITE. Open a helpdesk ticket on behalf of a member. type, priority and severity are ticket-option \_ids from officernd\_list\_ticket\_options. Needs scope flex.collaboration.tickets.create.
- `officernd_add_ticket_comment`: Comment on a ticket. WRITE. Post a comment on a helpdesk ticket. Public comments are visible to the member; comments attributed to members must be public. Needs scope flex.collaboration.ticketComments.create.
- `officernd_create_membership`: Create a membership. WRITE. Create a membership (a plan sold to a member or company) at a location; OfficeRnD bills it per the plan. Confirm plan, price and dates with the user first. For a plan switch: end the current membership with officernd\_update\_membership (end\_date = its last day), then create the new one starting the next day. Needs Memberships create on the application.
- `officernd_update_membership`: Change or end a membership. WRITE. Change a membership's price, start date or end date. Setting end\_date ends the membership after that day (it stays in the history). OfficeRnD cannot change a membership's plan: to switch plan, end this one and create a new membership on the new plan with officernd\_create\_membership. Confirm with the user first. Needs Memberships update on the application.
- `officernd_create_contract`: Create a contract. WRITE. Create an unsigned contract for a company and member with recurring plans, one-off plans and/or resources (the contract type, from Settings → Platform → Contracts, decides which are required). This tool does not sign, send or terminate contracts; do that in OfficeRnD. Confirm the items, prices and dates with the user first. Needs Contracts create on the application.

### Your UsefulAPI plan (4)

- `officernd_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `officernd_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the OfficeRnD tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `officernd_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for OfficeRnD (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `officernd_cancel_subscription`: Cancel the paid plan. Cancel every paid OfficeRnD subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run officernd\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with OfficeRnD in Claude or ChatGPT?

See which rooms are booked and by whom. Review memberships and contracts up for renewal. Find unpaid or overdue invoices. Check who was on site and when. Book a resource for a member. Read, open or comment on helpdesk tickets. See [what you can do](https://usefulapi.io/officernd/#uses) for the details.

### Is this an official OfficeRnD product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by OfficeRnD. The server calls the OfficeRnD API with your own OfficeRnD access, so it sees only the data that your account can see.

### How do I connect OfficeRnD to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **OfficeRnD by UsefulAPI** and the URL `https://officernd.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Organization slug**, **Client ID**, **Client secret** and **Scopes**. Then turn on **OfficeRnD by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http officernd https://officernd.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/officernd/#connect).

### How do I connect OfficeRnD to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **OfficeRnD by UsefulAPI** and the URL `https://officernd.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Organization slug**, **Client ID**, **Client secret** and **Scopes**. Then install **OfficeRnD by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted OfficeRnD MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Organization slug**, **Client ID**, **Client secret** and **Scopes**. See [Before you connect](https://usefulapi.io/officernd/#setup) for where to find them.

### Do I put my OfficeRnD key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Organization slug**, **Client ID**, **Client secret** and **Scopes**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my OfficeRnD credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the OfficeRnD API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in OfficeRnD.

### Can the AI change my OfficeRnD data?

Yes, if you approve it. 8 of the 24 OfficeRnD tools can create or change data. The other 16 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`officernd_usage_status` is free). They do not change the limits of the OfficeRnD API, which still apply. Each subscription covers this OfficeRnD server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `officernd_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `officernd_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `officernd_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a OfficeRnD tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `officernd_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [OfficeRnD MCP server page](https://usefulapi.io/officernd/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
