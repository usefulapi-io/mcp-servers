# Content Snare MCP server

> Read clients, requests and templates; create requests and clients; approve fields in Content Snare. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Content Snare).

- Server URL: https://content-snare.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/content-snare/

## Connect Content Snare to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Content Snare by UsefulAPI, URL https://content-snare.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Content%20Snare%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fcontent-snare.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http content-snare https://content-snare.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install content-snare@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Content Snare by UsefulAPI' https://content-snare.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add content-snare --url https://content-snare.usefulapi.io/mcp`, then `codex mcp login content-snare`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Content Snare by UsefulAPI, URL https://content-snare.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Content Snare by UsefulAPI, URL https://content-snare.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://content-snare.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Content Snare personal access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Content Snare → **Settings → Security → Personal Access Tokens** (an Admin, or an Editor if an Admin allows it). API access must be switched on for your account first (Settings → Integrations → API). The token acts as the person who created it. It starts with **cs_pat_**.

## Example requests

- Which requests are still waiting on clients, and when are they due?
- Show me every request for the client with the email jane@example.com.
- Approve all submitted fields on the onboarding request for Acme.
- Which request templates do we have, and which folder holds the 2026 audits?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Content Snare server only.

## Tools (29)

### Read only (14)

- `contentsnare_whoami`: Show the connected identity. Return the team member this token acts as, its credential type, scopes and expiry. Use it to check which Content Snare account is connected.
- `contentsnare_list_clients`: List clients. List clients (the people who must complete requests) with name, email, phone and company. Filter by search text or by exact email, name or phone.
- `contentsnare_get_client`: Get a client. Return one client by id.
- `contentsnare_list_client_companies`: List client companies. List client companies (organisations that clients belong to).
- `contentsnare_list_requests`: List requests. List requests (document collections sent to clients) with name, status, due date and progress. Filter by status or search text.
- `contentsnare_get_request`: Get a request. Return one request with its clients, pages, progress counts (done, approved, redo) and share link.
- `contentsnare_get_page`: Get a page. Return one page of a request with its sections and fields. Internal fields are included only when asked.
- `contentsnare_list_folders`: List folders. List folders that group requests.
- `contentsnare_list_request_templates`: List request templates. List request templates (reusable request blueprints). Use their ids with contentsnare\_create\_request.
- `contentsnare_list_communication_templates`: List communication templates. List communication schedules (reminder and email templates).
- `contentsnare_list_team_members`: List team members. List team members of the account (names, roles, emails).
- `contentsnare_get_team_member`: Get a team member. Return one team member by id.
- `contentsnare_list_webhooks`: List webhooks. List webhooks that send account events to an external URL.
- `contentsnare_get_webhook`: Get a webhook. Return one webhook by id.

### Changes data (11)

- `contentsnare_create_client`: Create a client. Create a client who can receive requests. Email and full name are required. Writes data in the account.
- `contentsnare_update_client`: Update a client. Change a client's name, email, phone or language. Only the fields you pass change.
- `contentsnare_delete_client`: Delete a client. Delete a client by id. This cannot be undone through the API.
- `contentsnare_create_request`: Create a request. Create a request from a request template (request\_template\_id) or as an empty request. Assign clients by id or email. Writes data in the account.
- `contentsnare_update_request`: Update a request. Change a request's name, due date, owner, folder, status or sharing options. Only the fields you pass change.
- `contentsnare_delete_request`: Delete a request. Delete a request and its pages, sections and answers. This cannot be undone through the API.
- `contentsnare_create_page`: Create a page. Add a page to a request, optionally from a page template.
- `contentsnare_submit_request_fields`: Submit all fields of a request. Mark every field of a request as submitted for team review.
- `contentsnare_approve_request_fields`: Approve all submitted fields of a request. Approve every submitted field of a request. Clients see the approval.
- `contentsnare_review_field`: Review a field. Set a field's review status: approved, done, redo (reject with a comment for the client) or todo (clear the review).
- `contentsnare_run_integration_actions`: Run integration actions of a request. Run the integration actions set on a request. These can send data to other apps the account connects.

### Your UsefulAPI plan (4)

- `contentsnare_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `contentsnare_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Content Snare tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `contentsnare_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Content Snare (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `contentsnare_cancel_subscription`: Cancel the paid plan. Cancel every paid Content Snare subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run contentsnare\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Content Snare in Claude or ChatGPT?

Find requests that wait on clients. Look up a client and their requests. Check templates and folders before a request. Approve a client's submitted fields. Create a client and a request from a template. See [what you can do](https://usefulapi.io/content-snare/#uses) for the details.

### Is this an official Content Snare product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Content Snare. The server calls the Content Snare API with your own Content Snare access, so it sees only the data that your account can see.

### How do I connect Content Snare to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Content Snare by UsefulAPI** and the URL `https://content-snare.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Content Snare personal access token**. Then turn on **Content Snare by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http content-snare https://content-snare.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/content-snare/#connect).

### How do I connect Content Snare to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Content Snare by UsefulAPI** and the URL `https://content-snare.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Content Snare personal access token**. Then install **Content Snare by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Content Snare MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Content Snare personal access token**. See [Before you connect](https://usefulapi.io/content-snare/#setup) for where to find it.

### Do I put my Content Snare key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Content Snare personal access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Content Snare credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Content Snare API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Content Snare.

### Can the AI change my Content Snare data?

Yes, if you approve it. 11 of the 25 Content Snare tools can create or change data. The other 14 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`contentsnare_usage_status` is free). They do not change the limits of the Content Snare API, which still apply. Each subscription covers this Content Snare server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `contentsnare_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `contentsnare_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `contentsnare_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Content Snare tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `contentsnare_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Content Snare MCP server page](https://usefulapi.io/content-snare/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
