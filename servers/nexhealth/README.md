# NexHealth MCP server

> Read and write NexHealth appointments, patients, providers and locations. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by NexHealth).

- Server URL: https://nexhealth.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/nexhealth/

## Connect NexHealth to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name NexHealth by UsefulAPI, URL https://nexhealth.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=NexHealth%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fnexhealth.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http nexhealth https://nexhealth.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install nexhealth@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'NexHealth by UsefulAPI' https://nexhealth.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add nexhealth --url https://nexhealth.usefulapi.io/mcp`, then `codex mcp login nexhealth`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name NexHealth by UsefulAPI, URL https://nexhealth.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name NexHealth by UsefulAPI, URL https://nexhealth.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://nexhealth.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **NexHealth API key** and **NexHealth institution subdomain**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create a key in NexHealth → **Developer settings**. The subdomain is your institution's NexHealth subdomain.

## Example requests

- What appointments do we have booked tomorrow?
- Show open appointment times at my main location next week.
- Find the patient record for Jane Smith, born 1985-04-12.
- Which appointment types do we offer at our main location?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr, 100,000 tool calls / month
- Max: $95/mo · $950/yr, 1,000,000 tool calls / month

Each paid plan covers this NexHealth server only.

## Tools (20)

### Read only (13)

- `nexhealth_list_locations`: List locations. List the practice locations for an institution (id, name, address). Good first call to discover location\_ids for other tools.
- `nexhealth_list_providers`: List providers. List practitioners (providers) for an institution, optionally scoped to a location.
- `nexhealth_search_patients`: Search patients. Search patients within a location by name, email, phone, or date of birth. Patient search is always in a location context.
- `nexhealth_get_patient`: Get patient. Fetch a single patient by id.
- `nexhealth_list_appointments`: List appointments. List appointments in a date/time window, optionally filtered by location, patient, or provider.
- `nexhealth_get_appointment`: Get appointment. Fetch a single appointment by id.
- `nexhealth_list_appointment_slots`: List appointment slots. Find bookable appointment start times across providers/locations for a date range. High-value for scheduling.
- `nexhealth_list_appointment_types`: List appointment types. List the appointment types configured for an institution/location.
- `nexhealth_list_operatories`: List operatories. List operatories (chairs/rooms) for an institution, optionally scoped to a location.
- `nexhealth_list_insurance_plans`: List insurance plans. List insurance plans known to the institution, optionally scoped to a location.
- `nexhealth_list_insurance_coverages`: List insurance coverages. List a patient's insurance coverages.
- `nexhealth_list_procedures`: List procedures. List clinical procedures, optionally scoped to a patient.
- `nexhealth_sync_status`: Sync status. Report the data-sync health for the practice's EHR/PMS integration (is the Synchronizer up to date?).

### Changes data (3)

- `nexhealth_create_patient`: Create patient. CREATE a new patient record in a location. MUTATES DATA — writes to the connected EHR/PMS. GET the patient back to confirm.
- `nexhealth_book_appointment`: Book appointment. BOOK a new appointment. MUTATES DATA — creates an appointment in the connected EHR/PMS (optionally notifying the patient). Provide either end\_time or appointment\_type\_id.
- `nexhealth_update_appointment`: Update appointment. UPDATE / reschedule / cancel / confirm an existing appointment by id. MUTATES DATA in the connected EHR/PMS.

### Your UsefulAPI plan (4)

- `nexhealth_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `nexhealth_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the NexHealth tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `nexhealth_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for NexHealth (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `nexhealth_cancel_subscription`: Cancel the paid plan. Cancel every paid NexHealth subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run nexhealth\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with NexHealth in Claude or ChatGPT?

Find open appointment times across providers and locations. List practice locations and their providers. Review appointment types and operatories. Check which insurance plans the practice knows. Check that the practice system sync is up to date. See [what you can do](https://usefulapi.io/nexhealth/#uses) for the details.

### Is this an official NexHealth product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by NexHealth. The server calls the NexHealth API with your own NexHealth access, so it sees only the data that your account can see.

### Can I use this server with patient data (PHI)?

No. Do not use this server with protected health information (PHI). We do not sign HIPAA Business Associate Agreements (BAAs). See [Terms, Health data](https://usefulapi.io/terms/#5-acceptable-use).

### How do I connect NexHealth to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **NexHealth by UsefulAPI** and the URL `https://nexhealth.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **NexHealth API key** and **NexHealth institution subdomain**. Then turn on **NexHealth by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http nexhealth https://nexhealth.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/nexhealth/#connect).

### How do I connect NexHealth to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **NexHealth by UsefulAPI** and the URL `https://nexhealth.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **NexHealth API key** and **NexHealth institution subdomain**. Then install **NexHealth by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted NexHealth MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **NexHealth API key** and **NexHealth institution subdomain**. See [Before you connect](https://usefulapi.io/nexhealth/#setup) for where to find them.

### Do I put my NexHealth key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **NexHealth API key** and **NexHealth institution subdomain**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my NexHealth credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the NexHealth API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in NexHealth.

### Can the AI change my NexHealth data?

Yes, if you approve it. 3 of the 16 NexHealth tools can create or change data. The other 13 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`nexhealth_usage_status` is free). They do not change the limits of the NexHealth API, which still apply. Each subscription covers this NexHealth server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `nexhealth_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `nexhealth_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `nexhealth_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a NexHealth tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `nexhealth_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [NexHealth MCP server page](https://usefulapi.io/nexhealth/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
