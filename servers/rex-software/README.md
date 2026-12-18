# Rex Software MCP server

> Read contacts, listings, tenancies and tasks; create a person contact, note or reminder. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Rex Software).

- Server URL: https://rex-software.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/rex-software/

## Connect Rex Software to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Rex Software by UsefulAPI, URL https://rex-software.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Rex%20Software%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Frex-software.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http rex-software https://rex-software.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install rex-software@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Rex Software by UsefulAPI' https://rex-software.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add rex-software --url https://rex-software.usefulapi.io/mcp`, then `codex mcp login rex-software`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Rex Software by UsefulAPI, URL https://rex-software.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Rex Software by UsefulAPI, URL https://rex-software.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://rex-software.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Rex login email**, **Rex password** and **Rex region**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Use an agency-invited integration user with only the privileges you need. The integration user counts toward the agency’s paid seats unless Rex grants Verified Integrator status; that status also gates sandbox access. Requested contacts, properties, tenancies, notes and tasks go to your connected AI client and its LLM provider. Credentials are encrypted. We request one-hour session tokens; activity can extend them. Password changes stop new sign-ins but existing tokens may remain valid until vendor expiry/revocation. Disconnect UsefulAPI to stop this connection. Choose the account id if you belong to multiple agencies. [Rex integration guide](https://api-docs.rexsoftware.com/article/integrations).

## Example requests

- Find the contact named Smith and show me their details and last notes.
- List my current listings in Subiaco with their prices.
- Which leads came in this week and who are they assigned to?
- Add a note to contact 123 that I called about the appraisal, and remind me on Friday to follow up.

## Pricing

- Free: $0 per Rex user and region, 50 tool calls / month
- Pro: $15/mo · $150/yr per Rex user and region, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per Rex user and region, 100,000 tool calls / month
- Max: $95/mo · $950/yr per Rex user and region, 1,000,000 tool calls / month

Each paid plan covers this Rex Software server only.

## Tools (43)

### Read only (34)

- `rex_get_user_profile`: Get the signed-in Rex user. The Rex user this server is signed in as: user id, name, email, whether they own the account, position and default office. Good first call.
- `rex_list_accessible_accounts`: List the Rex accounts the user can access. The Rex agency accounts (account\_id and name) this user can sign in to. A user with several accounts picks one with the Account id field when connecting.
- `rex_describe_search_fields`: List the search fields of a Rex service. The field names a search on the given service accepts in criteria, each with its label, type and (for enums) the value list. Call this before building criteria on a field you are not sure of. Sorting (order\_by) uses a separate list of sortable fields whose names can differ (for example name\_last, not contact.name\_last): set include\_order\_by to get it. POST /v1/rex/\<Service\>/describeSearchFields (and \<Service\>/describeModel for include\_order\_by).
- `rex_list_value_lists`: List the Rex value lists. The names of Rex's value lists (the allowed ids for fields such as note types, reminder types, lead sources and property categories). Use a name with rex\_get\_value\_list.
- `rex_get_value_list`: Get the values of a Rex value list. The allowed values (id and label) of one value list, for example property\_category. The ids are what writes and criteria expect.
- `rex_list_remindees`: List who can get a reminder. The users and user groups that a reminder can be assigned to, as Rex lists them. Use a user's id as remindee\_user\_id or a group's id as remindee\_group\_id in rex\_create\_reminder.
- `rex_autocomplete_contacts`: Find contacts by name. Quick lookup of contacts by (part of) a name: returns the best matches with id, name, email and phone. Use the id with rex\_get\_contact.
- `rex_autocomplete_listings`: Find listings by address. Quick lookup of listings by (part of) an address: returns the best matches with listing id and address. Use the id with rex\_get\_listing.
- `rex_search_contacts`: Search contacts. Search contacts (people and companies). Filters (criteria) combine with AND; results are paged with offset/limit (next\_offset says where to continue). Useful fields: contact.name\_full, contact.name\_first, contact.name\_last, contact.email\_address, contact.phone\_number, contact.type, contact.tags, contact.interest\_level, contact.last\_contacted\_date, system\_modtime. To find someone by name, rex\_autocomplete\_contacts is simpler.
- `rex_search_listings`: Search listings. Search listings (properties for sale or rent). Filters (criteria) combine with AND; results are paged with offset/limit (next\_offset says where to continue). Useful fields: listing.system\_listing\_state (for example "current"), listing.system\_publication\_status, listing.price\_match, listing.listing\_agent\_id, listing.listing\_category\_id, property.adr\_suburb\_or\_town, property.adr\_postcode, property.adr\_street\_name, property.attr\_bedrooms. To find a listing by address, rex\_autocomplete\_listings is simpler.
- `rex_search_properties`: Search properties. Search properties (the physical addresses behind listings, appraisals and tenancies). Filters (criteria) combine with AND; results are paged with offset/limit (next\_offset says where to continue). Useful fields: property.system\_search\_key, property.adr\_suburb\_or\_town, property.adr\_postcode, property.adr\_street\_name, property.attr\_bedrooms, property.attr\_bathrooms.
- `rex_search_leads`: Search leads. Search leads (enquiries from portals, the website and email). Filters (criteria) combine with AND; results are paged with offset/limit (next\_offset says where to continue). Useful fields: lead.contact\_id, lead.listing\_id, lead.property\_id, lead.assignee\_id, lead.lead\_source\_id, lead.lead\_status\_id, lead.system\_completed\_time, system\_ctime.
- `rex_search_appraisals`: Search appraisals. Search appraisals (listing presentations / market appraisals). Filters (criteria) combine with AND; results are paged with offset/limit (next\_offset says where to continue). Useful fields: appraisal\_date, appraisal\_state, appraisal\_type\_id, agent\_id, property\_id, listing\_id, pipeline\_stage\_id, expected\_close\_date, price\_asking.
- `rex_search_tenancies`: Search tenancies. Search tenancies (property management leases). Filters (criteria) combine with AND; results are paged with offset/limit (next\_offset says where to continue). Useful fields: id, property\_id, system\_record\_state, lease\_current\_expiry, crt.contact\_id.
- `rex_search_reminders`: Search reminders and tasks. Search reminders (follow-up tasks) linked to contacts, properties and listings. Filters (criteria) combine with AND; results are paged with offset/limit (next\_offset says where to continue). Useful fields: reminder\_date, system\_completed\_time, remindee\_user\_id, contact\_id, property\_id, listing\_id, reminder\_type\_id, priority\_id. Open reminders have no system\_completed\_time (type is, value Null).
- `rex_search_appointments`: Search appointments. Search appointments (calendar items such as inspections and meetings). Filters (criteria) combine with AND; results are paged with offset/limit (next\_offset says where to continue). The searchable fields follow Reminders (reminder\_date, remindee\_user\_id, contact\_id, property\_id, listing\_id). Call rex\_describe\_search\_fields with service Appointments for the full list.
- `rex_search_notes`: Search notes. Search notes recorded against contacts and properties. Filters (criteria) combine with AND; results are paged with offset/limit (next\_offset says where to continue). Useful fields: system\_ctime, system\_created\_user\_id, id. Notes have no listing\_id field (Rex answers 400 InvalidFieldException): call rex\_describe\_search\_fields with service Notes first and filter by the related listing, contact or property field names it lists.
- `rex_search_deals`: Search deals. Search deals (the sales pipeline). Filters (criteria) combine with AND; results are paged with offset/limit (next\_offset says where to continue). Useful fields: deal.deal\_state, deal.expected\_close\_date, deal.archive\_date, deal.tags, deal.description.
- `rex_search_activities`: Search activities. Search activities (the log of calls, emails and other actions on records). Filters (criteria) combine with AND; results are paged with offset/limit (next\_offset says where to continue). Useful fields: parent\_object\_type, parent\_object\_id, type\_id, system\_ctime, system\_created\_user\_id.
- `rex_search_listing_events`: Search listing events. Search listing events (open homes and inspections). Filters (criteria) combine with AND; results are paged with offset/limit (next\_offset says where to continue). Call rex\_describe\_search\_fields with service ListingEvents for the searchable fields.
- `rex_search_users`: Search users. Search the users (staff) of the agency account. Filters (criteria) combine with AND; results are paged with offset/limit (next\_offset says where to continue). Useful fields: first\_name, last\_name, email, status, user\_group\_id. A row's id is the user id used elsewhere as agent, assignee and remindee id (not its account\_user\_id).
- `rex_search_campaigns`: Search campaigns. Search campaigns (nurture and marketing campaigns with their members). Filters (criteria) combine with AND; results are paged with offset/limit (next\_offset says where to continue). Call rex\_describe\_search\_fields with service Campaigns for the searchable fields.
- `rex_search_calendars`: Search calendars. Search calendars (each Rex user has one or more; a calendar event belongs to one calendar). Filters (criteria) combine with AND; results are paged with offset/limit (next\_offset says where to continue). Searchable fields: id, name, owner\_user\_id, owner\_user\_name, access\_level\_id. Use a calendar id in rex\_search\_calendar\_events, rex\_create\_appointment and rex\_update\_appointment; the user's own is\_default calendar is the usual choice (owner\_user\_id from rex\_get\_user\_profile).
- `rex_search_appointment_types`: Search appointment types. Search the account's appointment types (for example private inspection, open home, appraisal), with id, name and default duration. Filters (criteria) combine with AND; results are paged with offset/limit (next\_offset says where to continue). Searchable fields: id, name, is\_hidden, system\_record\_state. Use the id as appointment\_type\_id in rex\_create\_appointment.
- `rex_search_calendar_events`: Search calendar events. Search calendar events (inspections, open homes, appraisals and meetings in Rex calendars). Filters (criteria) combine with AND; results are paged with offset/limit (next\_offset says where to continue). Include a calendar\_id criterion (rex\_search\_calendars). Other searchable fields: appointment\_type\_id, title, starts\_at, ends\_at, from, to, records.listing\_id, records.contact\_id, records.property\_id, records.appraisal\_id, status\_id, owner\_user\_id.
- `rex_get_contact`: Get a contact. One contact by id (names, emails, phones, addresses, tags, relationships and the related properties and listings). The id comes from a search or autocomplete.
- `rex_get_listing`: Get a listing. One listing by id (state, price, agents, the property with its attributes, images, related contacts and events). The id comes from a search or autocomplete.
- `rex_get_property`: Get a property. One property by id (address, attributes (bedrooms, land area and so on), features, owners and the property's history). The id comes from a search or autocomplete.
- `rex_get_lead`: Get a lead. One lead by id (contact, source, status, assignee and the original enquiry). The id comes from a search or autocomplete.
- `rex_get_appraisal`: Get an appraisal. One appraisal by id (date, state, agents, property, price expectations and commission estimate). The id comes from a search or autocomplete.
- `rex_get_tenancy`: Get a tenancy. One tenancy by id (property, tenants, lease dates and rent). The id comes from a search or autocomplete.
- `rex_get_note`: Get a note. One note by id (text, type and the contacts and properties it is linked to). The id comes from a search or autocomplete.
- `rex_get_deal`: Get a deal. One deal by id (state, value, parties and expected close date). The id comes from a search or autocomplete.
- `rex_get_reminder`: Get a reminder. One reminder by id (description, date, remindee, completion state and linked records). The id comes from a search or autocomplete.

### Changes data (5)

- `rex_create_contact`: Create a person contact. WRITE: create a new person contact in Rex with a name and optionally one email and one phone. Search first (rex\_autocomplete\_contacts) to avoid duplicates. Not retried. Returns the new contact id.
- `rex_create_note`: Create a note. WRITE: add a note to one or more contacts and/or properties (for example after a call or an open home). Not retried. Returns the new note id.
- `rex_create_reminder`: Create a reminder. WRITE: create a follow-up reminder (task) of a reminder type, due on a date, assigned to one user or user group (Rex requires a remindee: rex\_list\_remindees lists them) and optionally linked to a contact, property or listing. Not retried. Returns the new reminder id.
- `rex_create_appointment`: Create a calendar appointment. WRITE: create a calendar event (for example a private inspection, open home or appraisal) in one Rex calendar, linked to a listing, contacts and/or a property, with a start and end time and an appointment type. Call first without confirm: the reply is a preview, a duplicate check (events on the same calendar, day and start time) and a confirm\_token. Show the preview to the user; then call again with the same arguments, confirm: true and that confirm\_token. It invites no guests and sends no confirmations or alerts (do that in Rex). Find calendar\_id with rex\_search\_calendars and appointment\_type\_id with rex\_search\_appointment\_types. Not retried; read back after creation.
- `rex_update_appointment`: Update a calendar appointment. WRITE: change the title, start/end time, appointment type, description or private note of one existing calendar event. Fields you omit stay unchanged; linked records, guests and cancellation are not changed here. Call first without confirm: the reply shows the current and the new values and a fingerprint. Show it to the user; then call again with the same arguments, confirm: true and expected\_fingerprint. Refuses recurring and cancelled events. Sends no messages. Read back after the update.

### Your UsefulAPI plan (4)

- `rex_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `rex_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Rex Software tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `rex_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Rex Software (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `rex_cancel_subscription`: Cancel the paid plan. Cancel every paid Rex Software subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run rex\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Rex Software in Claude or ChatGPT?

Find a client. Review available properties. Review upcoming work. Record an agreed client update. Create an agreed follow-up. See [what you can do](https://usefulapi.io/rex-software/#uses) for the details.

### Is this an official Rex Software product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Rex Software. The server calls the Rex Software API with your own Rex Software access, so it sees only the data that your account can see.

### How do I connect Rex Software to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Rex Software by UsefulAPI** and the URL `https://rex-software.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Rex login email**, **Rex password** and **Rex region**. Then turn on **Rex Software by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http rex-software https://rex-software.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/rex-software/#connect).

### How do I connect Rex Software to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Rex Software by UsefulAPI** and the URL `https://rex-software.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Rex login email**, **Rex password** and **Rex region**. Then install **Rex Software by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Rex Software MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Rex login email**, **Rex password** and **Rex region**. See [Before you connect](https://usefulapi.io/rex-software/#setup) for where to find them.

### Do I put my Rex Software key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Rex login email**, **Rex password** and **Rex region**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Rex Software credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Rex Software API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Rex Software.

### Can the AI change my Rex Software data?

Yes, if you approve it. 5 of the 39 Rex Software tools can create or change data. The other 34 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`rex_usage_status` is free). They do not change the limits of the Rex Software API, which still apply. Each subscription covers this Rex Software server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `rex_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `rex_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `rex_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Rex Software tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `rex_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Rex Software MCP server page](https://usefulapi.io/rex-software/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
