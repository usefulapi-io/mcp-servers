# Trustmary MCP server

> Read surveys, responses and webhooks; create or update contacts and import answers in Trustmary. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Trustmary).

- Server URL: https://trustmary.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/trustmary/

## Connect Trustmary to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Trustmary by UsefulAPI, URL https://trustmary.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Trustmary%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ftrustmary.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http trustmary https://trustmary.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install trustmary@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Trustmary by UsefulAPI' https://trustmary.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add trustmary --url https://trustmary.usefulapi.io/mcp`, then `codex mcp login trustmary`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Trustmary by UsefulAPI, URL https://trustmary.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Trustmary by UsefulAPI, URL https://trustmary.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://trustmary.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Trustmary API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Use the API key from your Trustmary account. It is sent only to the Trustmary API to check the key and to make calls for you; it is never shown to anyone.

## Example requests

- Which review sources do we have connected, and what are they called?
- List the responses to our latest customer survey, newest first.
- Add jane@example.com as a customer contact with her company name.
- Show me the webhooks we have set up and an example of the payload they receive.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Trustmary server only.

## Tools (27)

### Read only (18)

- `trustmary_test_api_key`: Test the API key. Check that the Trustmary API key works. Returns the organization id, organization name and key name.
- `trustmary_list_contacts`: List contacts. List contacts of the organization. Filter by e-mail address, or set includeAll to include all contacts.
- `trustmary_list_contact_lists`: List contact lists. List the contact lists of the organization. Use the list ids with the contact tools.
- `trustmary_list_surveys`: List surveys. List the surveys of the organization, filterable by type (customer or employee).
- `trustmary_get_survey`: Get a survey. Get one survey by id.
- `trustmary_list_survey_responses`: List survey responses. List the responses to a survey, newest or oldest first. Use offset and limit to page through them.
- `trustmary_get_survey_import_fields`: Get survey import fields. List the fields a survey accepts for imported answers, with their types.
- `trustmary_list_import_sources`: List import sources. List the import sources the organization can use for survey answer imports.
- `trustmary_get_import_source`: Get an import source. Get one import source by id.
- `trustmary_list_embeds`: List embeds. List the embeds owned by the API key holder.
- `trustmary_list_widgets`: List widgets. List the widgets owned by the API key holder.
- `trustmary_list_experiments`: List experiments. List the experiments owned by the API key holder.
- `trustmary_list_webhooks`: List webhooks. List the webhooks of the organization.
- `trustmary_get_webhook_example`: Get a webhook example payload. Get an example of the payload Trustmary sends to a webhook.
- `trustmary_list_review_connections`: List review connections. List the review connections of the organization (the review sources that feed reviews in).
- `trustmary_get_review_connection`: Get a review connection. Get one review connection by its id or slug.
- `trustmary_list_custom_fields`: List custom fields. List the custom fields of the organization, optionally for one entity (for example contacts).
- `trustmary_get_custom_field`: Get a custom field. Get one custom field by id.

### Changes data (5)

- `trustmary_upsert_contact`: Create or update a contact. Create a contact, or update it when a contact with the same e-mail address exists. This does not add the contact to a list, so no survey invite is sent.
- `trustmary_import_survey_answers`: Import survey answers. Import answer rows into a survey from another system. Each row needs external\_id (an idempotency key: a repeated external\_id updates that row) and created\_at. Needs the survey-answers import feature on the organization.
- `trustmary_create_webhook`: Create a webhook. Create a webhook that sends Trustmary events to a URL you control. Events and their payloads include customer data.
- `trustmary_create_review_connection`: Create a review connection. Create a review connection. Give targetUrl (a review page URL), or source and targetId (with targetUrl), or search (a Google Places search).
- `trustmary_update_review_connection`: Update a review connection. Change the slug or the title of a review connection.

### Your UsefulAPI plan (4)

- `trustmary_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `trustmary_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Trustmary tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `trustmary_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Trustmary (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `trustmary_cancel_subscription`: Cancel the paid plan. Cancel every paid Trustmary subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run trustmary\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Trustmary in Claude or ChatGPT?

Check the connected review sources. Read the responses to a survey. Look up or create a customer contact. Import survey answers from another system. Set up a webhook to a URL you control. See [what you can do](https://usefulapi.io/trustmary/#uses) for the details.

### Is this an official Trustmary product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Trustmary. The server calls the Trustmary API with your own Trustmary access, so it sees only the data that your account can see.

### How do I connect Trustmary to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Trustmary by UsefulAPI** and the URL `https://trustmary.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Trustmary API key**. Then turn on **Trustmary by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http trustmary https://trustmary.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/trustmary/#connect).

### How do I connect Trustmary to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Trustmary by UsefulAPI** and the URL `https://trustmary.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Trustmary API key**. Then install **Trustmary by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Trustmary MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Trustmary API key**. See [Before you connect](https://usefulapi.io/trustmary/#setup) for where to find it.

### Do I put my Trustmary key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Trustmary API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Trustmary credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Trustmary API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Trustmary.

### Can the AI change my Trustmary data?

Yes, if you approve it. 5 of the 23 Trustmary tools can create or change data. The other 18 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`trustmary_usage_status` is free). They do not change the limits of the Trustmary API, which still apply. Each subscription covers this Trustmary server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `trustmary_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `trustmary_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `trustmary_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Trustmary tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `trustmary_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Trustmary MCP server page](https://usefulapi.io/trustmary/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
