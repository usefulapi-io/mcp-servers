# Supabase MCP server

> Check project health and advisors, run read-only SQL, manage Edge Function secrets in Supabase. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Supabase).

- Server URL: https://supabase.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/supabase/

## Connect Supabase to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Supabase by UsefulAPI, URL https://supabase.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Supabase%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsupabase.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http supabase https://supabase.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install supabase@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Supabase by UsefulAPI' https://supabase.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add supabase --url https://supabase.usefulapi.io/mcp`, then `codex mcp login supabase`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Supabase by UsefulAPI, URL https://supabase.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Supabase by UsefulAPI, URL https://supabase.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://supabase.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Supabase personal access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create one in Supabase → **Account → Access Tokens**. It is used only to call the Management API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which of my Supabase projects are paused or unhealthy right now?
- Show the security advisor findings for my production project.
- Which tables have no row level security? Run a read-only query to check.
- List the Edge Function secret names for the staging project.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Supabase server only.

## Tools (23)

### Read only (15)

- `supabase_get_profile`: Get the account profile. Return the Supabase account that owns the access token: username and primary email. Use it to confirm which account is connected.
- `supabase_list_organizations`: List organizations. List the organizations the account can access, with id, slug, and name. Use the slug to filter projects.
- `supabase_list_projects`: List projects. List all projects the account can access: ref, name, region, status, organization, and creation date. Start here to find a project ref.
- `supabase_get_project`: Get a project. Get one project by ref: name, region, status, organization, creation date, and database details.
- `supabase_get_project_health`: Get project service health. Check the health of selected project services (auth, db, pooler, realtime, rest, storage, pg\_bouncer). Each result has status ACTIVE\_HEALTHY, COMING\_UP, or UNHEALTHY.
- `supabase_list_branches`: List database branches. List the database branches of a project (preview branching), with status, parent project, and whether each is the default.
- `supabase_list_functions`: List edge functions. List the Edge Functions deployed to a project: slug, status, version, and whether JWT verification is on.
- `supabase_get_function`: Get an edge function. Get one Edge Function's metadata by slug: status, version, verify\_jwt, and entrypoint. It does not return the function source.
- `supabase_list_storage_buckets`: List storage buckets. List the Storage buckets of a project with name, owner, public flag, and timestamps.
- `supabase_list_secret_names`: List secret names. List the names and last-update times of a project's Edge Function secrets. Secret values are never returned. Management API: GET /v1/projects/{ref}/secrets (values removed).
- `supabase_list_migrations`: List applied migrations. List the database migrations applied to a project, by version and name, in order.
- `supabase_get_security_advisors`: Get security advisor findings. Return the security lints for a project (for example tables without row level security, or exposed definitions).
- `supabase_get_performance_advisors`: Get performance advisor findings. Return the performance lints for a project (for example unindexed foreign keys or slow policies).
- `supabase_get_typescript_types`: Generate TypeScript types. Generate TypeScript types for the database schemas of a project (default schema: public).
- `supabase_run_read_only_query`: Run a read-only SQL query. Run one SQL query on a project's database as the read-only role. Writes and DDL are rejected by the database. Use it to inspect data or counts.

### Changes data (4)

- `supabase_set_secrets`: Set Edge Function secrets. Create or overwrite Edge Function secrets for a project (up to 100 per call). Names must not start with SUPABASE\_. Values are sent to Supabase and never echoed back.
- `supabase_delete_secrets`: Delete Edge Function secrets. Delete Edge Function secrets by name. Functions that read a deleted secret stop working until it is set again.
- `supabase_pause_project`: Pause a project. Pause a project. Its database and APIs stop serving requests until it is restarted. Use only when the user asks for it.
- `supabase_restart_project`: Restart a project. Restart a project's services. Open connections are closed during the restart.

### Your UsefulAPI plan (4)

- `supabase_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `supabase_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Supabase tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `supabase_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Supabase (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `supabase_cancel_subscription`: Cancel the paid plan. Cancel every paid Supabase subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run supabase\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Supabase in Claude or ChatGPT?

Find unhealthy projects. Review security and performance advisors. Run a read-only query to check data. Generate TypeScript types for a schema. Manage Edge Function secrets. Inspect Edge Functions. See [what you can do](https://usefulapi.io/supabase/#uses) for the details.

### Is this an official Supabase product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Supabase. The server calls the Supabase API with your own Supabase access, so it sees only the data that your account can see.

### How do I connect Supabase to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Supabase by UsefulAPI** and the URL `https://supabase.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Supabase personal access token**. Then turn on **Supabase by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http supabase https://supabase.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/supabase/#connect).

### How do I connect Supabase to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Supabase by UsefulAPI** and the URL `https://supabase.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Supabase personal access token**. Then install **Supabase by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Supabase MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Supabase personal access token**. See [Before you connect](https://usefulapi.io/supabase/#setup) for where to find it.

### Do I put my Supabase key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Supabase personal access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Supabase credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Supabase API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Supabase.

### Can the AI change my Supabase data?

Yes, if you approve it. 4 of the 19 Supabase tools can create or change data. The other 15 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`supabase_usage_status` is free). They do not change the limits of the Supabase API, which still apply. Each subscription covers this Supabase server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `supabase_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `supabase_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `supabase_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Supabase tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `supabase_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Supabase MCP server page](https://usefulapi.io/supabase/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
