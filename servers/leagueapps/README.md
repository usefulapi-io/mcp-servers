# LeagueApps MCP server

> Read programs, schedules, teams, locations and announcements of a youth-sports site in LeagueApps. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by LeagueApps).

- Server URL: https://leagueapps.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/leagueapps/

## Connect LeagueApps to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name LeagueApps by UsefulAPI, URL https://leagueapps.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=LeagueApps%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fleagueapps.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http leagueapps https://leagueapps.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install leagueapps@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'LeagueApps by UsefulAPI' https://leagueapps.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add leagueapps --url https://leagueapps.usefulapi.io/mcp`, then `codex mcp login leagueapps`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name LeagueApps by UsefulAPI, URL https://leagueapps.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name LeagueApps by UsefulAPI, URL https://leagueapps.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://leagueapps.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **LeagueApps site id** and **LeagueApps Public API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Generate the key in the LeagueApps console: **Connect → API Settings → Generate Public API Key**. The site id is the number after sites/ in your console URL. This server reads public program data only (programs, schedules, teams, locations). The key is used only to call the API on your behalf and is never shown to anyone.

## Example requests

- Which programs are open for registration on our site right now?
- Show the full game schedule for our spring soccer league.
- List the teams in program 2420094 and their divisions.
- Which fields and facilities do we use, and where are they?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this LeagueApps server only.

## Tools (15)

### Read only (11)

- `leagueapps_get_site`: Get site info. Basic information about the connected LeagueApps site: name, subdomain, time zone, URL, logo and theme colors.
- `leagueapps_list_programs`: List programs. List programs (leagues, clubs, camps, tournaments, classes) with full details. Choose states with include\_states (LIVE, UPCOMING, COMPLETED, DRAFT).
- `leagueapps_list_current_programs`: List current programs. List the programs that are open now or upcoming on the site. Good first call to see what the organization runs.
- `leagueapps_get_program`: Get a program. Full details of one program by id: dates, description, pricing, registration state, location.
- `leagueapps_get_program_schedule`: Get a program schedule. The full schedule of a program: games with teams, times, locations and scores, plus events and date notes.
- `leagueapps_list_program_teams`: List program teams. List the teams of a program with division, status and team profile URL.
- `leagueapps_list_locations`: List locations. List the fields, facilities and venues the site uses, with address and sub-locations.
- `leagueapps_get_location`: Get a location. Details of one location by id: address, coordinates and sub-locations.
- `leagueapps_list_sports`: List sports. List the sports that have LIVE or UPCOMING programs on the site (sports with only completed programs are not listed).
- `leagueapps_list_announcements`: List announcements. Site announcements, newest first.
- `leagueapps_list_blog_posts`: List blog posts. Blog posts of the site, newest first, with title, summary and URL.

### Your UsefulAPI plan (4)

- `leagueapps_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `leagueapps_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the LeagueApps tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `leagueapps_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for LeagueApps (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `leagueapps_cancel_subscription`: Cancel the paid plan. Cancel every paid LeagueApps subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run leagueapps\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with LeagueApps in Claude or ChatGPT?

See what programs are open now. Get the full game schedule of a league. List the teams and divisions of a program. Find the fields and venues you use. Draft a newsletter from recent site news. See [what you can do](https://usefulapi.io/leagueapps/#uses) for the details.

### Is this an official LeagueApps product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by LeagueApps. The server calls the LeagueApps API with your own LeagueApps access, so it sees only the data that your account can see.

### How do I connect LeagueApps to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **LeagueApps by UsefulAPI** and the URL `https://leagueapps.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **LeagueApps site id** and **LeagueApps Public API key**. Then turn on **LeagueApps by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http leagueapps https://leagueapps.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/leagueapps/#connect).

### How do I connect LeagueApps to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **LeagueApps by UsefulAPI** and the URL `https://leagueapps.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **LeagueApps site id** and **LeagueApps Public API key**. Then install **LeagueApps by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted LeagueApps MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **LeagueApps site id** and **LeagueApps Public API key**. See [Before you connect](https://usefulapi.io/leagueapps/#setup) for where to find them.

### Do I put my LeagueApps key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **LeagueApps site id** and **LeagueApps Public API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my LeagueApps credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the LeagueApps API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in LeagueApps.

### Can the AI change my LeagueApps data?

All 11 LeagueApps tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`leagueapps_usage_status` is free). They do not change the limits of the LeagueApps API, which still apply. Each subscription covers this LeagueApps server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `leagueapps_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `leagueapps_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `leagueapps_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a LeagueApps tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `leagueapps_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [LeagueApps MCP server page](https://usefulapi.io/leagueapps/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
