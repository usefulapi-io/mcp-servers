# Hover MCP server

> Read jobs, measurements, capture requests and users in Hover. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Hover).

- Server URL: https://hover.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/hover/

## Connect Hover to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Hover by UsefulAPI, URL https://hover.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Hover%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fhover.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http hover https://hover.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install hover@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Hover by UsefulAPI' https://hover.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add hover --url https://hover.usefulapi.io/mcp`, then `codex mcp login hover`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Hover by UsefulAPI, URL https://hover.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Hover by UsefulAPI, URL https://hover.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://hover.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you enter your own Hover app's client ID and secret, then sign in with your Hover account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

A Hover team admin creates the integration under **Settings \> Developer \> Create New Integration**. Enter the redirect URI **https://hover.usefulapi.io/callback**, then copy the **OAuth Client ID** here. To see the Client Secret, the admin clicks **Reset** on the integration and pastes the new secret here. Your Hover plan must allow integrations. The secret is stored encrypted and is used only to sign you in and refresh your Hover access.

This server reads your jobs, models and measurements, capture requests, users and organization. It is read only: it never creates, changes or deletes Hover data. A team admin can revoke the access in Hover at any time.

## Example requests

- Which Hover jobs were updated this week, and which models failed to reconstruct?
- Get the measurements of the Garage model on job 17344154 in summarized form.
- List the users in our organization who are still invited but not yet activated.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Hover server only.

## Tools (10)

### Read only (6)

- `hover_list_jobs`: List jobs. List the Hover jobs (properties) of the connected organization, newest first by default. Each job lists its models and their measurement links. Use a job id with hover\_get\_job.
- `hover_get_job`: Get job. Show one Hover job: its address, capture sessions, models (state, deliverable, measurement and image links) and inspections.
- `hover_get_model_measurements`: Get model measurements. Get the measurement JSON of one Hover model: roof facets, walls, openings and linear measurements. summarized\_json covers roof and exterior models only; full\_json covers every model, including interior ones, and is much larger (a very large reply can be cut at the reply size limit). Model ids come from hover\_get\_job.
- `hover_list_capture_requests`: List capture requests. List the capture requests of one user in the connected organization, with each request's state (new, connected, complete or deleted).
- `hover_list_users`: List users. List the users of the connected organization: name, email, state (invited or activated) and role. Use an id with hover\_list\_capture\_requests.
- `hover_get_organization`: Get organization. Show the Hover organization that the connected integration is signed in to: its id, name and settings.

### Your UsefulAPI plan (4)

- `hover_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `hover_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Hover tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `hover_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Hover (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `hover_cancel_subscription`: Cancel the paid plan. Cancel every paid Hover subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run hover\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Hover in Claude or ChatGPT?

Review the jobs of the week. Read the measurements of one model. Check who has still to join. Confirm the connected organization. See [what you can do](https://usefulapi.io/hover/#uses) for the details.

### Is this an official Hover product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Hover. The server calls the Hover API with your own Hover access, so it sees only the data that your account can see.

### How do I connect Hover to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Hover by UsefulAPI** and the URL `https://hover.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your own **Hover** app's client ID and secret, then sign in and approve the access. Then turn on **Hover by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http hover https://hover.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/hover/#connect).

### How do I connect Hover to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Hover by UsefulAPI** and the URL `https://hover.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your own **Hover** app's client ID and secret, then sign in and approve the access. Then install **Hover by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Hover MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in with your own Hover API app (see [Before you connect](https://usefulapi.io/hover/#setup)). You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

A Hover account with API access and your own Hover API app (its client ID and secret). See [Before you connect](https://usefulapi.io/hover/#setup) for how to create it.

### Do I add an Authorization header to the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you enter your own Hover app's client ID and secret, then sign in with your Hover account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Hover credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Hover API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. You can revoke the access in Hover at any time.

### Can the AI change my Hover data?

All 6 Hover tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`hover_usage_status` is free). They do not change the limits of the Hover API, which still apply. Each subscription covers this Hover server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `hover_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `hover_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `hover_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Hover tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `hover_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Hover MCP server page](https://usefulapi.io/hover/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
