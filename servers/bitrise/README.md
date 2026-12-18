# Bitrise MCP server

> Read apps, builds, logs and test results; trigger or abort builds in Bitrise. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Bitrise).

- Server URL: https://bitrise.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/bitrise/

## Connect Bitrise to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Bitrise by UsefulAPI, URL https://bitrise.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Bitrise%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fbitrise.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http bitrise https://bitrise.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install bitrise@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Bitrise by UsefulAPI' https://bitrise.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add bitrise --url https://bitrise.usefulapi.io/mcp`, then `codex mcp login bitrise`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Bitrise by UsefulAPI, URL https://bitrise.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Bitrise by UsefulAPI, URL https://bitrise.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://bitrise.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Bitrise personal access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in your Bitrise account under **Personal access tokens**. Your token is used only to call the Bitrise API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Why did the last iOS build on main fail? Show me the failed steps.
- Which of our builds failed this week, and on which branches?
- Trigger the production workflow on the release branch.
- List the failing tests in build 4821 of the Android app.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Bitrise server only.

## Tools (23)

### Read only (17)

- `bitrise_get_profile`: Get my profile. Get the profile of the account that owns the token: username, slug and email. Use it to check the token works.
- `bitrise_list_organizations`: List organizations. List the organizations (workspaces) the token's user belongs to, with their slugs. Use these slugs for the organization tools.
- `bitrise_get_organization`: Get an organization. Get one organization by slug with the details the API returns.
- `bitrise_list_available_stacks`: List available stacks. List the build stacks (OS images) Bitrise offers to builds.
- `bitrise_search_steps`: Search Bitrise steps. Find build steps in the Bitrise step library by a search phrase. Filter by category or maintainer (use 'bitrise' for official steps only).
- `bitrise_list_apps`: List apps. List the apps the token can access, optionally filtered by title or project type (ios, android, ...). Sort by last build or creation time.
- `bitrise_get_app`: Get an app. Get one app by slug: title, project type, provider, repository owner and slug, status and visibility.
- `bitrise_list_build_workflows`: List app workflows. List the workflows of an app (the names you pass as workflow\_id when you trigger a build).
- `bitrise_get_bitrise_yml`: Get the bitrise.yml of an app. Get the current bitrise.yml configuration of an app: its workflows, steps and triggers.
- `bitrise_list_builds`: List builds of an app. List the builds of one app, newest first. Filter by branch, workflow, status, commit message, trigger type or date. Use next to page.
- `bitrise_list_all_builds`: List builds across apps. List builds across all apps the token can see, or only one owner's apps. Filter by status or whether the build is on hold.
- `bitrise_get_build`: Get a build. Get one build by slug: status, branch, commit, workflow, start and finish times, abort reason and credit cost.
- `bitrise_get_build_log_summary`: Get build step summary. Get the per-step summary of a build: each step's status, duration and error. Filter by step status (for example failed) or by step id.
- `bitrise_get_build_log`: Get a build log. Get the full raw log of a build, downloaded through the signed link Bitrise returns (valid 10 minutes). The output is cut to max\_chars and keeps the END of the log, where the failure usually is. Large logs use many tokens: prefer bitrise\_get\_build\_log\_summary first.
- `bitrise_get_build_test_results`: Get build test results. Get the test results of a build: test suites and test cases with status, duration and failure messages. Filter to failed tests with status \['failed', 'error'\].
- `bitrise_list_build_artifacts`: List build artifacts. List the artifacts of a build (IPA, APK, logs, test reports) with their slugs and sizes.
- `bitrise_list_pipelines`: List pipelines of an app. List the pipelines and standalone builds of one app, newest first. Filter by branch, pipeline name, workflow, status or date.

### Changes data (2)

- `bitrise_trigger_build`: Trigger a build. Start a new build of an app on a branch, tag or commit with one workflow. Costs build credits and runs on the app's CI. Pass only the fields you need.
- `bitrise_abort_build`: Abort a build. Abort a running build. The build stops and cannot resume; a rebuild starts a new build.

### Your UsefulAPI plan (4)

- `bitrise_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `bitrise_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Bitrise tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `bitrise_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Bitrise (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `bitrise_cancel_subscription`: Cancel the paid plan. Cancel every paid Bitrise subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run bitrise\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Bitrise in Claude or ChatGPT?

Find out why a build failed. List the failing tests of a build. Read the end of a build log. Start a build on a release branch. Abort a build that runs too long. See [what you can do](https://usefulapi.io/bitrise/#uses) for the details.

### Is this an official Bitrise product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Bitrise. The server calls the Bitrise API with your own Bitrise access, so it sees only the data that your account can see.

### How do I connect Bitrise to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Bitrise by UsefulAPI** and the URL `https://bitrise.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Bitrise personal access token**. Then turn on **Bitrise by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http bitrise https://bitrise.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/bitrise/#connect).

### How do I connect Bitrise to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Bitrise by UsefulAPI** and the URL `https://bitrise.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Bitrise personal access token**. Then install **Bitrise by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Bitrise MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Bitrise personal access token**. See [Before you connect](https://usefulapi.io/bitrise/#setup) for where to find it.

### Do I put my Bitrise key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Bitrise personal access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Bitrise credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Bitrise API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Bitrise.

### Can the AI change my Bitrise data?

Yes, if you approve it. 2 of the 19 Bitrise tools can create or change data. The other 17 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`bitrise_usage_status` is free). They do not change the limits of the Bitrise API, which still apply. Each subscription covers this Bitrise server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `bitrise_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `bitrise_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `bitrise_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Bitrise tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `bitrise_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Bitrise MCP server page](https://usefulapi.io/bitrise/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
