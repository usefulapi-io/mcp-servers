# UpKeep MCP server

> Read UpKeep work orders, assets, parts and meters; create requests and work orders. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by UpKeep).

- Server URL: https://upkeep.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/upkeep/

## Connect UpKeep to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name UpKeep by UsefulAPI, URL https://upkeep.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=UpKeep%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fupkeep.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http upkeep https://upkeep.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install upkeep@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'UpKeep by UsefulAPI' https://upkeep.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add upkeep --url https://upkeep.usefulapi.io/mcp`, then `codex mcp login upkeep`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name UpKeep by UsefulAPI, URL https://upkeep.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name UpKeep by UsefulAPI, URL https://upkeep.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://upkeep.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **UpKeep API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

An UpKeep admin creates it under **Settings \> API Tokens \> Create token** (it starts with `uk_pat_` and is shown only once). The token acts with the role you choose for it, so pick the narrowest role that fits; changes it makes are attributed to the token's name. The UpKeep API is available on the Enterprise plan. Your token is used only to call the UpKeep API on your behalf; it is never shown to anyone.

## Example requests

- Which work orders are overdue and who are they assigned to?
- List the open high-priority work orders for the Boiler Room location.
- Which spare parts are below their minimum quantity?
- Create a work order to inspect the forklift, due Friday, assigned to Sam.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this UpKeep server only.

## Tools (33)

### Read only (22)

- `upkeep_get_account`: Check API token. Confirm the UpKeep API token is active: returns the company id, the token's name, when it was created and when it was last used.
- `upkeep_list_work_orders`: List work orders. List work orders (reactive and preventive), newest first, with status, priority, due date, asset, location, assignee, parts, time and cost. Filter by status, completion, priority, category, asset, location, assignee, title or date ranges.
- `upkeep_get_work_order`: Get work order. One work order by id with its checklist items, custom fields, time log, parts and files.
- `upkeep_list_assets`: List assets. List assets (equipment) with name, model, serial and barcode, location, status, downtime status, warranty and number of open work orders. Filter by name, serial number, barcode, location, status, category or assignee.
- `upkeep_get_asset`: Get asset. One asset by id with purchase and warranty details, custom fields and (optionally) assigned users, teams, vendors, parts, files and sub-assets.
- `upkeep_list_locations`: List locations. List locations (sites, buildings, rooms) with address, barcode, parent location and hierarchy level.
- `upkeep_get_location`: Get location. One location by id.
- `upkeep_list_parts`: List parts (inventory). List spare parts with quantity on hand, minimum quantity, cost, category, location and part number. Compare quantity with minimumQuantity to find parts to reorder.
- `upkeep_get_part`: Get part. One part by id with quantity, cost, location and custom fields.
- `upkeep_list_meters`: List meters. List meters (usage counters such as hours, mileage, temperature) with units, reading frequency and the asset or location they belong to.
- `upkeep_get_meter`: Get meter. One meter by id.
- `upkeep_list_meter_readings`: List meter readings. Readings recorded for one meter (value, date, who recorded it), newest first.
- `upkeep_list_requests`: List work requests. List work requests submitted by staff or through the request portal (before they become work orders), with status open/approved/rejected.
- `upkeep_get_request`: Get work request. One work request by id with its form fields and, once approved, the linked work order id.
- `upkeep_list_users`: List users. List UpKeep users (technicians, admins, requesters) with account type, job title, status and last login. Use the ids to assign work orders.
- `upkeep_get_user`: Get user. One user by id.
- `upkeep_list_teams`: List teams. List teams with name and description. Use the ids to assign work.
- `upkeep_list_vendors`: List vendors. List vendors (suppliers and contractors) with contact details.
- `upkeep_list_customers`: List customers. List customers (the parties whose assets or locations you maintain) with contact details.
- `upkeep_list_purchase_orders`: List purchase orders. List purchase orders with status (awaiting, approved, declined, fulfilled), vendor, dates, total cost and quantities.
- `upkeep_get_purchase_order`: Get purchase order. One purchase order by id with its parts, quantities, costs and shipping details.
- `upkeep_list_preventive_maintenance`: List preventive maintenance plans. List preventive maintenance (PM) templates, the recurring work that generates scheduled work orders, with their schedules. Filter by text, asset, location, assignee, team or priority. Pages are 1-based.

### Changes data (7)

- `upkeep_add_meter_reading`: Add meter reading. WRITE: record a new reading on a meter (for example engine hours or mileage). A reading cannot be removed with this server, and a meter notification can create a work order automatically when its condition is met.
- `upkeep_create_request`: Create work request. WRITE: submit a new work request for the maintenance team to approve (it appears in UpKeep's Requests list and may notify the approvers or the assignee). It is not a work order until approved. If the account has a request form configured, pass its field labels in `fields`.
- `upkeep_approve_request`: Approve work request. WRITE: approve a pending work request, which converts it into a work order (it may notify the assignee). Needs a token whose role may approve requests. Approving a request that is already approved or declined fails with HTTP 409.
- `upkeep_create_work_order`: Create work order. WRITE: create a new work order (it may notify the assignee and appears in UpKeep's work order board). Ids for asset, location and assignee come from the list tools.
- `upkeep_update_work_order`: Update work order. WRITE: change fields of an existing work order: status (open, onHold, inProgress, complete), title, description, priority, due date or assignee. Only the fields you pass change; completing a work order may trigger the account's integrations (for example Zapier). Archiving and deleting are not offered.
- `upkeep_add_work_order_message`: Add work order message. WRITE: post a message (comment) on a work order's activity thread; people following the work order may be notified.
- `upkeep_update_part_quantity`: Update part quantity. WRITE: set the quantity on hand (and optionally the minimum quantity that triggers a low-stock notification) of a part. This overwrites the stored number: read the part first and pass the new total, not the difference.

### Your UsefulAPI plan (4)

- `upkeep_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `upkeep_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the UpKeep tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `upkeep_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for UpKeep (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `upkeep_cancel_subscription`: Cancel the paid plan. Cancel every paid UpKeep subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run upkeep\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with UpKeep in Claude or ChatGPT?

Find overdue and high-priority work orders. Find low-stock parts and review purchase orders. Review an asset, its meters and readings. Check preventive maintenance templates and requests. Create work orders or submit and approve requests. Update a work order, a part or a meter. See [what you can do](https://usefulapi.io/upkeep/#uses) for the details.

### Is this an official UpKeep product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by UpKeep. The server calls the UpKeep API with your own UpKeep access, so it sees only the data that your account can see.

### How do I connect UpKeep to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **UpKeep by UsefulAPI** and the URL `https://upkeep.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **UpKeep API token**. Then turn on **UpKeep by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http upkeep https://upkeep.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/upkeep/#connect).

### How do I connect UpKeep to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **UpKeep by UsefulAPI** and the URL `https://upkeep.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **UpKeep API token**. Then install **UpKeep by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted UpKeep MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **UpKeep API token**. See [Before you connect](https://usefulapi.io/upkeep/#setup) for where to find it.

### Do I put my UpKeep key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **UpKeep API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my UpKeep credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the UpKeep API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in UpKeep.

### Can the AI change my UpKeep data?

Yes, if you approve it. 7 of the 29 UpKeep tools can create or change data. The other 22 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`upkeep_usage_status` is free). They do not change the limits of the UpKeep API, which still apply. Each subscription covers this UpKeep server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `upkeep_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `upkeep_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `upkeep_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a UpKeep tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `upkeep_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [UpKeep MCP server page](https://usefulapi.io/upkeep/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
