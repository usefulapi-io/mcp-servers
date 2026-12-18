# Offorte MCP server

> Read proposals and catalog, and create or update draft proposals and contacts in Offorte. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Offorte).

- Server URL: https://offorte.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/offorte/

## Connect Offorte to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Offorte by UsefulAPI, URL https://offorte.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Offorte%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fofforte.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http offorte https://offorte.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install offorte@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Offorte by UsefulAPI' https://offorte.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add offorte --url https://offorte.usefulapi.io/mcp`, then `codex mcp login offorte`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Offorte by UsefulAPI, URL https://offorte.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Offorte by UsefulAPI, URL https://offorte.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://offorte.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Offorte account name** and **Offorte API key (V2, starts with ofk_)**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the key in Offorte → **Settings → Integrations & API → API tab**. Use a V2 key (it starts with `ofk_`). Your key is used only to call the Offorte API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which proposals are still open, and when were they last changed?
- Find the organisation Northwind in our contacts and list its people.
- Create a draft proposal for the Northwind contact with our standard templates.
- Which products are in our catalog directory, and which VAT group does each use?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Offorte server only.

## Tools (25)

### Read only (17)

- `offorte_get_account_users`: Get account users. List the users of the Offorte account. Use their ids as account\_user\_id when you create or update a proposal.
- `offorte_get_automation_sets`: Get automation sets. List the automation sets. Use an id as automations\_set\_id when you create a proposal.
- `offorte_get_proposal_templates`: Get proposal templates. List the favourite proposal templates. Use an id as proposal\_template\_id when you create a proposal.
- `offorte_get_design_templates`: Get design templates. List the design templates. Use an id as design\_template\_id when you create a proposal.
- `offorte_get_text_templates`: Get text templates. List the language text templates. Use an id as text\_template\_id when you create a proposal.
- `offorte_get_email_templates`: Get email templates. List the email templates that Offorte uses when a proposal is sent.
- `offorte_get_tags`: Get tags. List the existing tags of the account.
- `offorte_get_vat_groups`: Get VAT groups. List the VAT groups that products use.
- `offorte_list_proposals`: List proposals. List proposals by status (edit, open, won, lost, closed), 50 per page. Give directory\_id to list one directory only. Without it, the list holds every proposal of that status.
- `offorte_search_proposals`: Search proposals. Search proposals by text, in all statuses. The status is not used for a search.
- `offorte_get_proposal_details`: Get proposal details. Get all details of one proposal, including its price tables with their rows.
- `offorte_get_proposal_directories`: Get proposal directories. List the proposal directories, grouped by status. Use their ids as directory\_id.
- `offorte_search_contact_organisations`: Search contact organisations. Search the organisations in the contacts by name.
- `offorte_search_contact_people`: Search contact people. Search the people in the contacts by name.
- `offorte_get_contact_details`: Get contact details. Get all details of one contact (an organisation or a person), by id.
- `offorte_get_product_directories`: Get product directories. List the product directories of the catalog. Use their ids with offorte\_get\_products.
- `offorte_get_products`: Get products. List the products of one product directory.

### Changes data (4)

- `offorte_create_contact`: Create contact. Create a contact: an organisation or a person. Only the fields you send are set. Nothing is sent to the contact.
- `offorte_create_contact_person`: Create contact person. Add a person to an existing organisation contact. Nothing is sent to the person.
- `offorte_create_proposal`: Create proposal. Create a new proposal in edit status (a draft). It is not sent. Get the template ids first with the template tools.
- `offorte_update_proposal`: Update proposal. Change a proposal: name, owner, contact, receivers or templates. Only the fields you send change. A new contact\_id resets the receivers unless you also send contact\_people. Won and lost proposals cannot be changed. Nothing is sent.

### Your UsefulAPI plan (4)

- `offorte_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `offorte_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Offorte tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `offorte_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Offorte (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `offorte_cancel_subscription`: Cancel the paid plan. Cancel every paid Offorte subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run offorte\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Offorte in Claude or ChatGPT?

Review open and won proposals. Find a contact and read its details. Check products and VAT groups in the catalog. Create a draft proposal from a template. Create a contact and add a person to it. Change the receivers or owner of a proposal. See [what you can do](https://usefulapi.io/offorte/#uses) for the details.

### Is this an official Offorte product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Offorte. The server calls the Offorte API with your own Offorte access, so it sees only the data that your account can see.

### How do I connect Offorte to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Offorte by UsefulAPI** and the URL `https://offorte.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Offorte account name** and **Offorte API key (V2, starts with ofk_)**. Then turn on **Offorte by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http offorte https://offorte.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/offorte/#connect).

### How do I connect Offorte to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Offorte by UsefulAPI** and the URL `https://offorte.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Offorte account name** and **Offorte API key (V2, starts with ofk_)**. Then install **Offorte by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Offorte MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Offorte account name** and **Offorte API key (V2, starts with ofk_)**. See [Before you connect](https://usefulapi.io/offorte/#setup) for where to find them.

### Do I put my Offorte key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Offorte account name** and **Offorte API key (V2, starts with ofk_)**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Offorte credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Offorte API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Offorte.

### Can the AI change my Offorte data?

Yes, if you approve it. 4 of the 21 Offorte tools can create or change data. The other 17 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`offorte_usage_status` is free). They do not change the limits of the Offorte API, which still apply. Each subscription covers this Offorte server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `offorte_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `offorte_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `offorte_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Offorte tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `offorte_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Offorte MCP server page](https://usefulapi.io/offorte/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
