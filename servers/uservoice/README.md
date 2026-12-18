# UserVoice MCP server

> Search UserVoice ideas, feedback and users; post ideas, comments, notes and status updates. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by UserVoice).

- Server URL: https://uservoice.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/uservoice/

## Connect UserVoice to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name UserVoice by UsefulAPI, URL https://uservoice.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=UserVoice%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fuservoice.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http uservoice https://uservoice.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install uservoice@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'UserVoice by UsefulAPI' https://uservoice.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add uservoice --url https://uservoice.usefulapi.io/mcp`, then `codex mcp login uservoice`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name UserVoice by UsefulAPI, URL https://uservoice.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name UserVoice by UsefulAPI, URL https://uservoice.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://uservoice.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Subdomain**, **API key** and **API secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In UserVoice go to **Admin → Settings → Integrations → UserVoice API keys → Add API key**, leave the callback URL empty and check **Trusted** (the Admin API needs it; a trusted key can do what an admin can). The subdomain is the **acme** in acme.uservoice.com. Your credentials are used only to call the UserVoice API on your behalf; they are never shown to anyone.

## Example requests

- Which feature ideas have the most votes?
- Show suggestions marked as planned and how many people support each.
- What new comments came in on customer ideas recently?
- Add an internal note to the dark mode suggestion: reviewed with the team.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this UserVoice server only.

## Tools (25)

### Read only (15)

- `uservoice_get_account`: Get account. The UserVoice account (subdomain) these credentials belong to: id, name, default forum and settings.
- `uservoice_list_forums`: List forums. List the feedback forums (idea portals) with name, open/private state and suggestion counts. Use a forum id to filter or create suggestions.
- `uservoice_list_categories`: List categories. List suggestion categories, optionally only those of some forums.
- `uservoice_list_statuses`: List statuses. List the public suggestion statuses (e.g. under review, planned, started, completed, declined) with ids, colors and open/closed flag. Use the ids for filters and status updates.
- `uservoice_list_labels`: List labels. List or search the labels used to organize suggestions.
- `uservoice_list_suggestions`: List suggestions. List or search suggestions (ideas) with title, body, state, vote/supporter counts, revenue of supporters and links to forum, category, status and labels. Filter by text, forum, category, status, state, label or created/updated time.
- `uservoice_get_suggestion`: Get suggestion. One suggestion (idea) by id, optionally with related records (forum, category, status, labels, users, status updates).
- `uservoice_list_comments`: List comments. List public comments, optionally only those on some suggestions or in some moderation states.
- `uservoice_list_notes`: List internal notes. List internal (admin-only) notes, optionally only those on one suggestion.
- `uservoice_list_status_updates`: List status updates. List the public status updates posted on suggestions (message, how many supporters were emailed, opens/clicks, reactions).
- `uservoice_list_supporters`: List supporters (votes). List supporters (voters) of suggestions: who supports what, how (channel), importance and subscription. Filter by suggestion, user or forum.
- `uservoice_list_feedback_records`: List feedback records. List captured feedback (from the admin console, widget, Zendesk, Salesforce, Slack, API ...), optionally only that linked to some suggestions or users.
- `uservoice_list_features`: List features. List product features (the roadmap items suggestions are linked to) with suggestion counts and supporter revenue. Filter by text, linked suggestion or product area.
- `uservoice_list_users`: List users. List or search end users and admins (name, email, satisfaction score, supported suggestions count). Filter by text, email address or supported suggestion.
- `uservoice_get_user`: Get user. One user by id.

### Changes data (6)

- `uservoice_create_suggestion`: Create suggestion. WRITE: create a new suggestion (idea) in a forum, optionally in a category and on behalf of a user (by email; the user is created if new). It appears on the portal.
- `uservoice_add_comment`: Add public comment. WRITE: post a PUBLIC comment on a suggestion, visible on the portal and emailed to its subscribers, optionally on behalf of a user (by email). For an admin-only remark use uservoice\_add\_note.
- `uservoice_add_note`: Add internal note. WRITE: add an internal note (admins only, never shown to end users) to a suggestion, optionally as a reply to another note.
- `uservoice_post_status_update`: Post status update. WRITE: post a public status update on a suggestion, optionally changing its public status (see uservoice\_list\_statuses). Supporters are emailed ONLY when notify\_supporters is true.
- `uservoice_add_feedback`: Capture feedback. WRITE: capture a piece of customer feedback (for example from a call or ticket), optionally from a user (by email) and linked to a suggestion, which adds that user's support.
- `uservoice_attach_label`: Attach label. WRITE: attach a label to a suggestion (attaching it again changes nothing).

### Your UsefulAPI plan (4)

- `uservoice_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `uservoice_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the UserVoice tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `uservoice_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for UserVoice (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `uservoice_cancel_subscription`: Cancel the paid plan. Cancel every paid UserVoice subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run uservoice\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with UserVoice in Claude or ChatGPT?

Find the most voted ideas and who supports them. Rank roadmap features by suggestions and revenue. Read comments and captured feedback. Post a status update on a suggestion. Add a public comment or an internal note. Capture feedback, add an idea or attach a label. See [what you can do](https://usefulapi.io/uservoice/#uses) for the details.

### Is this an official UserVoice product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by UserVoice. The server calls the UserVoice API with your own UserVoice access, so it sees only the data that your account can see.

### How do I connect UserVoice to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **UserVoice by UsefulAPI** and the URL `https://uservoice.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Subdomain**, **API key** and **API secret**. Then turn on **UserVoice by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http uservoice https://uservoice.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/uservoice/#connect).

### How do I connect UserVoice to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **UserVoice by UsefulAPI** and the URL `https://uservoice.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Subdomain**, **API key** and **API secret**. Then install **UserVoice by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted UserVoice MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Subdomain**, **API key** and **API secret**. See [Before you connect](https://usefulapi.io/uservoice/#setup) for where to find them.

### Do I put my UserVoice key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Subdomain**, **API key** and **API secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my UserVoice credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the UserVoice API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in UserVoice.

### Can the AI change my UserVoice data?

Yes, if you approve it. 6 of the 21 UserVoice tools can create or change data. The other 15 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`uservoice_usage_status` is free). They do not change the limits of the UserVoice API, which still apply. Each subscription covers this UserVoice server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `uservoice_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `uservoice_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `uservoice_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a UserVoice tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `uservoice_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [UserVoice MCP server page](https://usefulapi.io/uservoice/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
