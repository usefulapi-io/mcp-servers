# Cliniko MCP server

> Hosted MCP server for Cliniko — patients, appointments, availability, and invoices for AI agents. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Cliniko).

- Server URL: https://cliniko.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/cliniko/

## Connect Cliniko to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Cliniko by UsefulAPI, URL https://cliniko.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Cliniko%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fcliniko.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http cliniko https://cliniko.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install cliniko@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Cliniko by UsefulAPI' https://cliniko.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add cliniko --url https://cliniko.usefulapi.io/mcp`, then `codex mcp login cliniko`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Cliniko by UsefulAPI, URL https://cliniko.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Cliniko by UsefulAPI, URL https://cliniko.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://cliniko.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Cliniko API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Cliniko → your name → **My info → Manage API keys**. The region shard is read from the key's suffix automatically. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Show my appointments for tomorrow and who they are with.
- What is the next open appointment slot with my first practitioner?
- Show invoices for patient Jane Smith with their payment details.
- Add a new patient named John Doe with phone 555-0100.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr, 100,000 tool calls / month
- Max: $95/mo · $950/yr, 1,000,000 tool calls / month

Each paid plan covers this Cliniko server only.

## Tools (25)

### Read only (17)

- `cliniko_get_account`: Get account details. Get the Cliniko account and subscription details for the authenticated API key. A good first call to sanity-check auth, shard, and User-Agent.
- `cliniko_list_patients`: List patients. Search/list patients. Name/email filters use Cliniko 'contains' matching (q\[\]=field:~value).
- `cliniko_get_patient`: Get a patient. Fetch a single patient by id.
- `cliniko_list_appointments`: List appointments. List individual appointments, optionally filtered by patient/practitioner/business/type and a starts\_at window (starts\_from / starts\_to: ISO 8601 with Z or an offset, or YYYY-MM-DD = 00:00 UTC; sent to Cliniko in UTC).
- `cliniko_get_appointment`: Get an appointment. Fetch a single individual appointment by id.
- `cliniko_list_practitioners`: List practitioners. List practitioners in the account.
- `cliniko_list_businesses`: List businesses. List businesses (practice locations) in the account.
- `cliniko_list_appointment_types`: List appointment types. List appointment types (service definitions).
- `cliniko_list_products`: List products. List billable products/items.
- `cliniko_list_invoices`: List invoices. List invoices, optionally filtered by patient.
- `cliniko_get_invoice`: Get an invoice. Fetch a single invoice by id.
- `cliniko_list_treatment_notes`: List treatment notes. List treatment notes, optionally filtered by patient. NOTE: treatment notes are protected health information (PHI) — handle with care. Read-only.
- `cliniko_get_treatment_note`: Get a treatment note. Fetch a single treatment note by id. NOTE: treatment notes are protected health information (PHI). Read-only.
- `cliniko_list_available_times`: List available times. List bookable appointment slots for a business + practitioner + appointment type within a date range (from/to, yyyy-mm-dd, span \<= 7 days). High-value booking-slot lookup.
- `cliniko_next_available_time`: Next available time. Get the single next bookable slot for a business + practitioner + appointment type (optionally from a date).
- `cliniko_list_unavailable_block_types`: List unavailable block types. List the practice's unavailable block types (e.g. Room Block, Lunch, Leave) with id, name, colour and default duration. Use the id as unavailable\_block\_type\_id in cliniko\_create\_unavailable\_block.
- `cliniko_list_unavailable_blocks`: List unavailable blocks. List unavailable blocks (diary time held without a patient: room blocks, lunch, leave), optionally filtered by business, practitioner, block type and a starts\_at window (ISO 8601 with Z or an offset, or YYYY-MM-DD = 00:00 UTC). Archived blocks are excluded.

### Changes data (4)

- `cliniko_create_patient`: Create a patient. WRITE — creates a REAL new patient record in the live Cliniko practice. Requires first\_name + last\_name.
- `cliniko_create_appointment`: Create an appointment. WRITE — books a REAL new individual appointment in the live Cliniko practice. Requires patient\_id, practitioner\_id, business\_id, appointment\_type\_id, and starts\_at (ISO 8601 with Z or an offset; sent in UTC). ends\_at defaults from the appointment type if omitted. To hold time without a patient (a room block, lunch, leave), use cliniko\_create\_unavailable\_block instead.
- `cliniko_create_unavailable_block`: Create an unavailable block. WRITE — holds REAL diary time in the live Cliniko practice without a patient: a room block, lunch, leave or meeting. No patient\_id. Requires business\_id, practitioner\_id (the diary column to block), starts\_at and ends\_at (ISO 8601 with Z or an offset; sent in UTC). Set unavailable\_block\_type\_id (from cliniko\_list\_unavailable\_block\_types, e.g. the Room Block type) and put the room or reason in notes. repeat\_rule repeats the block. Undo with cliniko\_archive\_unavailable\_block.
- `cliniko_archive_unavailable_block`: Archive an unavailable block. WRITE — archives (removes from the diary) one REAL unavailable block in the live Cliniko practice, e.g. to undo a block created by mistake.

### Your UsefulAPI plan (4)

- `cliniko_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `cliniko_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Cliniko tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `cliniko_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Cliniko (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `cliniko_cancel_subscription`: Cancel the paid plan. Cancel every paid Cliniko subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run cliniko\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Cliniko in Claude or ChatGPT?

Find open appointment slots for a practitioner. Get the next available time for a service. List your practice locations and practitioners. Review the services and products you bill. Check the Cliniko account and subscription details. See [what you can do](https://usefulapi.io/cliniko/#uses) for the details.

### Is this an official Cliniko product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Cliniko. The server calls the Cliniko API with your own Cliniko access, so it sees only the data that your account can see.

### Can I use this server with patient data (PHI)?

No. Do not use this server with protected health information (PHI). We do not sign HIPAA Business Associate Agreements (BAAs). See [Terms, Health data](https://usefulapi.io/terms/#5-acceptable-use).

### How do I connect Cliniko to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Cliniko by UsefulAPI** and the URL `https://cliniko.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Cliniko API key**. Then turn on **Cliniko by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http cliniko https://cliniko.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/cliniko/#connect).

### How do I connect Cliniko to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Cliniko by UsefulAPI** and the URL `https://cliniko.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Cliniko API key**. Then install **Cliniko by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Cliniko MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Cliniko API key**. See [Before you connect](https://usefulapi.io/cliniko/#setup) for where to find it.

### Do I put my Cliniko key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Cliniko API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Cliniko credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Cliniko API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Cliniko.

### Can the AI change my Cliniko data?

Yes, if you approve it. 4 of the 21 Cliniko tools can create or change data. The other 17 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`cliniko_usage_status` is free). They do not change the limits of the Cliniko API, which still apply. Each subscription covers this Cliniko server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `cliniko_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `cliniko_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `cliniko_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Cliniko tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `cliniko_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Cliniko MCP server page](https://usefulapi.io/cliniko/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
