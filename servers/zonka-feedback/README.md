# Zonka Feedback MCP server

> Read surveys, responses, contacts, devices and tasks; create survey links in Zonka Feedback. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Zonka Feedback).

- Server URL: https://zonka-feedback.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/zonka-feedback/

## Connect Zonka Feedback to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Zonka Feedback by UsefulAPI, URL https://zonka-feedback.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Zonka%20Feedback%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fzonka-feedback.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http zonka-feedback https://zonka-feedback.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install zonka-feedback@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Zonka Feedback by UsefulAPI' https://zonka-feedback.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add zonka-feedback --url https://zonka-feedback.usefulapi.io/mcp`, then `codex mcp login zonka-feedback`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Zonka Feedback by UsefulAPI, URL https://zonka-feedback.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Zonka Feedback by UsefulAPI, URL https://zonka-feedback.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://zonka-feedback.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Data centre** and **Zonka Feedback API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the token in Zonka Feedback → **Company Settings → Developers → API**. Only an Admin user can make it, and it has that Admin's full access to every survey and contact. Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Show me the NPS responses from the last 7 days with detractor scores, and which location each came from.
- Which of our survey links expire in the next 3 days?
- How many email surveys were opened but not answered for our main survey this month?
- List the open follow-up tasks assigned to our support team.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Zonka Feedback server only.

## Tools (25)

### Read only (20)

- `zonka_list_workspaces`: List workspaces. List the workspaces in the Zonka Feedback account. Good first call to see how surveys are grouped.
- `zonka_list_surveys`: List surveys. List the surveys in the account, optionally for one workspace. Use the survey ids with the response tools.
- `zonka_get_survey`: Get a survey. Get the details of one survey: its name, questions and settings.
- `zonka_list_locations`: List locations. List the locations in the account (for example stores or branches).
- `zonka_get_location`: Get a location. Get the details of one location.
- `zonka_list_responses`: List responses. List feedback responses in the account, newest first. Filter by date, survey, tags, channel, or NPS/CES/CSAT rating. Page with the nextAfter value from the previous call.
- `zonka_get_response`: Get a response. Get the full details of one response: answers, scores, contact, location and agent.
- `zonka_list_contacts`: List contacts. List the contacts in the account. Filter by survey, location, channel, segment, or bounce and unsubscribe state. Page with the nextAfter value.
- `zonka_get_contact`: Get a contact. Get one contact by its Zonka id or its external id.
- `zonka_list_contact_segments`: List contact segments. List the contact segments (formerly lists) in the account.
- `zonka_list_survey_links`: List survey links. List the active single-use survey links for one survey.
- `zonka_get_survey_link`: Get a survey link. Get the details of one survey link: status, contact, attributes and expiry.
- `zonka_list_devices`: List devices. List the feedback devices (kiosks, tablets) registered to the account.
- `zonka_get_device`: Get a device. Get the details of one device.
- `zonka_get_device_uptime`: Get device uptime. Get the total uptime of one or more devices in a time range.
- `zonka_get_device_responses`: Get device response counts. Get the total response count of one or more devices in a time range.
- `zonka_list_users`: List users. List the users of the account, optionally by role or label.
- `zonka_get_user`: Get a user. Get the details of one user.
- `zonka_list_tasks`: List tasks. List the follow-up tasks in the account, filtered by status, type or assignee.
- `zonka_list_distribution_logs`: List distribution logs. List the log of survey sends for one survey and one channel (email, SMS or WhatsApp) in a date range: sent, opened and responded status.

### Changes data (1)

- `zonka_create_survey_link`: Create a survey link. Create one single-use survey link for one respondent and return it. Zonka does NOT send it to anyone: the caller shares the link. Default expiry is 72 hours.

### Your UsefulAPI plan (4)

- `zonka_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `zonka_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Zonka Feedback tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `zonka_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Zonka Feedback (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `zonka_cancel_subscription`: Cancel the paid plan. Cancel every paid Zonka Feedback subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run zonka\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Zonka Feedback in Claude or ChatGPT?

Review feedback responses and NPS ratings. Check survey links and their expiry. Check survey sends in a period. Track follow-up tasks by owner. Check kiosk uptime and response counts. Create a survey link for one respondent. See [what you can do](https://usefulapi.io/zonka-feedback/#uses) for the details.

### Is this an official Zonka Feedback product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Zonka Feedback. The server calls the Zonka Feedback API with your own Zonka Feedback access, so it sees only the data that your account can see.

### How do I connect Zonka Feedback to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Zonka Feedback by UsefulAPI** and the URL `https://zonka-feedback.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Data centre** and **Zonka Feedback API token**. Then turn on **Zonka Feedback by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http zonka-feedback https://zonka-feedback.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/zonka-feedback/#connect).

### How do I connect Zonka Feedback to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Zonka Feedback by UsefulAPI** and the URL `https://zonka-feedback.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Data centre** and **Zonka Feedback API token**. Then install **Zonka Feedback by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Zonka Feedback MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Data centre** and **Zonka Feedback API token**. See [Before you connect](https://usefulapi.io/zonka-feedback/#setup) for where to find them.

### Do I put my Zonka Feedback key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Data centre** and **Zonka Feedback API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Zonka Feedback credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Zonka Feedback API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Zonka Feedback.

### Can the AI change my Zonka Feedback data?

Yes, if you approve it. 1 of the 21 Zonka Feedback tools can create or change data. The other 20 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`zonka_usage_status` is free). They do not change the limits of the Zonka Feedback API, which still apply. Each subscription covers this Zonka Feedback server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `zonka_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `zonka_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `zonka_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Zonka Feedback tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `zonka_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Zonka Feedback MCP server page](https://usefulapi.io/zonka-feedback/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
