# Fleetio MCP server

> Read Fleetio vehicles, work orders, service, issues, inspections, fuel, parts; log issues, meters. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Fleetio).

- Server URL: https://fleetio.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/fleetio/

## Connect Fleetio to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Fleetio by UsefulAPI, URL https://fleetio.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Fleetio%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ffleetio.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http fleetio https://fleetio.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install fleetio@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Fleetio by UsefulAPI' https://fleetio.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add fleetio --url https://fleetio.usefulapi.io/mcp`, then `codex mcp login fleetio`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Fleetio by UsefulAPI, URL https://fleetio.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Fleetio by UsefulAPI, URL https://fleetio.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://fleetio.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Fleetio API key** and **Fleetio Account-Token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create a key at [secure.fleetio.com/api_keys](https://secure.fleetio.com/api_keys) (Account menu → **Manage API Keys**); the Account-Token is shown at the bottom of that page. API access needs the **Professional or Premium** plan. The key acts with the permissions of the user who created it, so a dedicated user is a good idea. Your credentials are used only to call the Fleetio API on your behalf; they are never shown to anyone.

## Example requests

- Which of our vehicles have open work orders right now, and which shop has each one?
- List service reminders marked due soon for our delivery vans.
- How much did we spend on fuel last month across all vehicles?
- Log an issue for the van named Van 12: the left brake light is out.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per account, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per account, 100,000 tool calls / month
- Max: $95/mo · $950/yr per account, 1,000,000 tool calls / month

Each paid plan covers this Fleetio server only.

## Tools (48)

### Read only (41)

- `fleetio_list_accounts`: List accounts. The Fleetio account(s) this API key belongs to: id, name, address, plan, units and the key's user type. The Account-Token and permission flags are never returned.
- `fleetio_list_vehicles`: List vehicles. List vehicles (not archived) with status, type, group, meter readings, VIN and license plate. Filter by name, VIN, plate, group, status or type; ids for the filters come from the lookup tools (fleetio\_list\_vehicle\_statuses, fleetio\_list\_vehicle\_types, fleetio\_list\_groups). GET /vehicles. Returns one page (keyset paging: pass next\_cursor as start\_cursor).
- `fleetio_list_vehicle_meter_entries`: List a vehicle's meter entries. List the odometer / engine-hour meter readings of ONE vehicle, newest first by default. GET /vehicles/{id}/meter\_entries. Returns one page (keyset paging: pass next\_cursor as start\_cursor).
- `fleetio_list_meter_entries`: List meter entries. List meter readings across the account. Filter by vehicle and by date. GET /meter\_entries. Returns one page (keyset paging: pass next\_cursor as start\_cursor).
- `fleetio_list_vehicle_assignments`: List vehicle assignments. List which driver (contact) was assigned to which vehicle and when; filter by vehicle or contact. GET /vehicle\_assignments. Returns one page (keyset paging: pass next\_cursor as start\_cursor).
- `fleetio_list_equipment`: List equipment. List equipment (non-vehicle assets such as trailers and tools). GET /equipment. Returns one page (keyset paging: pass next\_cursor as start\_cursor).
- `fleetio_list_work_orders`: List work orders. List work orders (shop jobs) with status, vehicle, vendor and technician. Filter by vehicle, vendor, technician, number or status name (for example Open). A finished work order produces a service entry. GET /work\_orders. Returns one page (keyset paging: pass next\_cursor as start\_cursor).
- `fleetio_list_service_entries`: List service entries. List service entries (completed maintenance records) with vehicle, vendor, dates and notes. Filter by reference or completion date. GET /service\_entries. Returns one page (keyset paging: pass next\_cursor as start\_cursor).
- `fleetio_list_vehicle_service_entries`: List a vehicle's service entries. List the service entries of ONE vehicle. GET /vehicles/{id}/service\_entries. Returns one page (keyset paging: pass next\_cursor as start\_cursor).
- `fleetio_list_service_reminders`: List service reminders. List preventive-maintenance service reminders with next-due dates and meter values. Filter by status (ok, due\_soon, overdue, snoozed), vehicle or service task. GET /service\_reminders. Returns one page (keyset paging: pass next\_cursor as start\_cursor).
- `fleetio_list_issues`: List issues. List issues (defects and problems reported against vehicles and equipment) with state, priority, assignees and due date. Filter by state, vehicle, equipment or reporter. GET /issues. Returns one page (keyset paging: pass next\_cursor as start\_cursor).
- `fleetio_list_faults`: List faults. List diagnostic trouble codes (faults) reported by telematics devices, with vehicle, code and last occurrence. GET /faults. Returns one page (keyset paging: pass next\_cursor as start\_cursor).
- `fleetio_list_inspection_forms`: List inspection forms. List the inspection form templates (for example a daily DVIR) defined in the account. GET /inspection\_forms. Returns one page (keyset paging: pass next\_cursor as start\_cursor).
- `fleetio_list_submitted_inspections`: List submitted inspections. List submitted inspections (filled-in forms) with the vehicle, the driver, the number of failed items and the submit time. GET /submitted\_inspection\_forms. Returns one page (keyset paging: pass next\_cursor as start\_cursor).
- `fleetio_list_fuel_entries`: List fuel entries. List fuel purchases/fill-ups with vehicle, volume, price, total cost and efficiency. Filter by vehicle, vendor or date. Fuel-card data is never returned. GET /fuel\_entries. Returns one page (keyset paging: pass next\_cursor as start\_cursor).
- `fleetio_list_parts`: List parts. List parts (inventory catalog) with part number, manufacturer number, category and unit cost. Filter by part number, manufacturer part number or UPC. GET /parts. Returns one page (keyset paging: pass next\_cursor as start\_cursor).
- `fleetio_list_part_stock`: List part stock by location. List on-hand inventory of parts per part location (quantity by location). Filter by part or part location. GET /part\_location\_details. Returns one page (keyset paging: pass next\_cursor as start\_cursor).
- `fleetio_list_contacts`: List contacts. List contacts (drivers, technicians, employees) with name, email, phones, job title and group. Birth dates and driver-licence data are never returned. Filter by email, last name or group. GET /contacts. Returns one page (keyset paging: pass next\_cursor as start\_cursor).
- `fleetio_list_vendors`: List vendors. List vendors (repair shops, fuel stations, parts suppliers) with address and contact details. GET /vendors. Returns one page (keyset paging: pass next\_cursor as start\_cursor).
- `fleetio_list_vehicle_renewal_reminders`: List vehicle renewal reminders. List vehicle renewal reminders (registration, insurance, inspections due) with next-due dates. Filter by vehicle or status. GET /vehicle\_renewal\_reminders. Returns one page (keyset paging: pass next\_cursor as start\_cursor).
- `fleetio_list_comments`: List comments. List comments left on records. Filter by the record: commentable\_type (Issue, WorkOrder, ServiceEntry, Vehicle, ...) + commentable\_id. GET /comments. Returns one page (keyset paging: pass next\_cursor as start\_cursor).
- `fleetio_list_vehicle_statuses`: List vehicle statuses. Lookup: the vehicle statuses (Active, In Shop, Out of Service, ...) and their ids for filtering vehicles. GET /vehicle\_statuses. Returns one page (keyset paging: pass next\_cursor as start\_cursor).
- `fleetio_list_vehicle_types`: List vehicle types. Lookup: the vehicle types (Car, Truck, Van, ...) and their ids. GET /vehicle\_types. Returns one page (keyset paging: pass next\_cursor as start\_cursor).
- `fleetio_list_work_order_statuses`: List work order statuses. Lookup: the work order statuses (Open, In Progress, Completed, ...). GET /work\_order\_statuses. Returns one page (keyset paging: pass next\_cursor as start\_cursor).
- `fleetio_list_issue_priorities`: List issue priorities. Lookup: the issue priorities and their ids (needed to create an issue with a priority). GET /issue\_priorities. Returns one page (keyset paging: pass next\_cursor as start\_cursor).
- `fleetio_list_groups`: List groups. Lookup: the groups (locations/departments) and their ids. GET /groups. Returns one page (keyset paging: pass next\_cursor as start\_cursor).
- `fleetio_list_labels`: List labels. Lookup: the labels (tags) used on vehicles, issues, work orders and service entries. GET /labels. Returns one page (keyset paging: pass next\_cursor as start\_cursor).
- `fleetio_list_service_tasks`: List service tasks. Lookup: the service tasks (Oil Change, Tire Rotation, ...) and their ids. GET /service\_tasks. Returns one page (keyset paging: pass next\_cursor as start\_cursor).
- `fleetio_list_places`: List places. List places (geofences/locations) with address, coordinates and radius. GET /places. Returns one page (keyset paging: pass next\_cursor as start\_cursor).
- `fleetio_get_vehicle`: Get vehicle. One vehicle with full detail: status, type, group, meters, VIN, make/model/year, license plate, dates.
- `fleetio_get_equipment`: Get equipment. One equipment record with full detail.
- `fleetio_get_work_order`: Get work order. One work order with full detail (status, vendor, technician, dates, totals).
- `fleetio_get_service_entry`: Get service entry. One service entry with full detail (vehicle, vendor, notes, meter readings, totals).
- `fleetio_get_part`: Get part. One part with full detail (number, manufacturer, category, costs).
- `fleetio_get_contact`: Get contact. One contact (driver/technician/employee). Birth date and driver-licence data are never returned.
- `fleetio_get_vendor`: Get vendor. One vendor with full detail.
- `fleetio_get_submitted_inspection`: Get submitted inspection. One submitted inspection with every item's result (pass/fail/remarks), the vehicle, driver and any resulting work order.
- `fleetio_get_inspection_form`: Get inspection form. One inspection form template with its items.
- `fleetio_get_issue`: Get issue. One issue with full detail (state, priority, asset, reporter, due date, resolution). Optionally include comments, labels, the asset, custom fields, documents or images.
- `fleetio_list_work_order_line_items`: List work order line items. The line items (labor, parts, fees) of ONE work order.
- `fleetio_list_service_entry_line_items`: List service entry line items. The line items (tasks, parts, labor) of ONE service entry.

### Changes data (3)

- `fleetio_create_issue`: Create issue. WRITE: create a new issue (a reported defect) on a vehicle or equipment. Fleetio may notify the people who watch or are assigned to it. Needs the asset id (fleetio\_list\_vehicles) and a summary; the report time defaults to now. Does not close, resolve or delete anything.
- `fleetio_create_meter_entry`: Add meter entry. WRITE: record an odometer / engine-hour meter reading for a vehicle (primary meter, or the secondary meter with secondary=true). Fleetio rejects a value that breaks the sequence (a reading must not be lower than an earlier one by date); it cannot be deleted from here. The date defaults to now. A new reading can make service reminders due or overdue, and Fleetio may notify their watchers.
- `fleetio_add_comment`: Add comment. WRITE: add a comment to an issue, work order, service entry, service reminder, vehicle or part. Fleetio notifies the watchers of that record (and anyone @mentioned in the text). Comments added here cannot be edited or deleted by this server.

### Your UsefulAPI plan (4)

- `fleetio_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `fleetio_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Fleetio tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `fleetio_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Fleetio (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `fleetio_cancel_subscription`: Cancel the paid plan. Cancel every paid Fleetio subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run fleetio\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Fleetio in Claude or ChatGPT?

Find vehicles with open work orders. Check service reminders that are due. Sum up fuel spending. Review the service history of a vehicle. Look at issues, faults and failed inspections. Log an issue or meter reading, or add a comment. See [what you can do](https://usefulapi.io/fleetio/#uses) for the details.

### Is this an official Fleetio product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Fleetio. The server calls the Fleetio API with your own Fleetio access, so it sees only the data that your account can see.

### How do I connect Fleetio to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Fleetio by UsefulAPI** and the URL `https://fleetio.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Fleetio API key** and **Fleetio Account-Token**. Then turn on **Fleetio by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http fleetio https://fleetio.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/fleetio/#connect).

### How do I connect Fleetio to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Fleetio by UsefulAPI** and the URL `https://fleetio.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Fleetio API key** and **Fleetio Account-Token**. Then install **Fleetio by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Fleetio MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Fleetio API key** and **Fleetio Account-Token**. See [Before you connect](https://usefulapi.io/fleetio/#setup) for where to find them.

### Do I put my Fleetio key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Fleetio API key** and **Fleetio Account-Token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Fleetio credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Fleetio API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Fleetio.

### Can the AI change my Fleetio data?

Yes, if you approve it. 3 of the 44 Fleetio tools can create or change data. The other 41 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`fleetio_usage_status` is free). They do not change the limits of the Fleetio API, which still apply. Each subscription covers this Fleetio server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `fleetio_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `fleetio_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `fleetio_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Fleetio tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `fleetio_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Fleetio MCP server page](https://usefulapi.io/fleetio/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
