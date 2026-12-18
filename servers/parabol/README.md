# Parabol MCP server

> Start Parabol retrospectives, standups and sprint poker; read teams/meetings/tasks; create tasks. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Parabol).

- Server URL: https://parabol.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/parabol/

## Connect Parabol to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Parabol by UsefulAPI, URL https://parabol.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Parabol%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fparabol.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http parabol https://parabol.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install parabol@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Parabol by UsefulAPI' https://parabol.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add parabol --url https://parabol.usefulapi.io/mcp`, then `codex mcp login parabol`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Parabol by UsefulAPI, URL https://parabol.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Parabol by UsefulAPI, URL https://parabol.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://parabol.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Parabol personal access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Parabol → **profile settings → personal access tokens** (any user, free or paid, can create one). Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Start a retrospective for my team.
- What tasks came out of our last three retrospectives?
- Create a task "Fix the flaky deploy test" for my team.
- Start a standup for my team named Weekly check-in.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr, 100,000 tool calls / month
- Max: $95/mo · $950/yr, 1,000,000 tool calls / month

Each paid plan covers this Parabol server only.

## Tools (27)

### Read only (12)

- `parabol_get_viewer`: Get current user (viewer). Fetch the authenticated Parabol user (the token owner): id, preferredName, email, tier, and the team ids (tms) they belong to. Parabol GraphQL: query { viewer { ... } }. Requires the USERS\_READ scope. Start here to discover your identity and team ids.
- `parabol_list_teams`: List teams. List the teams the viewer belongs to, with each team's id, name, orgId, tier, and team lead. Parabol GraphQL: viewer.teams. Requires the TEAMS\_READ scope.
- `parabol_get_team`: Get a team. Fetch one team by id: metadata, its team members (with each member's user), active meetings, and organization. Parabol GraphQL: viewer.team(teamId). Requires TEAMS\_READ (+ MEETINGS\_READ for activeMeetings, ORGS\_READ for organization).
- `parabol_list_team_members`: List team members. List the members of a team, each with role flags (isLead, isOrgAdmin) and the underlying user (preferredName, email). Parabol GraphQL: viewer.team(teamId).teamMembers. Requires TEAMS\_READ.
- `parabol_list_organizations`: List organizations. List the organizations the viewer belongs to: id, name, tier, billingTier. Parabol GraphQL: viewer.organizations. Requires ORGS\_READ.
- `parabol_get_organization`: Get an organization. Fetch one organization by id, including its teams. Parabol GraphQL: viewer.organization(orgId). Requires ORGS\_READ (+ TEAMS\_READ for teams).
- `parabol_list_organization_users`: List organization users. List the users in an organization (Relay connection): each org-user's role, joinedAt, tier, and underlying user (preferredName, email). Paginate with `first` + `after` (pass the last edge's `cursor`). Parabol GraphQL: viewer.organization(orgId).organizationUsers. Requires ORGS\_READ + USERS\_READ.
- `parabol_list_meetings`: List meetings (history). List past/ongoing meetings for one or more teams (Relay connection), newest first. `teamIds` is required. `meetingTypes` defaults to all four (retrospective, action, poker, teamPrompt). `before` bounds the window (defaults to now); paginate older with `after`. Parabol GraphQL: viewer.meetings. Requires MEETINGS\_READ.
- `parabol_get_meeting`: Get a meeting. Fetch one meeting by id with its phases and stages. For a retrospective it also returns the reflection groups and reflections plus vote/topic/task/comment counts. Uses \_\_typename so you can tell meeting types apart. Parabol GraphQL: viewer.meeting(meetingId). Requires MEETINGS\_READ.
- `parabol_list_active_meetings`: List active meetings. List a team's currently-active (in-progress) meetings. Parabol GraphQL: viewer.team(teamId).activeMeetings. Requires TEAMS\_READ + MEETINGS\_READ.
- `parabol_list_tasks`: List tasks. List the viewer's tasks (Relay connection), optionally filtered by team, user, status, archived state, or a text query. Paginate with `first` + the `after` DateTime cursor. Parabol GraphQL: viewer.tasks. Requires TASKS\_READ.
- `parabol_query`: Run a GraphQL query (read-only). Escape hatch: run an arbitrary Parabol GraphQL QUERY (read-only) against action.parabol.co/graphql with optional variables. Mutations are REJECTED — use the dedicated write tools or parabol\_graphql for those. Useful for fields not covered by the curated read tools. Requires the matching read scope(s) on your token.

### Changes data (11)

- `parabol_create_task`: Create a task. MUTATES Parabol data: create a task on a team. Required: teamId and status (active|stuck|done|future). Provide `plaintextContent` for the task text (and/or `content`, which is a stringified TipTap/ProseMirror JSON document). Optionally assign to a userId or link to a meetingId/discussionId. Parabol GraphQL: createTask(newTask, area). Requires TASKS\_WRITE.
- `parabol_update_task`: Update a task. MUTATES Parabol data: update an existing task. Required: id. Optionally change content (stringified TipTap JSON), status, assignee (userId), or sortOrder. Only included fields change. Parabol GraphQL: updateTask(updatedTask, area). Requires TASKS\_WRITE.
- `parabol_create_reflection`: Create a reflection. MUTATES Parabol data: add a reflection card to a running retrospective's reflect phase. Required: meetingId, promptId (the reflect-prompt/column), sortOrder (Float). `content` (optional) is a stringified TipTap/ProseMirror JSON document (\<=2000 chars). Parabol GraphQL: createReflection(input). Requires MEETINGS\_WRITE.
- `parabol_add_comment`: Add a comment. MUTATES Parabol data: add a comment to a meeting discussion thread. Required: content (stringified TipTap/ProseMirror JSON document), discussionId, threadSortOrder (Int). Optionally isAnonymous or threadParentId (to reply). Parabol GraphQL: addComment(comment) → union. Requires COMMENTS\_WRITE.
- `parabol_start_retrospective`: Start a retrospective. MUTATES Parabol data: start a new retrospective meeting for a team (returns the new meetingId). Required: teamId. Optionally name it. Parabol GraphQL: startRetrospective → union. Requires MEETINGS\_WRITE.
- `parabol_start_checkin`: Start a check-in meeting. MUTATES Parabol data: start a new Check-in (Action) meeting for a team (returns the new meetingId). Required: teamId. Optionally name it. Parabol GraphQL: startCheckIn → union. Requires MEETINGS\_WRITE.
- `parabol_start_team_prompt`: Start a standup (team prompt). MUTATES Parabol data: start a new async Standup (Team Prompt) meeting for a team. Required: teamId. Optionally name it (default 'Standup'). Parabol GraphQL: startTeamPrompt → union. Requires MEETINGS\_WRITE.
- `parabol_invite_to_team`: Invite users to a team. MUTATES Parabol data: send team invitations by email. Required: teamId and invitees (an array of email addresses). Optionally scope to a meetingId. Parabol GraphQL: inviteToTeam(teamId, invitees). Requires TEAMS\_WRITE.
- `parabol_answer_standup`: Answer a standup prompt. WRITE: save your answer to one prompt of a standup (team prompt) meeting. Ask the user before you write. Required: meetingId, promptId (one of the meeting's `prompts`; get them with parabol\_query), content (a stringified TipTap JSON document whose top node has type doc; plain text and markdown are refused). An empty doc (type doc, empty content array) clears the answer and unshares it. The answer stays a private draft until shared in Parabol; editing a shared answer changes it for the whole team. Parabol GraphQL: upsertTeamPromptResponse. Requires MEETINGS\_WRITE.
- `parabol_update_reflection_content`: Update a reflection's text. WRITE: replace the text of an existing retrospective reflection. Ask the user before you write. Required: reflectionId, content (the full new content as a stringified TipTap JSON document, at most 2000 characters; plain text and markdown are refused; an empty string clears the text). Only the reflection's creator can edit it, and only while the meeting runs and before its group phase ends. Returns the updated reflection. Parabol GraphQL: updateReflectionContent. Requires MEETINGS\_WRITE.
- `parabol_graphql`: Run a GraphQL operation (query or mutation). MUTATES Parabol data (potentially): escape hatch to run an arbitrary Parabol GraphQL operation — including any mutation — against action.parabol.co/graphql with optional variables. Use for operations not covered by the curated tools. Your token must carry the scope the operation requires. Prefer parabol\_query for read-only calls.

### Your UsefulAPI plan (4)

- `parabol_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `parabol_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Parabol tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `parabol_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Parabol (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `parabol_cancel_subscription`: Cancel the paid plan. Cancel every paid Parabol subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run parabol\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Parabol in Claude or ChatGPT?

Start a retrospective, standup or check-in. Review past meetings of a team. Find tasks by team, person or status. Create or update a task. Add reflections and comments to a meeting. See who is on a team and invite people. See [what you can do](https://usefulapi.io/parabol/#uses) for the details.

### Is this an official Parabol product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Parabol. The server calls the Parabol API with your own Parabol access, so it sees only the data that your account can see.

### How do I connect Parabol to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Parabol by UsefulAPI** and the URL `https://parabol.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Parabol personal access token**. Then turn on **Parabol by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http parabol https://parabol.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/parabol/#connect).

### How do I connect Parabol to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Parabol by UsefulAPI** and the URL `https://parabol.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Parabol personal access token**. Then install **Parabol by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Parabol MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Parabol personal access token**. See [Before you connect](https://usefulapi.io/parabol/#setup) for where to find it.

### Do I put my Parabol key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Parabol personal access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Parabol credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Parabol API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Parabol.

### Can the AI change my Parabol data?

Yes, if you approve it. 11 of the 23 Parabol tools can create or change data. The other 12 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`parabol_usage_status` is free). They do not change the limits of the Parabol API, which still apply. Each subscription covers this Parabol server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `parabol_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `parabol_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `parabol_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Parabol tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `parabol_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Parabol MCP server page](https://usefulapi.io/parabol/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
