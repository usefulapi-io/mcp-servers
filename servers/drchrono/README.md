# DrChrono MCP server

> Read and write DrChrono patients, appointments, offices and clinical notes. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by DrChrono).

- Server URL: https://drchrono.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/drchrono/

## Connect DrChrono to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name DrChrono by UsefulAPI, URL https://drchrono.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=DrChrono%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fdrchrono.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http drchrono https://drchrono.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install drchrono@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'DrChrono by UsefulAPI' https://drchrono.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add drchrono --url https://drchrono.usefulapi.io/mcp`, then `codex mcp login drchrono`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name DrChrono by UsefulAPI, URL https://drchrono.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name DrChrono by UsefulAPI, URL https://drchrono.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://drchrono.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **DrChrono access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Generate one in DrChrono → **API management**. Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Show my appointments for tomorrow and the patients booked in.
- Find patients with the last name Smith and show their date of birth.
- Show all lab results on file for patient John Doe.
- Show the payments recorded for patient Jane Smith.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr, 100,000 tool calls / month
- Max: $95/mo · $950/yr, 1,000,000 tool calls / month

Each paid plan covers this DrChrono server only.

## Tools (19)

### Read only (13)

- `drchrono_list_patients`: List patients. List/search patients in the practice, filterable by doctor, name, gender, date of birth, or last-modified time. Returns a page of patients plus `next`/`previous` URLs.
- `drchrono_get_patient`: Get a patient. Fetch a single patient's full demographic record by id.
- `drchrono_list_appointments`: List appointments. List appointments. The DrChrono API requires at least one of `date`, `since`, or `date_range`. Further filter by doctor, patient, or office. Returns a page plus `next`/`previous`.
- `drchrono_list_offices`: List offices. List the practice's offices/locations. Returns a page plus `next`/`previous`.
- `drchrono_list_doctors`: List doctors. List the providers/doctors in the practice (id, name, specialty). Returns a page plus `next`/`previous`.
- `drchrono_list_clinical_notes`: List clinical notes. List clinical notes, filterable by patient, date, date range, or last-modified time. Returns a page plus `next`/`previous`.
- `drchrono_list_problems`: List problems. List problem-list entries (diagnoses), filterable by patient or doctor. Returns a page plus `next`/`previous`.
- `drchrono_list_medications`: List medications. List patient medications, filterable by patient or doctor. Returns a page plus `next`/`previous`.
- `drchrono_list_allergies`: List allergies. List patient allergies, filterable by patient or doctor. Returns a page plus `next`/`previous`.
- `drchrono_list_lab_results`: List lab results. List lab results, filterable by doctor, patient, or lab order. Returns a page plus `next`/`previous`.
- `drchrono_list_lab_orders`: List lab orders. List lab orders, filterable by doctor, patient, or last-modified time. Returns a page plus `next`/`previous`.
- `drchrono_list_patient_payments`: List patient payments. List patient payments (billing), filterable by doctor, patient, or last-modified time. Returns a page plus `next`/`previous`.
- `drchrono_list_line_items`: List line items. List billing line items (charges/procedures), filterable by appointment, doctor, patient, or service date. Returns a page plus `next`/`previous`.

### Changes data (2)

- `drchrono_create_appointment`: Create appointment. DESTRUCTIVE: creates a new appointment on the schedule. Requires doctor, patient, office, scheduled\_time (ISO datetime), and duration (minutes).
- `drchrono_create_patient`: Create patient. DESTRUCTIVE: creates a new patient record. Requires first\_name, last\_name, gender, date\_of\_birth (yyyy-mm-dd), and doctor.

### Your UsefulAPI plan (4)

- `drchrono_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `drchrono_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the DrChrono tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `drchrono_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for DrChrono (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `drchrono_cancel_subscription`: Cancel the paid plan. Cancel every paid DrChrono subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run drchrono\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with DrChrono in Claude or ChatGPT?

See the appointments for a day. Review one patient's clinical summary. Check the lab orders and results of a patient. Review payments and charges for a patient. Add a new patient and book a visit. See [what you can do](https://usefulapi.io/drchrono/#uses) for the details.

### Is this an official DrChrono product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by DrChrono. The server calls the DrChrono API with your own DrChrono access, so it sees only the data that your account can see.

### Can I use this server with patient data (PHI)?

No. Do not use this server with protected health information (PHI). We do not sign HIPAA Business Associate Agreements (BAAs). See [Terms, Health data](https://usefulapi.io/terms/#5-acceptable-use).

### How do I connect DrChrono to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **DrChrono by UsefulAPI** and the URL `https://drchrono.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **DrChrono access token**. Then turn on **DrChrono by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http drchrono https://drchrono.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/drchrono/#connect).

### How do I connect DrChrono to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **DrChrono by UsefulAPI** and the URL `https://drchrono.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **DrChrono access token**. Then install **DrChrono by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted DrChrono MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **DrChrono access token**. See [Before you connect](https://usefulapi.io/drchrono/#setup) for where to find it.

### Do I put my DrChrono key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **DrChrono access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my DrChrono credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the DrChrono API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in DrChrono.

### Can the AI change my DrChrono data?

Yes, if you approve it. 2 of the 15 DrChrono tools can create or change data. The other 13 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`drchrono_usage_status` is free). They do not change the limits of the DrChrono API, which still apply. Each subscription covers this DrChrono server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `drchrono_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `drchrono_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `drchrono_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a DrChrono tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `drchrono_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [DrChrono MCP server page](https://usefulapi.io/drchrono/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
