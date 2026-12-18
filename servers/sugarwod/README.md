# SugarWOD MCP server

> Read athletes, workouts, scores and movements; change an athlete's name or email in SugarWOD. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by SugarWOD).

- Server URL: https://sugarwod.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/sugarwod/

## Connect SugarWOD to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name SugarWOD by UsefulAPI, URL https://sugarwod.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=SugarWOD%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsugarwod.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http sugarwod https://sugarwod.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install sugarwod@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'SugarWOD by UsefulAPI' https://sugarwod.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add sugarwod --url https://sugarwod.usefulapi.io/mcp`, then `codex mcp login sugarwod`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name SugarWOD by UsefulAPI, URL https://sugarwod.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name SugarWOD by UsefulAPI, URL https://sugarwod.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://sugarwod.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **SugarWOD API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

The gym owner creates it in SugarWOD at **/gyms/settings/developer-keys**. Your key is used only to call the SugarWOD API on your behalf and to derive a private account id. By connecting, you accept the SugarWOD API Terms of Service (app.sugarwod.com/developers-terms-of-service).

## Example requests

- Who are the athletes at our gym who are coaches?
- What workouts are scheduled on our Workout of the Day track this week?
- Which athletes logged a score for yesterday's workout?
- Find the athlete who signed up with jo@example.com and change their last name.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this SugarWOD server only.

## Tools (19)

### Read only (14)

- `sugarwod_get_box`: Get the gym. Get the gym (SugarWOD calls it the affiliate or box) this API key belongs to: name, address and logo. Good first call to confirm the key works.
- `sugarwod_get_account_owner`: Get the account owner. Get the athlete who is the registered owner of the gym's SugarWOD account.
- `sugarwod_list_athletes`: List athletes. List the gym's athletes, coaches and owners, one page at a time. Filter with role. Use skip and limit to page through the list.
- `sugarwod_get_athlete`: Get an athlete. Get one athlete of the gym by id: name, email, gender, coach or owner flags and last login.
- `sugarwod_find_athlete_by_email`: Find an athlete by email. Find the gym's athlete who registered with this email address.
- `sugarwod_list_tracks`: List tracks. List the gym's tracks: the calendars of workouts for groups, such as Workout of the Day or a barbell club. Use a track id with sugarwod\_list\_workouts. Pages of 25 by default; links.next in the reply gives the next page.
- `sugarwod_list_workouts`: List workouts. List the gym's workouts for one date or a date range (7 days at most), optionally for one track. Workouts are scheduled by date, not by class time. Pages of 25 by default; links.next in the reply gives the next page.
- `sugarwod_get_workout`: Get a workout. Get one scheduled workout by id: title, description, score type, date, track and movements.
- `sugarwod_list_workout_athletes`: List athletes who logged a workout. List the athletes who logged a score for one workout. Pages of 25 by default; links.next in the reply gives the next page.
- `sugarwod_list_benchmarks_by_category`: List benchmark workouts. List the SugarWOD library's benchmark workouts in one category (Girls, Heroes, Games, gymnastics, notable or custom).
- `sugarwod_get_benchmark`: Get a benchmark workout. Get one benchmark workout by id: title, description, score type, category and movements.
- `sugarwod_list_movements`: List movements. List movements in the SugarWOD library (for example Box Jump, Back Squat, Wall Ball). Pages of 25 by default; links.next in the reply gives the next page.
- `sugarwod_get_movement`: Get a movement. Get one movement by id: name and its videos.
- `sugarwod_get_barbell_lift`: Get a barbell lift. Get one barbell lift by id (for example Back Squat or Hang Power Clean): name, category and its movements.

### Changes data (1)

- `sugarwod_update_athlete`: Update an athlete. Change an athlete's first name, last name or email in the gym's SugarWOD. Give at least one field. Only these three fields can be changed through the API. Changes the live gym record; the same values give the same result on a repeat call.

### Your UsefulAPI plan (4)

- `sugarwod_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `sugarwod_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the SugarWOD tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `sugarwod_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for SugarWOD (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `sugarwod_cancel_subscription`: Cancel the paid plan. Cancel every paid SugarWOD subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run sugarwod\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with SugarWOD in Claude or ChatGPT?

Find the coaches and owners of the gym. Find an athlete by email. See the workouts on a track this week. Review who logged a score for a workout. Correct an athlete's name or email. See [what you can do](https://usefulapi.io/sugarwod/#uses) for the details.

### Is this an official SugarWOD product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by SugarWOD. The server calls the SugarWOD API with your own SugarWOD access, so it sees only the data that your account can see.

### How do I connect SugarWOD to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **SugarWOD by UsefulAPI** and the URL `https://sugarwod.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **SugarWOD API key**. Then turn on **SugarWOD by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http sugarwod https://sugarwod.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/sugarwod/#connect).

### How do I connect SugarWOD to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **SugarWOD by UsefulAPI** and the URL `https://sugarwod.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **SugarWOD API key**. Then install **SugarWOD by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted SugarWOD MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **SugarWOD API key**. See [Before you connect](https://usefulapi.io/sugarwod/#setup) for where to find it.

### Do I put my SugarWOD key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **SugarWOD API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my SugarWOD credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the SugarWOD API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in SugarWOD.

### Can the AI change my SugarWOD data?

Yes, if you approve it. 1 of the 15 SugarWOD tools can create or change data. The other 14 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`sugarwod_usage_status` is free). They do not change the limits of the SugarWOD API, which still apply. Each subscription covers this SugarWOD server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `sugarwod_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `sugarwod_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `sugarwod_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a SugarWOD tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `sugarwod_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [SugarWOD MCP server page](https://usefulapi.io/sugarwod/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
