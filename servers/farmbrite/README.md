# Farmbrite MCP server

> Read Farmbrite livestock, crops, tasks, inventory and orders; log records and tasks. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Farmbrite).

- Server URL: https://farmbrite.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/farmbrite/

## Connect Farmbrite to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Farmbrite by UsefulAPI, URL https://farmbrite.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Farmbrite%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ffarmbrite.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http farmbrite https://farmbrite.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install farmbrite@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Farmbrite by UsefulAPI' https://farmbrite.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add farmbrite --url https://farmbrite.usefulapi.io/mcp`, then `codex mcp login farmbrite`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Farmbrite by UsefulAPI, URL https://farmbrite.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Farmbrite by UsefulAPI, URL https://farmbrite.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://farmbrite.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Farmbrite API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Farmbrite under your **user profile → API Key** (Farmbrite enables API access on request: see developers.farmbrite.com). The key acts with that user's permissions, so Farmbrite recommends a separate user for integrations. Your key is used only to call the Farmbrite API on your behalf; it is never shown to anyone.

## Example requests

- Which animals are currently sick or quarantined, and what treatments have they had?
- List my open tasks due this week and mark the fence repair as done.
- How much layer feed is left in inventory, and where is it stored?
- Record an expense of 240 for hay from Smith Farm Supply dated today.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Farmbrite server only.

## Tools (48)

### Read only (28)

- `farmbrite_list_animals`: List animals. List livestock records (name, type, tag number, gender, breed, status, weight, group, purchase/sale data). Farmbrite returns only active-status animals unless you filter by status (Sold, Deceased, Culled, Butchered, Archived...).
- `farmbrite_get_animal`: Get animal. One animal by id, with its current location and custom fields.
- `farmbrite_list_livestock_groups`: List livestock groups. List livestock groups (id, name, type).
- `farmbrite_get_livestock_group`: Get livestock group. One livestock group by id with its member count, filters and member animals.
- `farmbrite_list_animal_measurements`: List animal measurements. Weight, height, temperature, condition score and fecal-count records of one animal, newest data included.
- `farmbrite_list_feedings`: List feedings. Feeding records (amount, cost, date, feed type, inventory used) of one animal or livestock group.
- `farmbrite_list_grazing_summary`: List grazing summary. Grazing status per field/pasture: animals present, days rested, rest days required, last grazed.
- `farmbrite_list_plants`: List plant types. List plant types/varieties (days to maturity, spacing, market price, harvest unit).
- `farmbrite_list_crops`: List crop plantings. List crop plantings (plant, field/plot, bed, quantity, planting and expected harvest dates, growth stage).
- `farmbrite_get_crop`: Get crop planting. One crop planting by id.
- `farmbrite_list_plots`: List fields (plots). List fields/grow locations (title, type, size, status, grazing rest days).
- `farmbrite_get_plot`: Get field (plot). One field/grow location by id.
- `farmbrite_list_harvests`: List harvests. Harvest records (quantity, unit, grade, price, date, inventory added) of one animal or crop planting.
- `farmbrite_list_treatments`: List treatments. Treatment records (type, product, amount, cost, date, withdrawal date, technician) of one animal, field or crop planting.
- `farmbrite_list_notes`: List notes. Notes (description, category, date, keywords) attached to an animal, field, plant type, crop planting or inventory type.
- `farmbrite_list_contacts`: List contacts. List contacts (customers, suppliers, vendors): name, company, email, phone, type, label.
- `farmbrite_get_contact`: Get contact. One contact by id, with address.
- `farmbrite_list_tasks`: List tasks. List tasks (title, description, status, priority, assignee, due/end time, checklist, linked animal/field/crop).
- `farmbrite_get_task`: Get task. One task by id with its checklist.
- `farmbrite_list_activities`: List schedule activities. List calendar/schedule activities (title, start and end time, all-day flag, linked animal or field).
- `farmbrite_list_inventory_types`: List inventory items. List inventory item types (feed, supplies, harvested products) with the quantity remaining, unit, value and low-stock alert level.
- `farmbrite_get_inventory_type`: Get inventory item. One inventory item type by id with quantity remaining and projected empty date.
- `farmbrite_get_inventory_locations`: Get inventory by location. Where one inventory item is stored: warehouse and bin ids and names, capacity and quantity remaining in each. Use the ids with farmbrite\_add\_inventory / farmbrite\_remove\_inventory.
- `farmbrite_list_warehouses`: List storage locations. List storage locations (warehouses) for inventory: name, description, internal id. Use the ids when adding or removing inventory.
- `farmbrite_list_orders`: List orders. List sales orders (status, payment status, total, dates, contact, delivery type, invoice number).
- `farmbrite_get_order`: Get order. One order by id with its line items, customer contact, delivery address and totals.
- `farmbrite_list_transactions`: List transactions. List income and expense transactions (type, amount, date, vendor, category, linked animal/field/plant, description).
- `farmbrite_get_transaction`: Get transaction. One transaction by id.

### Changes data (16)

- `farmbrite_create_contact`: Create contact. WRITE: create a contact (customer, supplier, vendor). Nothing is emailed or sent to the contact. Creating twice makes two contacts.
- `farmbrite_update_contact`: Update contact. WRITE: change fields of an existing contact (only the fields you pass are sent). Overwrites the previous values.
- `farmbrite_create_task`: Create task. WRITE: create a task, optionally linked to an animal, equipment, plant, location or planting. May notify the assigned Farmbrite user according to your account settings. Creating twice makes two tasks.
- `farmbrite_update_task`: Update task. WRITE: change a task (only the fields you pass are sent); set complete=true to mark it done. Overwrites previous values.
- `farmbrite_create_transaction`: Create transaction. WRITE: record an income or expense transaction in the farm's books. Creating twice records it twice.
- `farmbrite_create_note`: Add note. WRITE: add a note to an animal, livestock group, field, plant type, crop planting or inventory item. Notes cannot be removed with this server.
- `farmbrite_add_inventory`: Add inventory. WRITE: add stock to an inventory item in a storage location (warehouse, optionally a bin). Raises the quantity remaining; not idempotent: repeating adds again. Find ids with farmbrite\_list\_inventory\_types, farmbrite\_get\_inventory\_locations and farmbrite\_list\_warehouses.
- `farmbrite_remove_inventory`: Remove inventory. WRITE: take stock out of an inventory item in a storage location (use, loss, sale). Lowers the quantity remaining; not idempotent: repeating removes again. It cannot be undone with this server except by adding stock back.
- `farmbrite_create_order`: Create order. WRITE: create a sales order with line items (status defaults to Draft and payment\_status to Due unless you set them; memo is internal, note is customer-facing). Farmbrite may email the customer or generate an invoice depending on the account's settings and the status chosen; the API reference does not say, so use Draft unless the user asks otherwise and only pass email when told to. Orders are entered as back-office orders (is\_admin). Creating twice makes two orders.
- `farmbrite_update_order`: Update order status. WRITE: change an order's status and/or payment status (for example mark it Paid or Delivered). Farmbrite may send customer notifications on some status changes, depending on the account settings.
- `farmbrite_create_animal`: Create animal. WRITE: add an animal (or a group when is\_group=true with group\_qty) to the herd. type (e.g. Cattle, Sheep) and status are required. Creating twice makes two animals.
- `farmbrite_update_animal`: Update animal. WRITE: change an animal's fields (only the fields you pass are sent), including its status (Sold, Deceased, Culled...). Statuses Butchered, Culled and Deceased need death\_date. Overwrites previous values.
- `farmbrite_add_animal_measurement`: Add animal measurement. WRITE: record a measurement for one animal (weight, height, temperature, condition score, fecal egg count). Adds a record each time.
- `farmbrite_create_feeding`: Record feeding. WRITE: record a feeding for an animal or livestock group. Either name the feed type, or give inventory\_id + inventory\_location\_id to draw it from inventory (which lowers that inventory's quantity). Adds a record each time.
- `farmbrite_create_harvest`: Record harvest. WRITE: record a harvest (quantity and unit) for an animal or crop planting. Adds a record each time.
- `farmbrite_create_treatment`: Record treatment. WRITE: record a treatment (vaccine, dewormer, spray, fertilizer...) for an animal, livestock group, field or crop planting. Adds a record each time.

### Your UsefulAPI plan (4)

- `farmbrite_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `farmbrite_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Farmbrite tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `farmbrite_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Farmbrite (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `farmbrite_cancel_subscription`: Cancel the paid plan. Cancel every paid Farmbrite subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run farmbrite\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Farmbrite in Claude or ChatGPT?

Review animals with their measurements and treatments. Check grazing status of fields and pastures. Check inventory and where it is stored. Log a feeding, measurement, treatment or harvest. Create or update farm tasks. Review, create or update sales orders. See [what you can do](https://usefulapi.io/farmbrite/#uses) for the details.

### Is this an official Farmbrite product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Farmbrite. The server calls the Farmbrite API with your own Farmbrite access, so it sees only the data that your account can see.

### How do I connect Farmbrite to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Farmbrite by UsefulAPI** and the URL `https://farmbrite.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Farmbrite API key**. Then turn on **Farmbrite by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http farmbrite https://farmbrite.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/farmbrite/#connect).

### How do I connect Farmbrite to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Farmbrite by UsefulAPI** and the URL `https://farmbrite.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Farmbrite API key**. Then install **Farmbrite by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Farmbrite MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Farmbrite API key**. See [Before you connect](https://usefulapi.io/farmbrite/#setup) for where to find it.

### Do I put my Farmbrite key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Farmbrite API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Farmbrite credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Farmbrite API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Farmbrite.

### Can the AI change my Farmbrite data?

Yes, if you approve it. 16 of the 44 Farmbrite tools can create or change data. The other 28 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`farmbrite_usage_status` is free). They do not change the limits of the Farmbrite API, which still apply. Each subscription covers this Farmbrite server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `farmbrite_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `farmbrite_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `farmbrite_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Farmbrite tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `farmbrite_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Farmbrite MCP server page](https://usefulapi.io/farmbrite/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
