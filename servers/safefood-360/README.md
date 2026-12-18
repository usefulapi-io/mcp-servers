# Safefood 360 MCP server

> Read Safefood 360 documents, complaints, suppliers, materials; create complaints, update documents. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Safefood 360).

- Server URL: https://safefood-360.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/safefood-360/

## Connect Safefood 360 to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Safefood 360 by UsefulAPI, URL https://safefood-360.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Safefood%20360%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsafefood-360.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http safefood-360 https://safefood-360.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install safefood-360@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Safefood 360 by UsefulAPI' https://safefood-360.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add safefood-360 --url https://safefood-360.usefulapi.io/mcp`, then `codex mcp login safefood-360`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Safefood 360 by UsefulAPI, URL https://safefood-360.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Safefood 360 by UsefulAPI, URL https://safefood-360.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://safefood-360.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **API subscription key**, **Safefood 360 site id**, **Safefood 360 user email** and **Safefood 360 user password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Safefood 360 (Ideagen Food & Beverage) gives its API to customers through [developers.safefood360.com](https://developers.safefood360.com/): sign up there, subscribe to a product (access is approved by Safefood 360) and copy the **primary key** from your profile. The API signs in with a user's email and password plus the site id, so create a **dedicated user** for this connection with only the permissions you want to give. The password cannot contain a colon. Everything is stored encrypted and used only to call the Safefood 360 API on your behalf; it is never shown to anyone. The Trial product allows 5 calls per minute and 100 per week; each question uses two or more calls.

## Example requests

- Which controlled documents are due for review in the next 30 days?
- List the complaints received this month, newest first.
- Show all suppliers that are not approved yet.
- Which materials in the site are archived?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Safefood 360 server only.

## Tools (21)

### Read only (14)

- `safefood360_list_documents`: List documents. List controlled documents of the Safefood 360 site (title, description, version, folder, responsible person, review/approval workflow, created/modified). Supports OData $filter, $orderby, $top, $skip and $count.
- `safefood360_get_document`: Get document. One controlled document by its identifier: title, description, version, folder, responsible person and workflow.
- `safefood360_list_document_reviews`: List document reviews. List document reviews (the periodic review records of controlled documents). Supports OData $filter, $orderby, $top, $skip and $count; use it to find reviews that are due or overdue.
- `safefood360_get_document_review`: Get document review. One document review by its review number.
- `safefood360_list_complaints`: List complaints. List customer complaints (number, name, risk, date, company, source, contact person, product/material, description, created/modified). Supports OData $filter, $orderby, $top, $skip and $count.
- `safefood360_get_complaint`: Get complaint. One complaint by its id (GUID).
- `safefood360_list_suppliers`: List suppliers. List suppliers (name, code, addresses, contacts, approval status, risk, establishment numbers). Paged with start\_index and limit; the reply carries recordCount and next\_start\_index.
- `safefood360_get_supplier`: Get supplier. One supplier by its external id.
- `safefood360_list_materials`: List materials. List materials/ingredients (name, our code, supplier code, description, category, countries of origin, risk, archived flag). Paged with start\_index and limit; the reply carries recordCount and next\_start\_index.
- `safefood360_get_material`: Get material. One material by its external id.
- `safefood360_get_customer`: Get customer. One customer by its identifier (name, addresses, phone, notes). The vendor offers no customer list.
- `safefood360_get_employee`: Get employee. One employee record by its identifier (training/HR master data of the site). Contains personal data: use it only for the question asked. The vendor offers no employee list.
- `safefood360_get_final_product`: Get final product. One final (finished) product by its identifier: name, folder, categories, barcode, specifications and the materials it is made of. The vendor offers no final-product list.
- `safefood360_get_batching_record`: Get batching record. One batching (traceability) record by its id (GUID).

### Changes data (3)

- `safefood360_update_document`: Update document. WRITE: change the title, description and/or folder of a controlled document in Safefood 360 (JSON patch; fields you leave out stay as they are). It does not publish a new version or change the review workflow. Returns the updated document.
- `safefood360_update_customer`: Update customer. WRITE: change the name, phone, mobile and/or notes of a customer in Safefood 360 (JSON patch of those fields; others stay as they are). notes REPLACES the existing notes.
- `safefood360_create_complaint`: Create complaint. WRITE: record a NEW complaint in Safefood 360 (it may trigger the site's complaint workflow and notifications). Not idempotent: calling it twice creates two complaints. Safefood 360 validates the fields (ids such as source, company and recorded\_by are GUIDs from your site's lists) and rejects a request that lacks required ones.

### Your UsefulAPI plan (4)

- `safefood360_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `safefood360_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Safefood 360 (Ideagen Food & Beverage) tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `safefood360_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Safefood 360 (Ideagen Food & Beverage) (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `safefood360_cancel_subscription`: Cancel the paid plan. Cancel every paid Safefood 360 (Ideagen Food & Beverage) subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run safefood360\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Safefood 360 in Claude or ChatGPT?

Find document reviews that are due or overdue. Review customer complaints. Check suppliers by approval status and risk. Review materials and a known finished product. Record a new customer complaint. Update a document or a customer record. See [what you can do](https://usefulapi.io/safefood-360/#uses) for the details.

### Is this an official Safefood 360 product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Safefood 360. The server calls the Safefood 360 API with your own Safefood 360 access, so it sees only the data that your account can see.

### How do I connect Safefood 360 to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Safefood 360 by UsefulAPI** and the URL `https://safefood-360.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **API subscription key**, **Safefood 360 site id**, **Safefood 360 user email** and **Safefood 360 user password**. Then turn on **Safefood 360 by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http safefood-360 https://safefood-360.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/safefood-360/#connect).

### How do I connect Safefood 360 to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Safefood 360 by UsefulAPI** and the URL `https://safefood-360.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **API subscription key**, **Safefood 360 site id**, **Safefood 360 user email** and **Safefood 360 user password**. Then install **Safefood 360 by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Safefood 360 MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **API subscription key**, **Safefood 360 site id**, **Safefood 360 user email** and **Safefood 360 user password**. See [Before you connect](https://usefulapi.io/safefood-360/#setup) for where to find them.

### Do I put my Safefood 360 key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **API subscription key**, **Safefood 360 site id**, **Safefood 360 user email** and **Safefood 360 user password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Safefood 360 credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Safefood 360 API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Safefood 360.

### Can the AI change my Safefood 360 data?

Yes, if you approve it. 3 of the 17 Safefood 360 tools can create or change data. The other 14 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`safefood360_usage_status` is free). They do not change the limits of the Safefood 360 API, which still apply. Each subscription covers this Safefood 360 server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `safefood360_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `safefood360_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `safefood360_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Safefood 360 tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `safefood360_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Safefood 360 MCP server page](https://usefulapi.io/safefood-360/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
