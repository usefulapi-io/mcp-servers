# Lessonspace MCP server

> Read Lessonspace sessions, recordings, transcripts, spaces and users; launch spaces, edit sessions. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Lessonspace).

- Server URL: https://lessonspace.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/lessonspace/

## Connect Lessonspace to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Lessonspace by UsefulAPI, URL https://lessonspace.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Lessonspace%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Flessonspace.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http lessonspace https://lessonspace.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install lessonspace@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Lessonspace by UsefulAPI' https://lessonspace.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add lessonspace --url https://lessonspace.usefulapi.io/mcp`, then `codex mcp login lessonspace`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Lessonspace by UsefulAPI, URL https://lessonspace.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Lessonspace by UsefulAPI, URL https://lessonspace.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://lessonspace.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Lessonspace organisation API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Lessonspace → **Settings → Developer** (owner or Developer role, two-factor sign-in required). Lessonspace shows the key once, so copy it right away. The key acts for your whole organisation, so use a key made for this connection and delete it in Lessonspace to disconnect. Your key is used only to call the Lessonspace API on your behalf; it is never shown to anyone.

## Example requests

- Which sessions were held in our classroom spaces this week?
- Show me the participants who joined yesterday's session.
- Is the recording of my last session ready to watch?
- List all the teachers and students in my organisation.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per API key, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per API key, 100,000 tool calls / month
- Max: $95/mo · $950/yr per API key, 1,000,000 tool calls / month

Each paid plan covers this Lessonspace server only.

## Tools (13)

### Read only (7)

- `lessonspace_list_sessions`: List sessions. List the organisation's sessions (a session is one meeting held in a space): name, uuid, start/end time, space, participants (name, email, role), guests, billable seconds, tags, summary and recording state. Filter by time, duration, participant, space, launch id or tags. Newest first as Lessonspace orders them. Each session's playback\_url is an access link to its recording, and participant emails are personal data: treat both as sensitive and share them only with someone entitled to see them.
- `lessonspace_get_session`: Get session. One session by uuid, with its space, participants, guests, tags, summary and recording state.
- `lessonspace_get_session_recording`: Get session recording URL. The playback URL of a session's recording. status 'ready' = the URL works now; 'preparing' = Lessonspace is still creating it (ask again in a minute); 'no\_recording' = recording was disabled, so none exists. The URL is an access link: give it only to someone entitled to watch the recording.
- `lessonspace_get_session_transcript`: Get session transcript URL. A signed download URL for a session's transcript. Only works if transcription was switched on for the session (launch with transcribe=true). The URL is an access link: give it only to someone entitled to read the transcript.
- `lessonspace_list_spaces`: List spaces. List the organisation's spaces (persistent rooms): id, name, slug, alias, url, tags, lock state, region and recording/transcription settings. The url of a space is a way in; treat it as sensitive.
- `lessonspace_list_space_sessions`: List sessions of a space. Sessions held in one space, with the join/leave log (who joined, left or went idle, and when) and the users connected now. Same filters as lessonspace\_list\_sessions.
- `lessonspace_list_users`: List users. List the organisation's users: Lessonspace user id, name, email, role (teacher, student, admin), active state and external id. Names and emails are personal data.

### Changes data (2)

- `lessonspace_update_session`: Rename session / set recording access. WRITE: rename a session and optionally set who may watch its recording (a list of participant, admin, teacher, student; an empty list falls back to the organisation policy). The name is always sent (Lessonspace requires it).
- `lessonspace_launch_space`: Launch a space (create a join link). WRITE: create a space, or reuse the one with the same `id`, and get a join link (client\_url) for one participant. The link is a live credential for a real person: share it only with that person and never post it elsewhere. Calling again with the same id reuses the space but issues a new link; it is not safe to repeat blindly. Lessonspace's own `secret` is never returned.

### Your UsefulAPI plan (4)

- `lessonspace_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `lessonspace_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Lessonspace tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `lessonspace_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Lessonspace (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `lessonspace_cancel_subscription`: Cancel the paid plan. Cancel every paid Lessonspace subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run lessonspace\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Lessonspace in Claude or ChatGPT?

See which sessions were held and who joined. Check if a recording or transcript is ready. Review a space's join and leave log. List teachers and students of your organisation. Launch spaces, rename sessions or set recording access. See [what you can do](https://usefulapi.io/lessonspace/#uses) for the details.

### Is this an official Lessonspace product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Lessonspace. The server calls the Lessonspace API with your own Lessonspace access, so it sees only the data that your account can see.

### How do I connect Lessonspace to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Lessonspace by UsefulAPI** and the URL `https://lessonspace.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Lessonspace organisation API key**. Then turn on **Lessonspace by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http lessonspace https://lessonspace.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/lessonspace/#connect).

### How do I connect Lessonspace to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Lessonspace by UsefulAPI** and the URL `https://lessonspace.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Lessonspace organisation API key**. Then install **Lessonspace by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Lessonspace MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Lessonspace organisation API key**. See [Before you connect](https://usefulapi.io/lessonspace/#setup) for where to find it.

### Do I put my Lessonspace key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Lessonspace organisation API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Lessonspace credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Lessonspace API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Lessonspace.

### Can the AI change my Lessonspace data?

Yes, if you approve it. 2 of the 9 Lessonspace tools can create or change data. The other 7 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`lessonspace_usage_status` is free). They do not change the limits of the Lessonspace API, which still apply. Each subscription covers this Lessonspace server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `lessonspace_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `lessonspace_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `lessonspace_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Lessonspace tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `lessonspace_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Lessonspace MCP server page](https://usefulapi.io/lessonspace/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
