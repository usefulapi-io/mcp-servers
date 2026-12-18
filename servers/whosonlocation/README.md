# WhosOnLocation MCP server

> Read staff, visitor and contractor sign-ins; pre-register or cancel visits in WhosOnLocation. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by WhosOnLocation).

- Server URL: https://whosonlocation.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/whosonlocation/

## Connect WhosOnLocation to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name WhosOnLocation by UsefulAPI, URL https://whosonlocation.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=WhosOnLocation%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fwhosonlocation.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http whosonlocation https://whosonlocation.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install whosonlocation@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'WhosOnLocation by UsefulAPI' https://whosonlocation.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add whosonlocation --url https://whosonlocation.usefulapi.io/mcp`, then `codex mcp login whosonlocation`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name WhosOnLocation by UsefulAPI, URL https://whosonlocation.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name WhosOnLocation by UsefulAPI, URL https://whosonlocation.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://whosonlocation.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **WhosOnLocation API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in OnLocation under **Tools → Account → API** (Account Owner or IT Support role; you accept the vendor's Application Developer and API Agreement there). You can restrict the key to areas such as visitors or staff. Your key is used only to call the OnLocation API on your behalf; it is never shown to anyone.

## Example requests

- Who is on site right now at the Auckland office?
- List today's visitor sign-ins and who they came to see.
- Which contractors signed in this week?
- Pre-register Jane Smith from ACME to visit Tom on Friday at 2pm.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this WhosOnLocation server only.

## Tools (26)

### Read only (20)

- `whosonlocation_list_locations`: List locations. List the account's locations (sites/buildings): id, name, address, timezone, country, current staff count and access points (lacps). Use the ids to filter visitors and staff.
- `whosonlocation_get_location`: Get location. One location by id.
- `whosonlocation_list_departments`: List departments. List departments with the locations they belong to.
- `whosonlocation_list_zones`: List zones. List zones within locations: name, location, zone group, status, maximum occupancy and spaces. Filter with q (for example q=spaces\>5).
- `whosonlocation_list_employees`: List employees. List employees (staff) with on-site status, current location, department, roles and contact details. Access card/token numbers are never returned. Filter with q (for example q=name%jo or q=location\_id:100).
- `whosonlocation_get_employee`: Get employee. One employee by id (access card/token numbers are removed).
- `whosonlocation_list_employee_role_types`: List employee role types. List employee role types and the locations they apply to. Use q=location\_id:N for one location.
- `whosonlocation_list_employee_movements`: List employee sign-ins and sign-outs. List employee movements: signed\_in / signed\_out times, mode (kiosk, mobile...), location, zone and remote flag. Filter with q (for example q=staff\_id:1234 or q=location\_id:100). Newest last by default; use order=-id for newest first.
- `whosonlocation_list_visitor_events`: List visitor sign-ins. List visitor sign-in/sign-out events: visitor name, company (from), host (visiting\_staff\_name), location, signed\_in / signed\_out, whether still onsite, purpose, pass and ID-verification result. Contains visitor personal data. Filter with q (for example q=location\_id:100).
- `whosonlocation_get_visitor_event`: Get visitor event. One visitor sign-in event by id.
- `whosonlocation_list_preregistered_visitors`: List pre-registered visitors. List expected visitors (pre-registrations): event window, host, location and the visitors on each. Filter with q (for example q=location\_id:100).
- `whosonlocation_get_preregistered_visitor`: Get pre-registration. One pre-registration (expected visit) by id.
- `whosonlocation_list_saved_visitors`: List saved visitors. List saved (frequent) visitors with name, email, company, phone, host and groups. Contains visitor personal data.
- `whosonlocation_list_visitor_groups`: List visitor groups. List visitor groups with their owner (staff\_id) and members. Filter with q (for example q=staff\_id:100).
- `whosonlocation_list_contractors`: List contractors. List contractor members: name, organisation(s), roles, locations, validity dates, on-site status and contact details. Access card/token numbers are never returned. Filter with q (for example q=status:active).
- `whosonlocation_get_contractor`: Get contractor. One contractor member by id (access card/token numbers are removed).
- `whosonlocation_list_contractor_movements`: List contractor sign-ins and sign-outs. List contractor movements: signed\_in / signed\_out times, organisation, location, zone, host and purpose. Filter with q (for example q=sp\_member\_id:123456).
- `whosonlocation_list_contractor_organizations`: List contractor organizations. List contractor organisations (companies).
- `whosonlocation_list_notifications`: List notifications. List notifications sent about visitors/staff (SMS, email...): method, type, recipient, location and delivery status. Filter with q (for example q=method:sms,location\_id:7).
- `whosonlocation_list_certifications`: List certifications. List certifications (licences/qualifications that staff or contractors hold).

### Changes data (2)

- `whosonlocation_create_preregistered_visitor`: Pre-register visitors. WRITE: pre-register one or more expected visitors for a visit at a location, with a host and a time window. Visitors may get a notification from OnLocation.
- `whosonlocation_delete_preregistered_visitor`: Delete pre-registration. WRITE: delete (cancel) a pre-registered visit by id. This cannot be undone.

### Your UsefulAPI plan (4)

- `whosonlocation_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `whosonlocation_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the WhosOnLocation tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `whosonlocation_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for WhosOnLocation (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `whosonlocation_cancel_subscription`: Cancel the paid plan. Cancel every paid WhosOnLocation subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run whosonlocation\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with WhosOnLocation in Claude or ChatGPT?

See who is on site right now. Review visitor sign-ins for a day. Check contractor sign-ins for a week. Pre-register a visitor for a visit. Cancel an expected visit. See [what you can do](https://usefulapi.io/whosonlocation/#uses) for the details.

### Is this an official WhosOnLocation product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by WhosOnLocation. The server calls the WhosOnLocation API with your own WhosOnLocation access, so it sees only the data that your account can see.

### How do I connect WhosOnLocation to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **WhosOnLocation by UsefulAPI** and the URL `https://whosonlocation.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **WhosOnLocation API key**. Then turn on **WhosOnLocation by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http whosonlocation https://whosonlocation.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/whosonlocation/#connect).

### How do I connect WhosOnLocation to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **WhosOnLocation by UsefulAPI** and the URL `https://whosonlocation.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **WhosOnLocation API key**. Then install **WhosOnLocation by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted WhosOnLocation MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **WhosOnLocation API key**. See [Before you connect](https://usefulapi.io/whosonlocation/#setup) for where to find it.

### Do I put my WhosOnLocation key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **WhosOnLocation API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my WhosOnLocation credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the WhosOnLocation API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in WhosOnLocation.

### Can the AI change my WhosOnLocation data?

Yes, if you approve it. 2 of the 22 WhosOnLocation tools can create or change data. The other 20 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`whosonlocation_usage_status` is free). They do not change the limits of the WhosOnLocation API, which still apply. Each subscription covers this WhosOnLocation server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `whosonlocation_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `whosonlocation_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `whosonlocation_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a WhosOnLocation tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `whosonlocation_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [WhosOnLocation MCP server page](https://usefulapi.io/whosonlocation/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
