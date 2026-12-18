# Mailchimp MCP server

> Read audiences, members, campaigns and reports; add, update, tag and archive subscribers. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Mailchimp).

- Server URL: https://mailchimp.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/mailchimp/

## Connect Mailchimp to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Mailchimp by UsefulAPI, URL https://mailchimp.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Mailchimp%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fmailchimp.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http mailchimp https://mailchimp.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install mailchimp@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Mailchimp by UsefulAPI' https://mailchimp.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add mailchimp --url https://mailchimp.usefulapi.io/mcp`, then `codex mcp login mailchimp`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Mailchimp by UsefulAPI, URL https://mailchimp.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Mailchimp by UsefulAPI, URL https://mailchimp.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://mailchimp.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Mailchimp API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Mailchimp → **Account & billing → Extras → API keys**. Copy the whole key including the trailing datacenter suffix (`-us21`) — it tells us which Mailchimp server your account lives on. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- How many subscribers are in each of my audiences?
- What were the open and click rates of my last campaign?
- Show my 25 most recently sent campaigns with their send dates.
- Is jane@acme.example subscribed, and which tags does she have?
- Draft a campaign to my VIP segment with this HTML, send me a test, then schedule it for Tuesday 15:00 UTC.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr, 100,000 tool calls / month
- Max: $95/mo · $950/yr, 1,000,000 tool calls / month

Each paid plan covers this Mailchimp server only.

## Tools (45)

### Read only (25)

- `mailchimp_get_account`: Get account. Get the API Root — the authenticated Mailchimp account: account name, total subscribers, contact info, plan and industry stats.
- `mailchimp_list_audiences`: List audiences (lists). List the account's audiences — Mailchimp's `/lists` resource (an audience is a list of subscribers). Paginated, with optional sort.
- `mailchimp_get_audience`: Get audience (list). Get a single audience (list) by id, including subscriber stats, default from-name/email and settings.
- `mailchimp_list_members`: List members. List members of an audience (list). Paginated, with an optional status filter and sort.
- `mailchimp_get_member`: Get member. Get a single audience member (subscriber) by email or subscriber\_hash, including status, merge fields, tags and stats. REST: GET /lists/{list\_id}/members/{subscriber\_hash} (email → MD5 hash).
- `mailchimp_search_members`: Search members. Search for members across the account (or one audience) by email, name or other fields. Returns exact + full-text matches.
- `mailchimp_list_campaigns`: List campaigns. List the account's campaigns (email sends). Paginated, with optional type/status/audience filters and sort.
- `mailchimp_get_campaign`: Get campaign. Get a single campaign by id, including its settings, recipients and send status.
- `mailchimp_list_reports`: List reports. List campaign reports (aggregate performance for sent campaigns). Paginated, with an optional type filter.
- `mailchimp_get_campaign_report`: Get campaign report. Get the report for one campaign — opens, clicks, bounces, unsubscribes and other engagement summary stats.
- `mailchimp_list_automations`: List automations. List the account's classic automations (automated email workflows). Paginated.
- `mailchimp_list_templates`: List templates. List the account's email templates (saved and pre-built layouts). Paginated, with optional type filter and sort.
- `mailchimp_list_segments`: List segments. List an audience's segments and tags (saved segments include static tags). Paginated.
- `mailchimp_list_interest_groups`: List interest groups. List an audience's interest group categories (the groups a signup form asks about) with the groups in each: ids, names and member counts. Use the ids to target a campaign with mailchimp\_create\_campaign or mailchimp\_update\_campaign. One read per category (up to 100 categories).
- `mailchimp_list_member_tags`: List member tags. List the tags applied to a single audience member (by email or subscriber\_hash). Paginated. REST: GET /lists/{list\_id}/members/{subscriber\_hash}/tags (email → MD5 hash).
- `mailchimp_get_campaign_content`: Get campaign content. Get the HTML and plain-text content of one campaign (draft or sent).
- `mailchimp_get_send_checklist`: Get campaign send checklist. Mailchimp's pre-send review of one campaign: is\_ready plus items (type success / warning / error) for the audience, subject, from address, content and plan limits. Use it before mailchimp\_schedule\_campaign.
- `mailchimp_get_automation`: Get automation. Get one classic automation: status, audience, trigger settings, tracking and report summary. Automation flows built in the Customer Journey builder are not in Mailchimp's API.
- `mailchimp_list_automation_emails`: List automation emails. List the emails of one classic automation in order: subject, delay after the trigger, status, emails sent and report summary.
- `mailchimp_get_automation_email`: Get automation email. Get one email of a classic automation: status, subject, preview text, from name, reply-to, delay, recipients and report summary.
- `mailchimp_list_stores`: List e-commerce stores. List the e-commerce stores connected to the account. Use a store id with mailchimp\_list\_store\_orders and mailchimp\_list\_store\_carts. Paginated.
- `mailchimp_list_store_orders`: List store orders. List the orders of one e-commerce store, optionally only one customer's or one campaign's. Paginated.
- `mailchimp_list_store_carts`: List store carts. List the open shopping carts of one e-commerce store. Paginated.
- `mailchimp_list_landing_pages`: List landing pages. List the landing pages of the account, published or not, as summaries (id, name, title, status, audience, store, url, dates). Returns the first count pages (default 10, max 1000), as many as fit in one reply: total\_items is the account total and returned the number shown. Mailchimp has no offset for this list: pass sort\_field and sort\_dir to see other pages.
- `mailchimp_get_landing_page`: Get landing page. Get one landing page: its name, title, status, audience, store and public url.

### Changes data (16)

- `mailchimp_add_member`: Add member. Add a new member (subscriber) to an audience (list). Note: status "pending" triggers a double-opt-in confirmation email.
- `mailchimp_update_member`: Update member. Update an existing audience member (by email or subscriber\_hash). Only the fields you supply change. REST: PATCH /lists/{list\_id}/members/{subscriber\_hash} (email → MD5 hash).
- `mailchimp_add_member_tags`: Add/remove member tags. Add and/or remove tags on an audience member (by email or subscriber\_hash). `tags` are added (status active); `removeTags` are removed (status inactive). Mailchimp returns HTTP 204 (no body). REST: POST /lists/{list\_id}/members/{subscriber\_hash}/tags (email → MD5 hash).
- `mailchimp_archive_member`: Archive member. Archive (soft-remove) an audience member — reversible; this is NOT the permanent-delete action. REST: DELETE /lists/{list\_id}/members/{subscriber\_hash} (email → MD5 hash). Returns HTTP 204 (no body).
- `mailchimp_create_campaign`: Create campaign draft. Create a new email campaign as a DRAFT (nothing is sent). Set the audience, an optional saved segment or tag or interest groups (mailchimp\_list\_interest\_groups), and the subject, from name and reply-to. Then add content with mailchimp\_set\_campaign\_content and schedule with mailchimp\_schedule\_campaign.
- `mailchimp_update_campaign`: Update campaign draft. Change the settings or the target of an unsent campaign: subject, preview text, title, from name, reply-to, template, audience, saved segment or interest groups. Only the fields you pass change. A scheduled campaign must be unscheduled first.
- `mailchimp_set_campaign_content`: Set campaign content. REPLACE the content of an unsent campaign with your HTML and/or plain text. Pass html alone and Mailchimp writes the plain-text version. The reply gives the stored sizes; read the content back with mailchimp\_get\_campaign\_content.
- `mailchimp_send_test_email`: Send campaign test email. Send a TEST copy of a campaign to up to 10 addresses you name (not to the audience). This sends real emails at once. Mailchimp limits test sends per campaign and per day by plan.
- `mailchimp_schedule_campaign`: Schedule campaign. Schedule a draft campaign to SEND to its audience at a future time. First call previews: the audience, recipient count, subject, time and Mailchimp's send checklist, with no change, and returns a preview\_hash. Call again with confirm=true and that preview\_hash only after the user approved the preview; without the hash of the current preview nothing is scheduled. A campaign that fails the checklist is refused. Undo with mailchimp\_unschedule\_campaign before the send time. Scheduling is part of Mailchimp's paid plans.
- `mailchimp_unschedule_campaign`: Unschedule campaign. Cancel the schedule of a campaign that has not started to send. The campaign becomes a draft again and nothing is deleted.
- `mailchimp_send_campaign`: Send campaign now. Send a draft campaign NOW to its whole audience or segment. This cannot be undone. Checks first: the campaign is a draft (status save), regular or plaintext, has an audience, and Mailchimp's send checklist is ready. Each call names one campaign. To send later instead, use mailchimp\_schedule\_campaign. REST: POST /campaigns/{campaign\_id}/actions/send. Needs an active Pro+ or Max plan: a person confirms each call on a page (never unattended).
- `mailchimp_update_automation_email`: Update automation email. Change the subject, preview text, title, from name, reply-to or delay of one email in a classic automation. Only the fields you pass change. Mailchimp allows this only for abandonedBrowse, abandonedCart, emailFollowup and singleWelcome automations, and can refuse while the email is sending: pause it first with mailchimp\_pause\_automation\_emails. The email content is not editable through the Marketing API.
- `mailchimp_pause_automation_emails`: Pause automation emails. Pause one email of a classic automation (pass workflow\_email\_id) or all its emails (omit it). Paused emails send nothing until started again; queued subscribers wait.
- `mailchimp_start_automation_emails`: Start automation emails. Start one email of a classic automation (pass workflow\_email\_id) or all its emails (omit it). Started emails SEND to every subscriber who meets the trigger, including those already queued. Call with confirm=false first: it previews the automation, audience and emails and returns a preview\_hash. After the user approves, repeat with confirm=true and that preview\_hash.
- `mailchimp_create_landing_page`: Create landing page. WRITE: Create a landing page with no content. It is unpublished and not public until mailchimp\_publish\_landing\_page runs. Ask the user before creating.
- `mailchimp_publish_landing_page`: Publish landing page. WRITE: Make a landing page public at its Mailchimp url. Call with confirm=false first: it returns the page, the text of its content (from the html, or the json when there is no html) and a preview\_hash, and changes nothing. After the user approves, repeat with confirm=true and that preview\_hash. Ask the user before publishing. The check before publishing is best effort: Mailchimp has no revision check on publish. REST: GET /landing-pages/{page\_id}, then POST /landing-pages/{page\_id}/actions/publish.

### Your UsefulAPI plan (4)

- `mailchimp_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `mailchimp_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Mailchimp tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `mailchimp_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Mailchimp (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `mailchimp_cancel_subscription`: Cancel the paid plan. Cancel every paid Mailchimp subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run mailchimp\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Mailchimp in Claude or ChatGPT?

Compare how your campaigns performed. Check the size of each audience. Look up a subscriber and their tags. Add or update a subscriber. Tag or archive subscribers one by one. See [what you can do](https://usefulapi.io/mailchimp/#uses) for the details.

### Is this an official Mailchimp product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Mailchimp. The server calls the Mailchimp API with your own Mailchimp access, so it sees only the data that your account can see.

### How do I connect Mailchimp to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Mailchimp by UsefulAPI** and the URL `https://mailchimp.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Mailchimp API key**. Then turn on **Mailchimp by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http mailchimp https://mailchimp.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/mailchimp/#connect).

### How do I connect Mailchimp to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Mailchimp by UsefulAPI** and the URL `https://mailchimp.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Mailchimp API key**. Then install **Mailchimp by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Mailchimp MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Mailchimp API key**. See [Before you connect](https://usefulapi.io/mailchimp/#setup) for where to find it.

### Do I put my Mailchimp key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Mailchimp API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Mailchimp credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Mailchimp API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Mailchimp.

### Can the AI change my Mailchimp data?

Yes, if you approve it. 16 of the 41 Mailchimp tools can create or change data. The other 25 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`mailchimp_usage_status` is free). They do not change the limits of the Mailchimp API, which still apply. Each subscription covers this Mailchimp server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `mailchimp_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `mailchimp_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `mailchimp_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Mailchimp tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `mailchimp_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Mailchimp MCP server page](https://usefulapi.io/mailchimp/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
