# Lever MCP server

> Read opportunities, postings and feedback; add notes, move or archive opportunities in Lever. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Lever).

- Server URL: https://lever.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/lever/

## Connect Lever to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Lever by UsefulAPI, URL https://lever.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Lever%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Flever.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http lever https://lever.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install lever@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Lever by UsefulAPI' https://lever.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add lever --url https://lever.usefulapi.io/mcp`, then `codex mcp login lever`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Lever by UsefulAPI, URL https://lever.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Lever by UsefulAPI, URL https://lever.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://lever.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Lever API key** and **Your Lever email**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

A Lever Super Admin creates the key in Lever → **Settings → Integrations and API → API Credentials**. Give it access to the endpoints you want the assistant to use; it needs at least **Users** (read). Your email selects the Lever user that notes, stage moves and archiving are recorded as (Lever's `perform_as`). Your plan belongs to this key: a new key starts a new account here. This server reads opportunities, postings, pipeline stages, users, notes and interview feedback; it shows candidate contact details only when you ask. It never deletes anything. The key is used only to call the Lever API on your behalf; it is never shown to anyone. Revoke it any time on the same Lever page.

## Example requests

- Which candidates for the Senior Engineer posting are still in the phone screen stage?
- Summarize the interview feedback for this candidate.
- List our published job postings by team.
- Add a note to this opportunity: strong system design round, move to onsite.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Lever server only.

## Tools (17)

### Read only (10)

- `lever_list_opportunities`: List opportunities. Lists opportunities (a candidate's pursuit of a role) as short summaries: name, headline, current stage id, owner id, tags, sources, origin, dates, archive state. No emails, phones or links (use lever\_get\_opportunity with includeContact). Filters combine. Confidential opportunities are excluded.
- `lever_get_opportunity`: Get an opportunity. One opportunity: summary fields plus its stage history. Contact details (emails, phones, links, address) are included only when includeContact is true.
- `lever_list_notes`: List notes on an opportunity. The notes (comments) on one opportunity: author id, text, time, and secret flag.
- `lever_list_feedback`: List interview feedback on an opportunity. The feedback forms on one opportunity: form title, author id, completion time and each answered field (text, value, score).
- `lever_list_postings`: List job postings. Lists job postings (title, state, team, department, location, owner id, links), without the job description (use lever\_get\_posting).
- `lever_get_posting`: Get a job posting. One job posting with its description, requirement lists, closing text and salary range.
- `lever_list_stages`: List pipeline stages. The pipeline stages (id and name), needed for the stage filter and for lever\_change\_stage.
- `lever_list_archive_reasons`: List archive reasons. The reasons an opportunity can be archived with (id, text, hired or non-hired), needed for lever\_archive\_opportunity.
- `lever_list_users`: List Lever users. The users of the Lever account (id, name, username, email, access role, job title). Active users only unless includeDeactivated. Use the username to @-mention someone in a note.
- `lever_get_user`: Get a Lever user. One user of the Lever account by id.

### Changes data (3)

- `lever_add_note`: Add a note to an opportunity. Adds a note to a candidate's opportunity, recorded as the Lever user who connected this server. Writing @username in the text notifies that user. Followers are notified only when notifyFollowers is true. Sent once, never retried: if it fails or times out, check the result before trying again. Lever: POST /opportunities/{id}/notes?perform\_as=\<connected user\>.
- `lever_change_stage`: Move an opportunity to a stage. Moves an opportunity to another pipeline stage, recorded as the Lever user who connected this server. Stage automations in Lever (emails, tasks) may fire; the move can be undone only by moving the opportunity again. Sent once, never retried: if it fails or times out, check the result before trying again. Lever: PUT /opportunities/{id}/stage?perform\_as=\<connected user\>.
- `lever_archive_opportunity`: Archive an opportunity. Archives an active opportunity with a reason (id from lever\_list\_archive\_reasons), recorded as the Lever user who connected this server. On an already archived opportunity it changes the reason. Rejection emails or automations configured in Lever may fire. Optionally removes pending interviews. Nothing is deleted and Lever can unarchive it. Sent once, never retried: if it fails or times out, check the result before trying again. Lever: PUT /opportunities/{id}/archived?perform\_as=\<connected user\>.

### Your UsefulAPI plan (4)

- `lever_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `lever_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Lever tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `lever_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Lever (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `lever_cancel_subscription`: Cancel the paid plan. Cancel every paid Lever subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run lever\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Lever in Claude or ChatGPT?

See which candidates sit in each pipeline stage. Prepare for an interview with the feedback so far. Match team members to open job postings. Add a call summary as a note on an opportunity. Move a candidate to the next pipeline stage. Archive an opportunity with a reason. See [what you can do](https://usefulapi.io/lever/#uses) for the details.

### Is this an official Lever product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Lever. The server calls the Lever API with your own Lever access, so it sees only the data that your account can see.

### How do I connect Lever to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Lever by UsefulAPI** and the URL `https://lever.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Lever API key** and **Your Lever email**. Then turn on **Lever by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http lever https://lever.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/lever/#connect).

### How do I connect Lever to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Lever by UsefulAPI** and the URL `https://lever.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Lever API key** and **Your Lever email**. Then install **Lever by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Lever MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Lever API key** and **Your Lever email**. See [Before you connect](https://usefulapi.io/lever/#setup) for where to find them.

### Do I put my Lever key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Lever API key** and **Your Lever email**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Lever credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Lever API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Lever.

### Can the AI change my Lever data?

Yes, if you approve it. 3 of the 13 Lever tools can create or change data. The other 10 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`lever_usage_status` is free). They do not change the limits of the Lever API, which still apply. Each subscription covers this Lever server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `lever_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `lever_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `lever_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Lever tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `lever_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Lever MCP server page](https://usefulapi.io/lever/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
