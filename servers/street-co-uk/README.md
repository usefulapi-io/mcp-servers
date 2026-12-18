# Street.co.uk MCP server

> Read Street.co.uk properties, applicants, viewings, tenancies, jobs; create enquiries, notes, tasks. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Street.co.uk).

- Server URL: https://street-co-uk.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/street-co-uk/

## Connect Street.co.uk to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Street.co.uk by UsefulAPI, URL https://street-co-uk.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Street.co.uk%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fstreet-co-uk.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http street-co-uk https://street-co-uk.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install street-co-uk@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Street.co.uk by UsefulAPI' https://street-co-uk.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add street-co-uk --url https://street-co-uk.usefulapi.io/mcp`, then `codex mcp login street-co-uk`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Street.co.uk by UsefulAPI, URL https://street-co-uk.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Street.co.uk by UsefulAPI, URL https://street-co-uk.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://street-co-uk.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Street API token** and **Environment**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Generate the token in Street under **Settings \> Account Administration \> Applications** (the Street Open API is free; each agency makes its own token). It acts with the permissions of your Street account. Choose Demo sandbox only for a token from [demo.street.co.uk](https://demo.street.co.uk). Your token is used only to call the Street API on your behalf; it is never shown to anyone.

## Example requests

- Which viewings are booked for tomorrow and who are the applicants?
- List the sales applicants with a hot lead rating whose follow-up is overdue.
- Show the properties that went under offer this month in my main branch.
- Add a note to this vendor: asked for a revaluation in March.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per account, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per account, 100,000 tool calls / month
- Max: $95/mo · $950/yr per account, 1,000,000 tool calls / month

Each paid plan covers this Street.co.uk server only.

## Tools (60)

### Read only (49)

- `street_list_properties`: List properties. List properties (sales and lettings listings, with address, status, price, bedrooms and the owner link). Newest first as Street orders them; page with page and page\_size.
- `street_get_property`: Get property. One property by UUID, with the related records you ask for in include.
- `street_list_people`: List people. List people (contacts: name, emails, phones, addresses, contact preferences). Newest first as Street orders them; page with page and page\_size.
- `street_get_person`: Get person. One person by UUID, with the related records you ask for in include.
- `street_list_vendors`: List vendors. List vendors (people selling a property). Newest first as Street orders them; page with page and page\_size.
- `street_get_vendor`: Get vendor. One vendor by UUID, with the related records you ask for in include.
- `street_list_landlords`: List landlords. List landlords (people letting a property). Newest first as Street orders them; page with page and page\_size. GET /landlords. The public Street Open API does not expose bank-detail presence or masked account digits. Bank details are unknown through this API; do not treat an absent field as missing bank details.
- `street_get_landlord`: Get landlord. One landlord by UUID, with the related records you ask for in include. GET /landlords/{id}. The public Street Open API does not expose bank-detail presence or masked account digits. Bank details are unknown through this API; do not treat an absent field as missing bank details.
- `street_list_tenants`: List tenants. List tenants. Newest first as Street orders them; page with page and page\_size.
- `street_get_tenant`: Get tenant. One tenant by UUID, with the related records you ask for in include.
- `street_list_sales_applicants`: List sales applicants. List sales applicants (buyers: budget, bedrooms, areas, buying and financial position, lead rating). Newest first as Street orders them; page with page and page\_size.
- `street_get_sales_applicant`: Get sales applicant. One sales applicant by UUID, with the related records you ask for in include.
- `street_list_lettings_applicants`: List lettings applicants. List lettings applicants (prospective tenants: budget, bedrooms, areas, furnished, lead rating). Newest first as Street orders them; page with page and page\_size.
- `street_get_lettings_applicant`: Get lettings applicant. One lettings applicant by UUID, with the related records you ask for in include.
- `street_list_enquiries`: List enquiries. List enquiries (inbound leads: who, which property, message, source). Newest first as Street orders them; page with page and page\_size.
- `street_get_enquiry`: Get enquiry. One enquiry by UUID, with the related records you ask for in include.
- `street_list_viewings`: List viewings. List viewings (property, applicant, time, status, feedback). Newest first as Street orders them; page with page and page\_size.
- `street_get_viewing`: Get viewing. One viewing by UUID, with the related records you ask for in include.
- `street_list_valuations`: List valuations. List valuations (market appraisals: property, valuer, time, status, outcome). Newest first as Street orders them; page with page and page\_size.
- `street_get_valuation`: Get valuation. One valuation by UUID, with the related records you ask for in include.
- `street_list_sales`: List sales. List sales (the sales progression records: agreed price, buyer, vendor, solicitors, status). Newest first as Street orders them; page with page and page\_size.
- `street_get_sale`: Get sale. One sale by UUID, with the related records you ask for in include.
- `street_list_sales_offers`: List sales offers. List sales offers (amount, applicant, property, status). Newest first as Street orders them; page with page and page\_size.
- `street_get_sales_offer`: Get sales offer. One sales offer by UUID, with the related records you ask for in include.
- `street_list_lettings_offers`: List lettings offers. List lettings offers (rent, applicant, property, status). Newest first as Street orders them; page with page and page\_size.
- `street_get_lettings_offer`: Get lettings offer. One lettings offer by UUID, with the related records you ask for in include.
- `street_list_tenancies`: List tenancies. List tenancies (property, tenants, owner, rent, dates). Newest first as Street orders them; page with page and page\_size.
- `street_get_tenancy`: Get tenancy. One tenancy by UUID, with the related records you ask for in include.
- `street_list_maintenance_jobs`: List maintenance jobs. List maintenance jobs (read-only: property, status, assignee, dates). Newest first as Street orders them; page with page and page\_size.
- `street_get_maintenance_job`: Get maintenance job. One maintenance job by UUID, with the related records you ask for in include.
- `street_list_tasks`: List tasks. List tasks (to-dos with title, due date, assignee and the record they relate to). Newest first as Street orders them; page with page and page\_size.
- `street_list_follow_ups`: List follow ups. List follow-ups (due date, note, and the property, applicant, sale or valuation they belong to). Newest first as Street orders them; page with page and page\_size.
- `street_list_branches`: List branches. List branches (name, address, contact details). Newest first as Street orders them; page with page and page\_size.
- `street_get_branch`: Get branch. One branch by UUID, with the related records you ask for in include.
- `street_list_users`: List users. List users (the agency's staff: name, job title, contact details, deactivated state). Newest first as Street orders them; page with page and page\_size.
- `street_get_user`: Get user. One user by UUID, with the related records you ask for in include.
- `street_list_invoices`: List invoices. List invoices (client accounting: property, owner, line items, paid and voided state). Newest first as Street orders them; page with page and page\_size.
- `street_get_invoice`: Get invoice. One invoice by UUID, with the related records you ask for in include.
- `street_list_sales_instructions`: List sales instructions. List sales instructions (an agreement to sell: property, owner, fees). Newest first as Street orders them; page with page and page\_size.
- `street_get_sales_instruction`: Get sales instruction. One sales instruction by UUID, with the related records you ask for in include.
- `street_list_lettings_instructions`: List lettings instructions. List lettings instructions (an agreement to let: property, owner). Newest first as Street orders them; page with page and page\_size.
- `street_get_lettings_instruction`: Get lettings instruction. One lettings instruction by UUID, with the related records you ask for in include.
- `street_list_inspections`: List inspections. List property inspections (due date, booked date, inspector, status). Newest first as Street orders them; page with page and page\_size.
- `street_get_inspection`: Get inspection. One inspection by UUID, with the related records you ask for in include.
- `street_list_interested_applicants`: List interested applicants. List interested applicants (applicants who showed interest in a property). Newest first as Street orders them; page with page and page\_size.
- `street_get_interested_applicant`: Get interested applicant. One interested applicant by UUID, with the related records you ask for in include.
- `street_list_task_types`: List task types. List task types (the categories a task can have; use an id as task\_type\_id when creating a task). Newest first as Street orders them; page with page and page\_size.
- `street_list_areas`: List areas. List areas (the area names used to match applicants and properties). Newest first as Street orders them; page with page and page\_size.
- `street_sales_pipeline_report`: Sales pipeline report. Sales pipeline per branch or negotiator, computed from Street records (Street has no report endpoint). Listings now on the market (For Sale, Under Offer, For Sale and To Let) and Sold STC, average days on market, stale listings (on the market for at least stale\_after\_days with no viewing in that time), and for the period: sales viewings (completed, cancelled, no-show; by viewing time, read with Street's booked\_from/booked\_to filters), offers made (offers\_now\_accepted = those now Accepted), sales agreed, exchanged and completed (count and GBP value). fallen\_through\_since\_from counts sales now Fallen Through that Street changed since from (Street gives no fall-through date, so a later fall-through also counts). Per negotiator uses the negotiator of listings now in the pipeline; activity on other properties gets its own row. Dates are UK dates; money is GBP. complete is false when a read stopped early or changed while it ran; counters show records with missing fields. Reads GET /properties, /viewings, /sales-offers and /sales (100 per page, up to 50 pages per read). Report: on the Free plan each list shows only its first 5 rows; Pro, Pro+ and Max show every row.

### Changes data (7)

- `street_create_enquiry`: Create enquiry. WRITE: record a new inbound enquiry (a lead) in Street. Street matches the email address to an existing person or creates one, and the agency's own automations may then email or assign the lead. This tool ties the enquiry to exactly one record: pass property\_id, or sales\_applicant\_id, or lettings\_applicant\_id (for a prospective landlord without a property in Street, use street\_create\_landlord\_lead). Pass the same enquiry\_identifier on a retry: Street then returns the existing enquiry instead of creating a duplicate.
- `street_create_note`: Create note. WRITE: add a note to one Street record (a person, property, applicant, sale, viewing, tenancy and so on). The note is visible to the agency's staff. Not idempotent: calling it twice adds two notes.
- `street_create_task`: Create task. WRITE: create a task (to-do) in Street, optionally assigned to a user, given a task type and linked to one record (about\_type + about\_id, e.g. a person or an enquiry). Not idempotent: calling it twice creates two tasks.
- `street_create_follow_up`: Create follow-up. WRITE: schedule a follow-up on a property, sales or lettings applicant, sale or valuation. Not idempotent: calling it twice creates two follow-ups.
- `street_create_maintenance_request`: Create maintenance request. WRITE: log a maintenance request against a property (a request, not a job: Street staff turn it into a job). Not idempotent: calling it twice logs two requests.
- `street_create_landlord_lead`: Create landlord lead. WRITE: record a prospective landlord (someone with a property to let who wants a lettings valuation) as a new enquiry in Street, optionally with a dated reminder task. Street matches the email address or phone to an existing person or creates one; the agency's own automations may then email or assign the lead. The Street Open API cannot create a landlord record, a property or a valuation directly: the agency converts the lead in Street. Retry-safe: the enquiry gets a stable enquiry\_identifier (same contact and property address) unless you pass your own, and Street then returns the existing enquiry; the reminder is created only with a NEW enquiry. The reminder is a task (POST /todos) due on reminder\_date and linked to the person (or to the enquiry if Street returns no person).
- `street_update_person`: Update person. WRITE: change a person's title, name, marketing consent or contact preferences in Street. Street requires both names on every update, so the current record is read first and anything you leave out is sent back unchanged. Contact details (email, phone, address) cannot be changed through the API.

### Your UsefulAPI plan (4)

- `street_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `street_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Street.co.uk tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `street_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Street.co.uk (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `street_cancel_subscription`: Cancel the paid plan. Cancel every paid Street.co.uk subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run street\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Street.co.uk in Claude or ChatGPT?

List booked viewings and the applicants. Find hot sales applicants with overdue follow-ups. Review properties, offers and sales in progress. Check tenancies, inspections and maintenance jobs. Record an enquiry or add a note to a record. Create a task, follow-up or maintenance request. See [what you can do](https://usefulapi.io/street-co-uk/#uses) for the details.

### Is this an official Street.co.uk product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Street.co.uk. The server calls the Street.co.uk API with your own Street.co.uk access, so it sees only the data that your account can see.

### How do I connect Street.co.uk to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Street.co.uk by UsefulAPI** and the URL `https://street-co-uk.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Street API token** and **Environment**. Then turn on **Street.co.uk by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http street-co-uk https://street-co-uk.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/street-co-uk/#connect).

### How do I connect Street.co.uk to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Street.co.uk by UsefulAPI** and the URL `https://street-co-uk.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Street API token** and **Environment**. Then install **Street.co.uk by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Street.co.uk MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Street API token** and **Environment**. See [Before you connect](https://usefulapi.io/street-co-uk/#setup) for where to find them.

### Do I put my Street.co.uk key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Street API token** and **Environment**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Street.co.uk credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Street.co.uk API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Street.co.uk.

### Can the AI change my Street.co.uk data?

Yes, if you approve it. 7 of the 56 Street.co.uk tools can create or change data. The other 49 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`street_usage_status` is free). They do not change the limits of the Street.co.uk API, which still apply. Each subscription covers this Street.co.uk server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `street_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `street_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `street_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Street.co.uk tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `street_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Street.co.uk MCP server page](https://usefulapi.io/street-co-uk/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
