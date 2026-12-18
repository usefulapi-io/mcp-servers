# Revamp CRM MCP server

> Read Revamp CRM contacts, deals, notes and orders; create and update contacts, deals and notes. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Revamp CRM).

- Server URL: https://revamp-crm.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/revamp-crm/

## Connect Revamp CRM to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Revamp CRM by UsefulAPI, URL https://revamp-crm.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Revamp%20CRM%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Frevamp-crm.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http revamp-crm https://revamp-crm.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install revamp-crm@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Revamp CRM by UsefulAPI' https://revamp-crm.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add revamp-crm --url https://revamp-crm.usefulapi.io/mcp`, then `codex mcp login revamp-crm`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Revamp CRM by UsefulAPI, URL https://revamp-crm.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Revamp CRM by UsefulAPI, URL https://revamp-crm.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://revamp-crm.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Revamp CRM email** and **Revamp CRM API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Revamp CRM's API signs in with your account email and API key (never the account password). The key acts with that user's permissions; a dedicated user makes its activity easy to track. Your credentials are used only to call the Revamp CRM API on your behalf; they are never shown to anyone.

## Example requests

- Which open deals are expected to close this month, and what are they worth?
- Find the contact with email anna@example.com and show her deals and last order.
- Add a note to deal 66a1f0c2: customer wants a revised quote by Friday.
- Create a contact for Jan Novak at Acme Ltd, tag him 'webinar' and put him in my first contact stage.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Revamp CRM server only.

## Tools (23)

### Read only (13)

- `revampcrm_get_current_user`: Get current user. The Revamp CRM user the credentials belong to: id, name, email and role. Use the id as owner\_user\_id / assigned\_user\_id.
- `revampcrm_list_contact_stages`: List contact stages. The contact (lead) stage names configured in the account, in order. Use them as contact\_stage filters and values.
- `revampcrm_list_deal_currencies`: List deal currencies. The currencies that deals in this account can use (name, value, symbol).
- `revampcrm_list_custom_fields`: List contact custom fields. The contact custom fields defined in the account: CustomFieldName (the property name, e.g. CustomField3), DisplayName, Type and list options. Read this to interpret CustomFieldN values on contacts and to set them.
- `revampcrm_list_contacts`: List or search contacts. Search and list contacts (people and organizations), newest filters first. With no filter it lists all contacts. Each item has name, organization, email/phone (ContactInfo), tags, stage, owner, last-contacted info and e-commerce order summary. resultsInfo carries totalCount and hasNext/nextIndex: pass nextIndex as `page` for the next page.
- `revampcrm_get_contact`: Get contact. One contact by id with full details: contact info, address, tags, stage, custom fields, owner, previous/next task, deal totals (won/lost/open per currency), e-commerce order summary and order details.
- `revampcrm_list_contact_deals`: List a contact's deals. All deals of one contact (name, stage, status, value, currency, expected closing date, owner).
- `revampcrm_list_deals`: List deals. List deals with optional filters (status, pipeline, owner, contact, currency, created / expected-closing / closed date ranges). Each deal has name, stage, status, value, probability, forecasted sale, expected closing date, contact, owner and tags. The deal endpoints have no paging: the reply is cut to `limit` and says how many matched.
- `revampcrm_search_deals`: Search deals. Search deals by name, status, stage, contact, owner, pipeline, product, sales region or deal source (text match as Revamp CRM defines it). Revamp CRM applies `limit` itself and gives no total: may\_have\_more is true when a full page came back.
- `revampcrm_list_deals_by_stage`: List deals grouped by stage. The deal pipeline board: deals grouped by stage (with the stage names in CurrentStages). Same filters as revampcrm\_list\_deals. At most `limit` deals are shown per stage.
- `revampcrm_get_note`: Get note. One note or timeline entry by id: text/message, type, author, related contact and deal, created date.
- `revampcrm_get_order`: Get e-commerce order. One synced e-commerce order (Shopify, WooCommerce, BigCommerce ...) by the store's own order id: totals, tax, discount, shipping, financial and shipping status, line items and customer. Needs the provider name and store name exactly as Revamp CRM stores them (see ExternalProviders / Shop on a contact).
- `revampcrm_count_orders`: Count e-commerce orders. How many orders Revamp CRM has synced for one store.

### Changes data (6)

- `revampcrm_create_contact`: Create contact. WRITE: create a new contact (person or organization) in the Revamp CRM account. It does not email or message the contact. Search first (revampcrm\_list\_contacts with keyword/email) so you do not create a duplicate: this tool does not check. Returns Revamp CRM's import result (status, message, the new id in ImportingIntoId).
- `revampcrm_update_contact`: Update contact. WRITE: change fields of an existing contact. Only the fields you pass change: the tool reads the stored contact first and sends it back with your changes (Revamp CRM's update replaces the whole record). `tags` replaces the contact's tags; passing a field overwrites its old value. It does not email or message the contact.
- `revampcrm_create_deal`: Create deal. WRITE: create a new deal (opportunity) in the Revamp CRM account, optionally linked to a contact. It does not message anyone. Use revampcrm\_list\_deals\_by\_stage (CurrentStages) for valid stage names and revampcrm\_list\_deal\_currencies for currencies.
- `revampcrm_add_note`: Add note to a contact or deal. WRITE: add a note to a contact or a deal timeline in Revamp CRM. It is an internal note: nothing is sent to the contact. Adding twice creates two notes.
- `revampcrm_mark_deal_won`: Mark deal won. WRITE: mark a deal as Won in Revamp CRM (its status changes and it counts in won-deal reports). It does not message the contact. Check the deal first with revampcrm\_search\_deals.
- `revampcrm_mark_deal_lost`: Mark deal lost. WRITE: mark a deal as Lost in Revamp CRM with a reason (its status changes and it counts in lost-deal reports). It does not message the contact. Check the deal first with revampcrm\_search\_deals.

### Your UsefulAPI plan (4)

- `revampcrm_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `revampcrm_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Revamp CRM tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `revampcrm_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Revamp CRM (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `revampcrm_cancel_subscription`: Cancel the paid plan. Cancel every paid Revamp CRM subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run revampcrm\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Revamp CRM in Claude or ChatGPT?

See open deals by stage and value. Find a contact with their deals and orders. Check synced e-commerce orders. Add or update a contact. Create a deal and add a note. Mark a deal won or lost. See [what you can do](https://usefulapi.io/revamp-crm/#uses) for the details.

### Is this an official Revamp CRM product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Revamp CRM. The server calls the Revamp CRM API with your own Revamp CRM access, so it sees only the data that your account can see.

### How do I connect Revamp CRM to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Revamp CRM by UsefulAPI** and the URL `https://revamp-crm.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Revamp CRM email** and **Revamp CRM API key**. Then turn on **Revamp CRM by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http revamp-crm https://revamp-crm.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/revamp-crm/#connect).

### How do I connect Revamp CRM to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Revamp CRM by UsefulAPI** and the URL `https://revamp-crm.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Revamp CRM email** and **Revamp CRM API key**. Then install **Revamp CRM by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Revamp CRM MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Revamp CRM email** and **Revamp CRM API key**. See [Before you connect](https://usefulapi.io/revamp-crm/#setup) for where to find them.

### Do I put my Revamp CRM key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Revamp CRM email** and **Revamp CRM API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Revamp CRM credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Revamp CRM API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Revamp CRM.

### Can the AI change my Revamp CRM data?

Yes, if you approve it. 6 of the 19 Revamp CRM tools can create or change data. The other 13 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`revampcrm_usage_status` is free). They do not change the limits of the Revamp CRM API, which still apply. Each subscription covers this Revamp CRM server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `revampcrm_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `revampcrm_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `revampcrm_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Revamp CRM tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `revampcrm_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Revamp CRM MCP server page](https://usefulapi.io/revamp-crm/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
