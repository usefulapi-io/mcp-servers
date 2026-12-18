# Nicereply MCP server

> Read survey scores, responses and agents; tag responses and resolve issues in Nicereply. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Nicereply).

- Server URL: https://nicereply.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/nicereply/

## Connect Nicereply to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Nicereply by UsefulAPI, URL https://nicereply.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Nicereply%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fnicereply.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http nicereply https://nicereply.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install nicereply@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Nicereply by UsefulAPI' https://nicereply.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add nicereply --url https://nicereply.usefulapi.io/mcp`, then `codex mcp login nicereply`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Nicereply by UsefulAPI, URL https://nicereply.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Nicereply by UsefulAPI, URL https://nicereply.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://nicereply.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Nicereply login e-mail** and **Nicereply API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create a token in Nicereply: open your **profile** (account menu) -\> **API Tokens** -\> create a token and copy it (it is shown once). Use the e-mail you sign in with. The token is not your password and acts with your user's permissions; it is used only to call the Nicereply API on your behalf and is never shown to anyone.

## Example requests

- What is our average satisfaction score for the last 30 days?
- Show the negative responses from this week and their comments.
- Which agents got the lowest ratings this month?
- Mark the issue on response 5821 as resolved.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Nicereply server only.

## Tools (30)

### Read only (22)

- `nicereply_list_responses`: List survey responses. List customer survey responses (CSAT / NPS / CES ratings and comments), newest first, each with its answers (question id, score or comment), tags, the rated user or team (feedback\_object\_id), survey, customer and ticket. Filter by created date range and optionally scope to ONE survey, ONE rated user (feedback object) or ONE group (pass at most one of survey\_id, feedback\_object\_id, feedback\_object\_group\_id).
- `nicereply_get_response`: Get survey response. One survey response by id with its answers, tags, survey, customer, ticket and status.
- `nicereply_get_response_issue_status`: Get response issue status. Whether a (negative) response is tracked as an issue: NOT\_ISSUE, UNRESOLVED, RESOLVED or IGNORED.
- `nicereply_summarize_scores`: Summarize CSAT / NPS / CES scores. Computed statistics over survey responses in a date range: per question the number of answers, average, min/max, score distribution, positive/neutral/negative counts (using the account's rating-value thresholds) and, by scale, the NPS (promoters minus detractors, -100..100) or the CSAT percent (positive share). Optionally scope to one survey, rated user (feedback object) or group. Reads up to max\_pages pages of 100 responses (default 5, max 10) and reports truncated=true if there were more; narrow the dates for exact numbers. Read-only. Report: on the Free plan each list shows only its first 5 rows; Pro, Pro+ and Max show every row.
- `nicereply_list_surveys`: List surveys. List surveys with name, distribution type, integration, archived flag and their questions (ids, position, required/active/main).
- `nicereply_get_survey`: Get survey. One survey by id.
- `nicereply_list_questions`: List questions. List survey questions with type (SCALE or OPEN\_ENDED), scale (NPS, CSAT2/3/5/10, CES), question text and label.
- `nicereply_get_question`: Get question. One question by id.
- `nicereply_get_rating_values`: Get rating value thresholds. The account's thresholds that turn a score into positive / neutral / negative for each scale (CSAT10, CSAT5, CSAT3, CSAT2, CES, NPS).
- `nicereply_list_feedback_objects`: List rated users (feedback objects). List the people or teams that receive ratings (feedback objects, usually support agents): id, type, username, name, e-mail, archived flag and group memberships. Use the id to scope nicereply\_list\_responses.
- `nicereply_get_feedback_object`: Get rated user (feedback object). One feedback object (rated agent/team) by id.
- `nicereply_list_feedback_object_groups`: List feedback object groups. List groups of rated users (teams) with their member feedback object ids.
- `nicereply_get_feedback_object_group`: Get feedback object group. One group of rated users by id.
- `nicereply_list_customers`: List customers. List customers who were surveyed (id, full name, e-mail).
- `nicereply_get_customer`: Get customer. One customer by id.
- `nicereply_list_users`: List account users. List the Nicereply account's own users (id, name, e-mail, role such as admin or restricted). These are dashboard users, not the rated agents (see nicereply\_list\_feedback\_objects).
- `nicereply_get_user`: Get account user. One Nicereply account user by id.
- `nicereply_list_tags`: List tags. List response tags (id, name).
- `nicereply_get_tag`: Get tag. One tag by id.
- `nicereply_list_integrations`: List integrations. List the connected help desk / platform integrations (id, name, type such as zendesk or liveagent-v2). Credentials are never returned.
- `nicereply_get_integration`: Get integration. One integration by id (credentials are never returned).
- `nicereply_list_unsubscribes`: List unsubscribes. List e-mail addresses (or their hashes) that opted out of surveys, newest first by default.

### Changes data (4)

- `nicereply_create_tag`: Create tag. WRITE: create a new response tag with a unique name (a name that already exists returns a conflict error).
- `nicereply_assign_tag`: Assign tag to response. WRITE: add an existing tag to one response (a conflict error if it already has the tag).
- `nicereply_unassign_tag`: Remove tag from response. WRITE: remove a tag from one response (the tag itself is kept; a conflict error if the response does not have it).
- `nicereply_set_issue_status`: Resolve or ignore a response issue. WRITE: change the issue status of ONE response that is currently UNRESOLVED to RESOLVED or IGNORED (a conflict error if it is not unresolved). Not reversible through this API.

### Your UsefulAPI plan (4)

- `nicereply_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `nicereply_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Nicereply tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `nicereply_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Nicereply (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `nicereply_cancel_subscription`: Cancel the paid plan. Cancel every paid Nicereply subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run nicereply\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Nicereply in Claude or ChatGPT?

Track the satisfaction scores of a period. Read responses and their comments. Compare the ratings of agents and teams. Resolve or ignore a response issue. Tag responses for follow-up. See [what you can do](https://usefulapi.io/nicereply/#uses) for the details.

### Is this an official Nicereply product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Nicereply. The server calls the Nicereply API with your own Nicereply access, so it sees only the data that your account can see.

### How do I connect Nicereply to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Nicereply by UsefulAPI** and the URL `https://nicereply.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Nicereply login e-mail** and **Nicereply API token**. Then turn on **Nicereply by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http nicereply https://nicereply.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/nicereply/#connect).

### How do I connect Nicereply to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Nicereply by UsefulAPI** and the URL `https://nicereply.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Nicereply login e-mail** and **Nicereply API token**. Then install **Nicereply by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Nicereply MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Nicereply login e-mail** and **Nicereply API token**. See [Before you connect](https://usefulapi.io/nicereply/#setup) for where to find them.

### Do I put my Nicereply key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Nicereply login e-mail** and **Nicereply API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Nicereply credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Nicereply API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Nicereply.

### Can the AI change my Nicereply data?

Yes, if you approve it. 4 of the 26 Nicereply tools can create or change data. The other 22 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`nicereply_usage_status` is free). They do not change the limits of the Nicereply API, which still apply. Each subscription covers this Nicereply server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `nicereply_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `nicereply_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `nicereply_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Nicereply tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `nicereply_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Nicereply MCP server page](https://usefulapi.io/nicereply/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
