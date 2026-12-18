# Ploomes MCP server

> Read deals, contacts, tasks and orders; create, win or lose deals and log interactions in Ploomes. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Ploomes).

- Server URL: https://ploomes.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/ploomes/

## Connect Ploomes to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Ploomes by UsefulAPI, URL https://ploomes.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Ploomes%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fploomes.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http ploomes https://ploomes.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install ploomes@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Ploomes by UsefulAPI' https://ploomes.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add ploomes --url https://ploomes.usefulapi.io/mcp`, then `codex mcp login ploomes`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Ploomes by UsefulAPI, URL https://ploomes.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Ploomes by UsefulAPI, URL https://ploomes.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://ploomes.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Ploomes User-Key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Ploomes → **Administration → Integrations → Integration users**, open the user and copy the API key. Only an admin can create it. The key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which deals are open in the sales pipeline, and what is the total value?
- Create a deal for contact 4521 called 'Annual renewal' in the first stage.
- Show the tasks due this week that are not finished yet.
- Log a call note on deal 88 saying the customer asked for a revised quote.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Ploomes server only.

## Tools (32)

### Read only (20)

- `ploomes_get_account`: Get account. Get the Ploomes account that the User-Key belongs to: id, name, and enabled modules.
- `ploomes_list_contacts`: List contacts. Customers (contacts) of the account. Ploomes API: GET /Contacts. Page with top and skip (at most 100 per page).
- `ploomes_list_deals`: List deals. Deals (sales opportunities) in the sales base. Ploomes API: GET /Deals. Page with top and skip (at most 100 per page).
- `ploomes_list_deal_stages`: List deal stages. Stages of the sales pipelines. Ploomes API: GET /Deals@Stages. Page with top and skip (at most 100 per page).
- `ploomes_list_pipelines`: List pipelines. Sales pipelines (funnels). Ploomes API: GET /Deals@Pipelines. Page with top and skip (at most 100 per page).
- `ploomes_list_loss_reasons`: List loss reasons. Reasons used when a deal is lost. Ploomes API: GET /Deals@LossReasons. Page with top and skip (at most 100 per page).
- `ploomes_list_tasks`: List tasks. Tasks (to-dos and reminders) of the account. Ploomes API: GET /Tasks. Page with top and skip (at most 100 per page).
- `ploomes_list_task_types`: List task types. Task types. Ploomes API: GET /Tasks@Types. Page with top and skip (at most 100 per page).
- `ploomes_list_orders`: List orders. Orders of the account. Ploomes API: GET /Orders. Page with top and skip (at most 100 per page).
- `ploomes_list_quotes`: List quotes. Quotes (proposals) of the account. Ploomes API: GET /Quotes. Page with top and skip (at most 100 per page).
- `ploomes_list_products`: List products. Product catalog. Ploomes API: GET /Products. Page with top and skip (at most 100 per page).
- `ploomes_list_users`: List users. Users of the account. Ploomes API: GET /Users. Page with top and skip (at most 100 per page).
- `ploomes_list_teams`: List teams. Teams of the account. Ploomes API: GET /Teams. Page with top and skip (at most 100 per page).
- `ploomes_list_departments`: List departments. Departments of the account. Ploomes API: GET /Departments. Page with top and skip (at most 100 per page).
- `ploomes_list_interactions`: List interaction records. Interaction records (logged calls, emails, notes) on contacts and deals. Ploomes API: GET /InteractionRecords. Page with top and skip (at most 100 per page).
- `ploomes_list_tags`: List tags. Tags of the account. Ploomes API: GET /Tags. Page with top and skip (at most 100 per page).
- `ploomes_list_fields`: List custom fields. Custom field definitions. Their Key is used in OtherProperties. Ploomes API: GET /Fields. Page with top and skip (at most 100 per page).
- `ploomes_list_cities`: List cities. Cities catalog. Ploomes API: GET /Cities. Page with top and skip (at most 100 per page).
- `ploomes_list_currencies`: List currencies. Currencies. Ploomes API: GET /Currencies. Page with top and skip (at most 100 per page).
- `ploomes_list_documents`: List documents. Documents generated from proposals or templates. Ploomes API: GET /Documents. Page with top and skip (at most 100 per page).

### Changes data (8)

- `ploomes_create_contact`: Create a contact. Create a customer (contact) in the Ploomes account. Only the fields you set are sent.
- `ploomes_create_deal`: Create a deal. Create a deal (sales opportunity) for a contact in a sales stage.
- `ploomes_update_deal`: Update a deal. Change fields of one deal (title, value, stage, contact, custom fields). Only the fields you set are sent. Ploomes API: PATCH /Deals({Id}).
- `ploomes_win_deal`: Win a deal. Mark one deal as won. The deal must allow winning under its pipeline rules. Ploomes API: POST /Deals({Id})/Win.
- `ploomes_lose_deal`: Lose a deal. Mark one deal as lost with a loss reason (ids from ploomes\_list\_loss\_reasons). Ploomes API: POST /Deals({Id})/Lose.
- `ploomes_create_task`: Create a task. Create a task (to-do with a due date) linked to a contact.
- `ploomes_finish_task`: Finish a task. Mark one task as finished. Ploomes API: POST /Tasks({Id})/Finish.
- `ploomes_create_interaction`: Log an interaction. Log an interaction record (call, email, meeting or note) on a contact or a deal.

### Your UsefulAPI plan (4)

- `ploomes_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `ploomes_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Ploomes tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `ploomes_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Ploomes (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `ploomes_cancel_subscription`: Cancel the paid plan. Cancel every paid Ploomes subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run ploomes\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Ploomes in Claude or ChatGPT?

Review deals in a sales pipeline. Find a customer and the logged interactions. Review tasks and their types. Create a contact and a deal for it. Update, win or lose a deal, and log a call. See [what you can do](https://usefulapi.io/ploomes/#uses) for the details.

### Is this an official Ploomes product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Ploomes. The server calls the Ploomes API with your own Ploomes access, so it sees only the data that your account can see.

### How do I connect Ploomes to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Ploomes by UsefulAPI** and the URL `https://ploomes.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Ploomes User-Key**. Then turn on **Ploomes by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http ploomes https://ploomes.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/ploomes/#connect).

### How do I connect Ploomes to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Ploomes by UsefulAPI** and the URL `https://ploomes.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Ploomes User-Key**. Then install **Ploomes by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Ploomes MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Ploomes User-Key**. See [Before you connect](https://usefulapi.io/ploomes/#setup) for where to find it.

### Do I put my Ploomes key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Ploomes User-Key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Ploomes credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Ploomes API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Ploomes.

### Can the AI change my Ploomes data?

Yes, if you approve it. 8 of the 28 Ploomes tools can create or change data. The other 20 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`ploomes_usage_status` is free). They do not change the limits of the Ploomes API, which still apply. Each subscription covers this Ploomes server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `ploomes_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `ploomes_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `ploomes_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Ploomes tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `ploomes_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Ploomes MCP server page](https://usefulapi.io/ploomes/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
