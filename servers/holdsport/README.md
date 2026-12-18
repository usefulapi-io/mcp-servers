# Holdsport (SportMember) MCP server

> Read teams, members, notes and activities, and set your attendance in Holdsport. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Holdsport (SportMember)).

- Server URL: https://holdsport.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/holdsport/

## Connect Holdsport (SportMember) to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Holdsport (SportMember) by UsefulAPI, URL https://holdsport.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Holdsport%20(SportMember)%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fholdsport.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http holdsport https://holdsport.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install holdsport@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Holdsport (SportMember) by UsefulAPI' https://holdsport.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add holdsport --url https://holdsport.usefulapi.io/mcp`, then `codex mcp login holdsport`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Holdsport (SportMember) by UsefulAPI, URL https://holdsport.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Holdsport (SportMember) by UsefulAPI, URL https://holdsport.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://holdsport.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **SportMember username** and **SportMember password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Holdsport has no API key: its API takes the SportMember login (HTTP Basic). The assistant acts with that user's rights and sees only what that login sees. Your login is stored encrypted and used only to call the Holdsport API on your behalf; it is never shown to anyone.

## Example requests

- Which activities does my team have this week, and who has not answered yet?
- Show me the tasks for Saturday's match and who is on snacks.
- Mark me as attending the training on Tuesday.
- List the members of the U18 team with their contact details.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Holdsport (SportMember) server only.

## Tools (15)

### Read only (10)

- `holdsport_get_user_profile`: Get user profile. The profile of the user this connection acts as: name, id, addresses and contact fields.
- `holdsport_list_admin_profiles`: List administered profiles. The profiles this user administers, with their ids. The first entry is the user's own profile. Only a club admin gets more entries.
- `holdsport_list_teams`: List teams. The teams this user belongs to, with each team id, colours and the user's role (1 player, 2 coach, 3 assistant coach, 4 injured, 5 inactive, 6 team leader).
- `holdsport_list_team_members`: List team members. The members of one team, with name, id, contact fields and role.
- `holdsport_get_team_member`: Get team member. One member of a team, by member id.
- `holdsport_list_team_notes`: List team notes. The notes posted for one team: title, body, author and creation time.
- `holdsport_list_team_activities`: List team activities. The activities (training, matches, events) of one team, with start and end times, place, the user's own status and the actions the user may take. Use page and per\_page for more results.
- `holdsport_get_activity`: Get activity. One activity of a team: times, place, comment, the user's status, and the actions the user may take.
- `holdsport_list_activity_attendees`: List activity attendees. The members of an activity with their status (attending, not answered, and so on).
- `holdsport_list_activity_tasks`: List activity tasks. The task types of an activity (for example equipment or snacks) with the users assigned to each.

### Changes data (1)

- `holdsport_set_activity_status`: Set my status on an activity. Changes the status of the connected user on one activity, for example to attend. Use joined\_status values from the activity's `actions` list (the docs show 1 for attending). Writes the user's status.

### Your UsefulAPI plan (4)

- `holdsport_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `holdsport_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Holdsport (SportMember) tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `holdsport_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Holdsport (SportMember) (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `holdsport_cancel_subscription`: Cancel the paid plan. Cancel every paid Holdsport (SportMember) subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run holdsport\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Holdsport (SportMember) in Claude or ChatGPT?

Check who has answered for this week's activities. Read the tasks for a match. Look up the members of a team. Read the notes posted for a team. Mark yourself as attending an activity. See [what you can do](https://usefulapi.io/holdsport/#uses) for the details.

### Is this an official Holdsport (SportMember) product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Holdsport (SportMember). The server calls the Holdsport (SportMember) API with your own Holdsport (SportMember) access, so it sees only the data that your account can see.

### How do I connect Holdsport (SportMember) to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Holdsport (SportMember) by UsefulAPI** and the URL `https://holdsport.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **SportMember username** and **SportMember password**. Then turn on **Holdsport (SportMember) by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http holdsport https://holdsport.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/holdsport/#connect).

### How do I connect Holdsport (SportMember) to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Holdsport (SportMember) by UsefulAPI** and the URL `https://holdsport.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **SportMember username** and **SportMember password**. Then install **Holdsport (SportMember) by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Holdsport (SportMember) MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **SportMember username** and **SportMember password**. See [Before you connect](https://usefulapi.io/holdsport/#setup) for where to find them.

### Do I put my Holdsport (SportMember) key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **SportMember username** and **SportMember password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Holdsport (SportMember) credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Holdsport (SportMember) API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Holdsport (SportMember).

### Can the AI change my Holdsport (SportMember) data?

Yes, if you approve it. 1 of the 11 Holdsport (SportMember) tools can create or change data. The other 10 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`holdsport_usage_status` is free). They do not change the limits of the Holdsport (SportMember) API, which still apply. Each subscription covers this Holdsport (SportMember) server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `holdsport_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `holdsport_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `holdsport_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Holdsport (SportMember) tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `holdsport_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Holdsport (SportMember) MCP server page](https://usefulapi.io/holdsport/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
