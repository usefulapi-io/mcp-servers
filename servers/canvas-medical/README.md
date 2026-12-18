# Canvas Medical MCP server

> Search and read a patient chart over the Canvas FHIR R4 API. Read-only. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Canvas Medical).

- Server URL: https://canvas-medical.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/canvas-medical/

## Connect Canvas Medical to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Canvas Medical by UsefulAPI, URL https://canvas-medical.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Canvas%20Medical%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fcanvas-medical.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http canvas-medical https://canvas-medical.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install canvas-medical@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Canvas Medical by UsefulAPI' https://canvas-medical.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add canvas-medical --url https://canvas-medical.usefulapi.io/mcp`, then `codex mcp login canvas-medical`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Canvas Medical by UsefulAPI, URL https://canvas-medical.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Canvas Medical by UsefulAPI, URL https://canvas-medical.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://canvas-medical.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Canvas client secret**, **Canvas client id** and **Canvas instance (subdomain)**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create an application with the **client-credentials** grant type in Canvas → Settings → API. The instance is your Canvas subdomain.

## Example requests

- Pull up the full chart summary for patient Jane Smith.
- List the active medications on record for patient Jane Smith.
- What conditions are on patient Jane Smith's problem list?
- What allergies are recorded for patient Jane Smith?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr, 100,000 tool calls / month
- Max: $95/mo · $950/yr, 1,000,000 tool calls / month

Each paid plan covers this Canvas Medical server only.

## Tools (8)

### Read only (4)

- `canvas_search`: Search a FHIR resource. Search any supported FHIR R4 resource in the chart. Pick `resource`, then narrow with the standard FHIR search parameters. Nearly every clinical question starts here: Condition or Observation for a problem list and results, MedicationRequest for prescriptions, Appointment or Encounter for visits, DocumentReference for notes.
- `canvas_read`: Read one FHIR resource. Fetch a single FHIR resource by type and id.
- `canvas_get_patient_everything`: Get everything for one patient. Fetch a patient's full record in one FHIR bundle — conditions, medications, observations, encounters and more. The fastest way to answer a broad question about one person, but it can return a large document, so prefer canvas\_search when you know which resource you need.
- `canvas_get_capability_statement`: Get the FHIR capability statement. Fetch the server's FHIR CapabilityStatement — exactly which resources, interactions and search parameters this Canvas instance supports. Read it when a search is rejected and you want to know what the instance actually accepts.

### Your UsefulAPI plan (4)

- `canvas_medical_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `canvas_medical_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Canvas Medical tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `canvas_medical_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Canvas Medical (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `canvas_medical_cancel_subscription`: Cancel the paid plan. Cancel every paid Canvas Medical subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run canvas\_medical\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Canvas Medical in Claude or ChatGPT?

Get a chart summary for one patient. Review the active medications of a patient. Check the problem list and allergies. Find out what the Canvas instance supports. See [what you can do](https://usefulapi.io/canvas-medical/#uses) for the details.

### Is this an official Canvas Medical product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Canvas Medical. The server calls the Canvas Medical API with your own Canvas Medical access, so it sees only the data that your account can see.

### Can I use this server with patient data (PHI)?

No. Do not use this server with protected health information (PHI). We do not sign HIPAA Business Associate Agreements (BAAs). See [Terms, Health data](https://usefulapi.io/terms/#5-acceptable-use).

### How do I connect Canvas Medical to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Canvas Medical by UsefulAPI** and the URL `https://canvas-medical.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Canvas client secret**, **Canvas client id** and **Canvas instance (subdomain)**. Then turn on **Canvas Medical by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http canvas-medical https://canvas-medical.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/canvas-medical/#connect).

### How do I connect Canvas Medical to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Canvas Medical by UsefulAPI** and the URL `https://canvas-medical.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Canvas client secret**, **Canvas client id** and **Canvas instance (subdomain)**. Then install **Canvas Medical by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Canvas Medical MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Canvas client secret**, **Canvas client id** and **Canvas instance (subdomain)**. See [Before you connect](https://usefulapi.io/canvas-medical/#setup) for where to find them.

### Do I put my Canvas Medical key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Canvas client secret**, **Canvas client id** and **Canvas instance (subdomain)**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Canvas Medical credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Canvas Medical API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Canvas Medical.

### Can the AI change my Canvas Medical data?

All 4 Canvas Medical tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`canvas_medical_usage_status` is free). They do not change the limits of the Canvas Medical API, which still apply. Each subscription covers this Canvas Medical server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `canvas_medical_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `canvas_medical_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `canvas_medical_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Canvas Medical tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `canvas_medical_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Canvas Medical MCP server page](https://usefulapi.io/canvas-medical/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
