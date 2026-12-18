# Photon Health MCP server

> Read Photon Health patients, prescriptions, orders, pharmacies and medications; screen interactions. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Photon Health).

- Server URL: https://photon-health.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/photon-health/

## Connect Photon Health to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Photon Health by UsefulAPI, URL https://photon-health.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Photon%20Health%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fphoton-health.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http photon-health https://photon-health.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install photon-health@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Photon Health by UsefulAPI' https://photon-health.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add photon-health --url https://photon-health.usefulapi.io/mcp`, then `codex mcp login photon-health`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Photon Health by UsefulAPI, URL https://photon-health.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Photon Health by UsefulAPI, URL https://photon-health.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://photon-health.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Client ID**, **Client secret** and **Environment**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find the key pair in the Photon app → **Settings** (app.photon.health for production, app.neutron.health for the Neutron sandbox). Sandbox keys only work with Sandbox, production keys only with Production. Your credentials are used only to call the Photon API on your behalf and to derive a private account id; they are never shown to anyone.

## Example requests

- Show the most recent prescriptions for patient Jane Smith.
- Which pharmacy orders are still pending or being routed?
- Which mail-order pharmacies are available for prescriptions?
- Screen amoxicillin for interactions with patient Jane Smith's current medications.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per organization, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per organization, 100,000 tool calls / month
- Max: $95/mo · $950/yr per organization, 1,000,000 tool calls / month

Each paid plan covers this Photon Health server only.

## Tools (25)

### Read only (21)

- `photonhealth_list_patients`: List patients. List the organization's patients (id, external id, name, date of birth, sex, contact, address), optionally filtered by name. Photon GraphQL: patients.
- `photonhealth_get_patient`: Get a patient. Get one patient by Photon id, with allergies, medication history, preferred pharmacies, and their prescriptions and orders (ids + states). Photon GraphQL: patient.
- `photonhealth_list_prescriptions`: List prescriptions. List the organization's prescriptions, filterable by patient, prescriber and state (ACTIVE, EXPIRED, DEPLETED, CANCELED). Each has the medication, quantity, refills/fills remaining, directions, diagnoses and fills. Photon GraphQL: prescriptions.
- `photonhealth_get_prescription`: Get a prescription. Get one prescription by id: state, prescriber, patient, medication (with RxCUI/NDC codes), quantity, refills and fills remaining, days supply, directions, notes, diagnoses, dates and fills. Photon GraphQL: prescription.
- `photonhealth_list_orders`: List orders. List pharmacy orders, filterable by patient and state (ROUTING, PENDING, PLACED, COMPLETED, CANCELED, ERROR). Each has the pharmacy, delivery address, fulfillment (type, state, carrier, tracking number) and fills. Photon GraphQL: orders.
- `photonhealth_get_order`: Get an order. Get one order by id: state, patient, pharmacy, address, fulfillment status/tracking and its fills. Photon GraphQL: order.
- `photonhealth_get_fill`: Get a fill. Get one fill (a single dispensing of a prescription within an order) by id: state (SCHEDULED, NEW, SENT, CANCELED), requested/filled times, medication, prescription and order. Photon GraphQL: fill.
- `photonhealth_search_pharmacies`: Search pharmacies. Search pharmacies by name and/or near a location (latitude/longitude + radius in miles), by fulfillment type (PICK\_UP = retail, MAIL\_ORDER). Returns NPI, NCPDP, address, phone, fax. Photon GraphQL: pharmacies.
- `photonhealth_get_pharmacy`: Get a pharmacy. Get one pharmacy by Photon id: name, NPI, NCPDP, address, phone, fax and fulfillment types. Photon GraphQL: pharmacy.
- `photonhealth_search_medications`: Search medications. Search Photon's medication database by drug name (partial) or code (RxCUI, NDC or SKU). Returns DRUG-level concepts with RxCUI/NDC codes, schedule, controlled flag, strength and form; drill down with list\_medication\_products / list\_medication\_packages. Photon GraphQL: medications.
- `photonhealth_list_medication_products`: List medication products. List the prescribable products (strength + form) of a DRUG-level medication from search\_medications. Photon GraphQL: medicationProducts.
- `photonhealth_list_medication_packages`: List medication packages. List the packages (package NDCs) of a PRODUCT-level medication from list\_medication\_products. Photon GraphQL: medicationPackages.
- `photonhealth_get_medication_by_ndc`: Look up a medication by NDC. Find the medication matching a package NDC (11-digit National Drug Code). Photon GraphQL (clinical API): medicationFromNdc.
- `photonhealth_search_medical_equipment`: Search medical equipment. Search prescribable medical equipment/supplies (e.g. glucose test strips) by name. Photon GraphQL: medicalEquipment.
- `photonhealth_list_catalogs`: List catalogs. List the organization's treatment catalogs (the medications it prescribes) with their treatments and prescription templates. Photon GraphQL: catalogs.
- `photonhealth_get_catalog`: Get a catalog. Get one treatment catalog by id with its treatments and prescription templates (quantity, refills, days supply, directions). Photon GraphQL: catalog.
- `photonhealth_search_allergens`: Search allergens. Search Photon's allergen list by name (fuzzy), e.g. to map a patient's reported allergy to an allergen id/RxCUI. Photon GraphQL: allergens.
- `photonhealth_list_dispense_units`: List dispense units. List the dispense units Photon accepts on a prescription (e.g. Each, Milliliter, Tablet). Photon GraphQL: dispenseUnits.
- `photonhealth_get_organization`: Get the organization. Get the Photon organization these API keys belong to: id, name, type, NPI, address and contact details. Photon GraphQL (clinical API): organization.
- `photonhealth_list_users`: List users. List the organization's users (prescribers and staff): id, name, email, NPI, credentials and roles — use an id as prescriber\_id in list\_prescriptions. Photon GraphQL (clinical API): users.
- `photonhealth_screen_interactions`: Screen for drug interactions. Screen proposed medications for a patient against drug-drug and drug-allergy (and diagnosis) interactions, using the patient's allergies, medication history and existing prescriptions. READ-ONLY: nothing is written or prescribed. Returns alerts with type (DRUG, ALLERGEN, CONDITION), severity (MINOR, MODERATE, MAJOR), a description and the involved medications/allergens. Photon GraphQL (clinical API): prescriptionScreen.

### Your UsefulAPI plan (4)

- `photonhealth_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `photonhealth_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Photon Health tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `photonhealth_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Photon Health (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `photonhealth_cancel_subscription`: Cancel the paid plan. Cancel every paid Photon Health subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run photonhealth\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Photon Health in Claude or ChatGPT?

Find pharmacies by name or near a location. Look up a medication, its products and package codes. Review your treatment catalogs and prescription templates. Review users, organization, equipment and dispense units. See [what you can do](https://usefulapi.io/photon-health/#uses) for the details.

### Is this an official Photon Health product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Photon Health. The server calls the Photon Health API with your own Photon Health access, so it sees only the data that your account can see.

### Can I use this server with patient data (PHI)?

No. Do not use this server with protected health information (PHI). We do not sign HIPAA Business Associate Agreements (BAAs). See [Terms, Health data](https://usefulapi.io/terms/#5-acceptable-use).

### How do I connect Photon Health to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Photon Health by UsefulAPI** and the URL `https://photon-health.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Client ID**, **Client secret** and **Environment**. Then turn on **Photon Health by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http photon-health https://photon-health.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/photon-health/#connect).

### How do I connect Photon Health to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Photon Health by UsefulAPI** and the URL `https://photon-health.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Client ID**, **Client secret** and **Environment**. Then install **Photon Health by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Photon Health MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Client ID**, **Client secret** and **Environment**. See [Before you connect](https://usefulapi.io/photon-health/#setup) for where to find them.

### Do I put my Photon Health key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Client ID**, **Client secret** and **Environment**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Photon Health credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Photon Health API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Photon Health.

### Can the AI change my Photon Health data?

All 21 Photon Health tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`photonhealth_usage_status` is free). They do not change the limits of the Photon Health API, which still apply. Each subscription covers this Photon Health server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `photonhealth_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `photonhealth_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `photonhealth_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Photon Health tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `photonhealth_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Photon Health MCP server page](https://usefulapi.io/photon-health/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
