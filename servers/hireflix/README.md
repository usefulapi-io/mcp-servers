# Hireflix MCP server

> Read positions and interviews, invite candidates, and share or archive interviews in Hireflix. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Hireflix).

- Server URL: https://hireflix.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/hireflix/

## Connect Hireflix to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Hireflix by UsefulAPI, URL https://hireflix.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Hireflix%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fhireflix.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http hireflix https://hireflix.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install hireflix@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Hireflix by UsefulAPI' https://hireflix.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add hireflix --url https://hireflix.usefulapi.io/mcp`, then `codex mcp login hireflix`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Hireflix by UsefulAPI, URL https://hireflix.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Hireflix by UsefulAPI, URL https://hireflix.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://hireflix.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Hireflix API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Hireflix → **My Account → API Keys**. Your key is used only to call the Hireflix API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which of our open positions have candidates waiting to take their interview?
- Invite jane.doe@example.com to the Sales Rep interview.
- Show me the finalists for the Analyst position and their interview links.
- Create a shareable link for this completed interview that lasts 30 days.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Hireflix server only.

## Tools (10)

### Read only (3)

- `hireflix_list_positions`: List open positions. List Hireflix positions (the interview templates candidates are invited to) with name, tags and archived state. Open positions only by default: set include\_archived to also return closed ones. Tags tell apart positions with the same title. GraphQL: positions { id name tags archived }.
- `hireflix_list_interviews`: List interviews of a position. List the interviews of one position, optionally filtered by status (pending, completed, finalist, archived). Returns up to `limit` interviews, the total count and last\_cursor. Pagination beyond the first page is not built in this tool. GraphQL: position(id) { paginatedInterviews(pagination, status) }.
- `hireflix_get_interview`: Get an interview. Get one interview: status, candidate, position, and for each question the answer's video URL (expires after 14 days) and transcript text. GraphQL: interview(id) { questions { answer { url transcription } } }.

### Changes data (3)

- `hireflix_invite_candidate`: Invite a candidate to an interview. Invite one candidate to a position's interview. Hireflix emails the candidate the interview link. Inviting the same email twice to the same position is refused (InterviewAlreadyExistsInPositionError). Returns the new interview id. external\_id is returned with the interview later, so the caller can match it. Phone needs the country code (e.g. +1). GraphQL: inviteCandidateToInterview(input).
- `hireflix_create_shareable_link`: Create a shareable interview link. Create a shareable link to a completed interview's recording. Anyone with the link can watch it without a Hireflix login until it expires. Default expiry is 75 days (Hireflix's suggested minimum). Each call makes a new link. GraphQL: Interview(id) { share(durationInDays) { externalLink { url } } }.
- `hireflix_archive_interview`: Archive (discard) an interview. Move an interview to the discarded (archived) stage with archive=true. archive=false is sent as given; this tool does not confirm a restore. Changes the candidate's stage in the Hireflix UI. GraphQL: Interview(id) { archive(archive) { id discardedAt } }.

### Your UsefulAPI plan (4)

- `hireflix_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `hireflix_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Hireflix tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `hireflix_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Hireflix (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `hireflix_cancel_subscription`: Cancel the paid plan. Cancel every paid Hireflix subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run hireflix\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Hireflix in Claude or ChatGPT?

Check which positions have waiting candidates. Read a candidate's answers. Invite a candidate to an interview. Share a completed interview with a hiring manager. Discard an interview. See [what you can do](https://usefulapi.io/hireflix/#uses) for the details.

### Is this an official Hireflix product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Hireflix. The server calls the Hireflix API with your own Hireflix access, so it sees only the data that your account can see.

### How do I connect Hireflix to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Hireflix by UsefulAPI** and the URL `https://hireflix.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Hireflix API key**. Then turn on **Hireflix by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http hireflix https://hireflix.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/hireflix/#connect).

### How do I connect Hireflix to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Hireflix by UsefulAPI** and the URL `https://hireflix.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Hireflix API key**. Then install **Hireflix by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Hireflix MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Hireflix API key**. See [Before you connect](https://usefulapi.io/hireflix/#setup) for where to find it.

### Do I put my Hireflix key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Hireflix API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Hireflix credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Hireflix API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Hireflix.

### Can the AI change my Hireflix data?

Yes, if you approve it. 3 of the 6 Hireflix tools can create or change data. The other 3 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`hireflix_usage_status` is free). They do not change the limits of the Hireflix API, which still apply. Each subscription covers this Hireflix server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `hireflix_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `hireflix_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `hireflix_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Hireflix tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `hireflix_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Hireflix MCP server page](https://usefulapi.io/hireflix/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
