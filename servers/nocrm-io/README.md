# noCRM.io MCP server

> Read noCRM.io leads, pipeline steps, comments and client folders; create, update and assign leads. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by noCRM.io).

- Server URL: https://nocrm-io.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/nocrm-io/

## Connect noCRM.io to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name noCRM.io by UsefulAPI, URL https://nocrm-io.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=noCRM.io%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fnocrm-io.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http nocrm-io https://nocrm-io.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install nocrm-io@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'noCRM.io by UsefulAPI' https://nocrm-io.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add nocrm-io --url https://nocrm-io.usefulapi.io/mcp`, then `codex mcp login nocrm-io`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name noCRM.io by UsefulAPI, URL https://nocrm-io.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name noCRM.io by UsefulAPI, URL https://nocrm-io.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://nocrm-io.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **noCRM.io account** and **noCRM.io API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In noCRM.io open the **Admin** section, **Integrations → API**, and generate a key (admins only). The account name is the first part of your address: `acme` for `https://acme.nocrm.io`. The key acts with admin rights on that account and is used only to call the noCRM.io API on your behalf; it is never shown to anyone. noCRM.io allows 2000 API requests per day per account.

## Example requests

- Which of my leads are still open in the Proposal step, and what are they worth?
- Show the history of lead 8113 and list its comments.
- Count logged activities by user and outcome on leads 8113 and 8114 for last week in Europe/Prague; exclude activities without a lead.
- Create a lead for Acme Corp with John Doe's email and assign it to Stephanie.
- Mark lead 8113 as won with an amount of 4,500 and add a note that the contract is signed.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this noCRM.io server only.

## Tools (29)

### Read only (19)

- `nocrm_list_leads`: List leads. List or search sales leads (noCRM.io's opportunities), newest first by default, with title, pipeline step, status, amount, probability, tags, owner, next reminder and the contact details in the description. Filter by status, step (names or ids, not mixed), owner, tags, email, starred or a date range. Unassigned leads are excluded unless include\_unassigned is true.
- `nocrm_list_unassigned_leads`: List unassigned leads. Leads that have no owner yet (for example web-form or API leads waiting to be handed to a salesperson).
- `nocrm_get_lead`: Get lead. One lead by id: title, step, status, amount, probability, tags, owner, client folder, team, reminder, and the full description with the contact's details.
- `nocrm_list_lead_comments`: List lead comments. The comments (notes, logged calls/meetings/emails) on a lead, newest first by default. Paged: 25 per call by default (limit 1-100); pass next\_offset as offset for the next page.
- `nocrm_summarize_lead_activities`: Summarize activities on selected leads. Count logged activity comments by their author and activity type/outcome for 1–20 selected leads in an inclusive date range. Choose a reporting time zone (default UTC) and optionally user ids. Calls GET /activities once and GET /leads/{id}/comments once per lead, up to 21 vendor requests before retries. Parent grouping combines outcomes such as answered/unanswered under Call without double counting. This is a lead-scoped report: excludes activities without a lead, other leads, ordinary notes and reminders; it cannot reproduce account-wide Statistics \> Activity. Use noCRM's Team's activity export for that report. Unknown activity ids remain in the counts with a null name. A failed or malformed source returns an error, never partial totals. Report: on the Free plan each list shows only its first 5 rows; Pro, Pro+ and Max show every row.
- `nocrm_list_lead_history`: List lead history. The timeline of a lead: creation, assignments, step and status changes, amount changes, comments and emails sent, with who did it and when. Filter by date range, action type or user.
- `nocrm_get_lead_duplicates`: Find duplicate leads. Leads that noCRM.io detects as possible duplicates of this lead (same email or key field).
- `nocrm_list_lead_attachments`: List lead attachments. File attachments on a lead (names, ids, sizes, links).
- `nocrm_list_follow_ups`: List post-sales follow-ups. Post-sales processes (task checklists created from a template) of one lead OR of one user. Needs lead\_id or user\_id. Post-sales is a higher-edition feature (HTTP 403 otherwise).
- `nocrm_list_pipelines`: List pipelines. The sales pipelines of the account (one unless the multiple-pipelines feature is on).
- `nocrm_list_steps`: List pipeline steps. The steps (stages) of the sales pipeline in order, with ids, positions and their pipeline. Use the ids or names when filtering leads or moving a lead.
- `nocrm_list_users`: List users. The users (salespeople) of the account with name, email, phone, role (admin or not) and whether they are active or deactivated. Deleted users are included, flagged is\_disabled.
- `nocrm_get_user`: Get user. One user by id or email address.
- `nocrm_list_teams`: List teams. Sales teams with their members and who manages each. The Teams feature must be on in the account (HTTP 403 otherwise).
- `nocrm_list_client_folders`: List client folders. Client folders (accounts that group several leads), ordered by name by default.
- `nocrm_get_client_folder`: Get client folder. One client folder by id, with its contact fields and owner.
- `nocrm_list_activities`: List activity types. The activity types (call, email, meeting and their outcomes) that can be set on a comment or reminder.
- `nocrm_list_predefined_tags`: List predefined tags. The account's predefined tags (admin keys only; an HTTP 401 unauthorized\_non\_admin means the key lacks rights).
- `nocrm_list_fields`: List custom fields. The custom fields defined for leads or client folders.

### Changes data (6)

- `nocrm_create_lead`: Create lead. WRITE: create a new lead. The description holds the contact's details, one 'Label: value' per line (for example 'Firstname: Ada', 'Email: ada@example.com', 'Phone: ...'); noCRM.io reads those lines. Without user\_id the lead is created unassigned; a pipeline step can only be set when the lead is assigned. Not idempotent: calling twice creates two leads.
- `nocrm_update_lead`: Update lead. WRITE: change a lead: title, status (won, lost, cancelled, todo or standby), pipeline step, amount, probability, star, estimated closing date, tags (replaces the lead's tag list), or append text to the description (existing description text is never replaced). Moving to standby needs remind\_date. Only the fields you pass change.
- `nocrm_assign_lead`: Assign lead. WRITE: assign a lead to a user (id or email), replacing its current owner. The owner may get a notification from noCRM.io.
- `nocrm_add_lead_comment`: Add lead comment. WRITE: add a comment (an internal note) to a lead, optionally typed as an activity such as a call or meeting. It is visible to the lead's team in noCRM.io and sends nothing to the customer. Not idempotent.
- `nocrm_create_client_folder`: Create client folder. WRITE: create a client folder (an account that groups leads). Not idempotent.
- `nocrm_add_lead_to_client_folder`: Add lead to client folder. WRITE: file a lead under a client folder.

### Your UsefulAPI plan (4)

- `nocrm_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `nocrm_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the noCRM.io tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `nocrm_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for noCRM.io (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `nocrm_cancel_subscription`: Cancel the paid plan. Cancel every paid noCRM.io subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run nocrm\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with noCRM.io in Claude or ChatGPT?

List open leads in a pipeline step. Read the history and comments of a lead. Find unassigned and duplicate leads. Create a lead and assign it. Update a lead and add a comment. Group leads in client folders. See [what you can do](https://usefulapi.io/nocrm-io/#uses) for the details.

### Is this an official noCRM.io product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by noCRM.io. The server calls the noCRM.io API with your own noCRM.io access, so it sees only the data that your account can see.

### How do I connect noCRM.io to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **noCRM.io by UsefulAPI** and the URL `https://nocrm-io.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **noCRM.io account** and **noCRM.io API key**. Then turn on **noCRM.io by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http nocrm-io https://nocrm-io.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/nocrm-io/#connect).

### How do I connect noCRM.io to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **noCRM.io by UsefulAPI** and the URL `https://nocrm-io.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **noCRM.io account** and **noCRM.io API key**. Then install **noCRM.io by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted noCRM.io MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **noCRM.io account** and **noCRM.io API key**. See [Before you connect](https://usefulapi.io/nocrm-io/#setup) for where to find them.

### Do I put my noCRM.io key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **noCRM.io account** and **noCRM.io API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my noCRM.io credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the noCRM.io API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in noCRM.io.

### Can the AI change my noCRM.io data?

Yes, if you approve it. 6 of the 25 noCRM.io tools can create or change data. The other 19 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`nocrm_usage_status` is free). They do not change the limits of the noCRM.io API, which still apply. Each subscription covers this noCRM.io server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `nocrm_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `nocrm_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `nocrm_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a noCRM.io tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `nocrm_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [noCRM.io MCP server page](https://usefulapi.io/nocrm-io/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
