# Wasi MCP server

> Search properties, clients and tasks; create and update clients and agenda tasks in Wasi. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Wasi).

- Server URL: https://wasi.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/wasi/

## Connect Wasi to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Wasi by UsefulAPI, URL https://wasi.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Wasi%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fwasi.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http wasi https://wasi.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install wasi@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Wasi by UsefulAPI' https://wasi.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add wasi --url https://wasi.usefulapi.io/mcp`, then `codex mcp login wasi`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Wasi by UsefulAPI, URL https://wasi.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Wasi by UsefulAPI, URL https://wasi.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://wasi.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **id_company (numeric company id)** and **wasi_token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In Wasi, open **Configuración / Ajustes generales**, find the **API de Wasi** section, and click **Generar token**. The API needs a Wasi **Pro** plan. Your values are used only to call the API on your behalf; they are never shown to anyone.

## Example requests

- Which properties do we have for rent in Armenia under 1,200 a month?
- Show the agenda tasks for this week and who each one is assigned to.
- Create a new client called Ana García with the phone number and the type buyer.
- Which clients are linked to property 1234?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Wasi server only.

## Tools (23)

### Read only (12)

- `wasi_search_properties`: Search properties. List properties (listings) in the Wasi account, with optional filters for sale, rent, transfer, type, location, price and bedrooms.
- `wasi_get_property`: Get property. Get one property with its full detail (price, location, features, images).
- `wasi_list_property_clients`: List clients of a property. List the clients linked to one property, with their relation type.
- `wasi_list_property_documents`: List property documents. List the documents attached to one property, grouped by category.
- `wasi_list_property_types`: List property types. List the property types the account can use (house, apartment, shop, and custom types).
- `wasi_search_clients`: Search clients. List the clients (contacts and leads) in the Wasi account.
- `wasi_get_client`: Get client. Get one client's contact details, status, origin and type.
- `wasi_list_client_properties`: List properties of a client. List the properties linked to one client, with the client's relation to each.
- `wasi_list_client_types`: List client types. List the client types (for example buyer, owner, seeking) that the account can assign.
- `wasi_list_tasks`: List agenda tasks. List agenda tasks (calls, meetings, follow-ups) assigned between two dates. Both dates are required.
- `wasi_get_task`: Get agenda task. Get one agenda task by its id and assigned date.
- `wasi_list_users`: List users. List the users (agents and administrators) of the Wasi account. Use their ids for assignments.

### Changes data (7)

- `wasi_create_client`: Create client. Create a client (contact or lead) in the Wasi account. Pass the Wasi field names in fields, for example first\_name, last\_name, email, phone, id\_client\_type.
- `wasi_update_client`: Update client. Update fields of one client. Send only the fields to change.
- `wasi_link_client_to_property`: Link client to property. Link a client to a property with a relation type (for example owner or buyer).
- `wasi_update_property`: Update property. Update fields of one property (price, status, agent, description). Send only the fields to change.
- `wasi_create_task`: Create agenda task. Create an agenda task (call, meeting, follow-up) for a user and optionally a client. Pass the Wasi field names in fields, for example subject, description, date, management\_type\_id, id\_user, id\_client.
- `wasi_update_task`: Update agenda task. Update fields of one agenda task. The task's assigned date is required to find it.
- `wasi_delete_task`: Delete agenda task. Delete one agenda task. This cannot be undone from the MCP server.

### Your UsefulAPI plan (4)

- `wasi_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `wasi_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Wasi tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `wasi_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Wasi (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `wasi_cancel_subscription`: Cancel the paid plan. Cancel every paid Wasi subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run wasi\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Wasi in Claude or ChatGPT?

Search listings for sale or rent. Read a client and the properties linked to it. Review the agenda for the week. Add a new client from a lead. Link a client to a property. Create a follow-up task for an agent. See [what you can do](https://usefulapi.io/wasi/#uses) for the details.

### Is this an official Wasi product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Wasi. The server calls the Wasi API with your own Wasi access, so it sees only the data that your account can see.

### How do I connect Wasi to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Wasi by UsefulAPI** and the URL `https://wasi.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **id_company (numeric company id)** and **wasi_token**. Then turn on **Wasi by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http wasi https://wasi.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/wasi/#connect).

### How do I connect Wasi to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Wasi by UsefulAPI** and the URL `https://wasi.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **id_company (numeric company id)** and **wasi_token**. Then install **Wasi by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Wasi MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **id_company (numeric company id)** and **wasi_token**. See [Before you connect](https://usefulapi.io/wasi/#setup) for where to find them.

### Do I put my Wasi key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **id_company (numeric company id)** and **wasi_token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Wasi credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Wasi API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Wasi.

### Can the AI change my Wasi data?

Yes, if you approve it. 7 of the 19 Wasi tools can create or change data. The other 12 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`wasi_usage_status` is free). They do not change the limits of the Wasi API, which still apply. Each subscription covers this Wasi server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `wasi_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `wasi_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `wasi_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Wasi tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `wasi_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Wasi MCP server page](https://usefulapi.io/wasi/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
