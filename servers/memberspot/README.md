# Memberspot MCP server

> Read members, offers, courses, exams and progress; grant offers and set properties in Memberspot. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Memberspot).

- Server URL: https://memberspot.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/memberspot/

## Connect Memberspot to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Memberspot by UsefulAPI, URL https://memberspot.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Memberspot%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fmemberspot.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http memberspot https://memberspot.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install memberspot@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Memberspot by UsefulAPI' https://memberspot.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add memberspot --url https://memberspot.usefulapi.io/mcp`, then `codex mcp login memberspot`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Memberspot by UsefulAPI, URL https://memberspot.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Memberspot by UsefulAPI, URL https://memberspot.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://memberspot.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Memberspot API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find or create it in Memberspot → **Settings → Integrations → API Keys**. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which members of our school finished the onboarding course this month?
- Show me the offers that member jane@example.com has, and when they expire.
- Grant the Spring Cohort offer to a new member by email.
- Which exam results failed the required percentage in the last 30 days?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Memberspot server only.

## Tools (21)

### Read only (14)

- `memberspot_get_school`: Get school for API key. Return the Memberspot school that the API key belongs to. Good first call to confirm the connection.
- `memberspot_list_offers`: List offers. List all offers (products that grant course access) of the school with their ids and linked course ids.
- `memberspot_list_courses`: List courses. List all courses of the school with id, name, type and description.
- `memberspot_list_exams`: List exams. List all exams of the school with examId, name, required percentage and question count.
- `memberspot_list_exam_results`: List exam results. List the results of members who took one exam, one page at a time.
- `memberspot_list_custom_user_properties`: List custom user properties. List the custom member properties defined for the school, with their type and options.
- `memberspot_list_users`: List members. List members of the school, one page at a time. Filter by offer, course or active state. Returns nextPage for the next call.
- `memberspot_find_member_by_email`: Find member by email. Return one member by email with progress, custom properties and login data, or null if not found.
- `memberspot_find_member_by_uid`: Find member by uid. Return one member by uid with progress, custom properties and login data, or null if not found.
- `memberspot_list_member_offers`: List a member's offers. List the offers of one member with their grant date, expiry date and lock reason.
- `memberspot_list_course_progress_by_email`: List course progress by email. List the course progress of all courses for one member, identified by email, one page at a time.
- `memberspot_list_course_progress_by_uid`: List course progress by uid. List the course progress of all courses for one member, identified by uid, one page at a time.
- `memberspot_get_course_progress_by_email`: Get course progress by email. Return one member's progress in one course, identified by email.
- `memberspot_get_course_progress_by_uid`: Get course progress by uid. Return one member's progress in one course, identified by uid.

### Changes data (3)

- `memberspot_grant_offer_by_email`: Grant an offer to a member by email. WRITE: grant a member access to an offer by email. Gives course access, so confirm with the user first.
- `memberspot_set_offer_state`: Set an offer's state for a member. WRITE: turn one offer of a member on or off, by email.
- `memberspot_set_custom_property`: Set a custom property for a member. WRITE: set one custom property of a member by email. An empty or missing value sets it to an empty string.

### Your UsefulAPI plan (4)

- `memberspot_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `memberspot_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Memberspot tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `memberspot_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Memberspot (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `memberspot_cancel_subscription`: Cancel the paid plan. Cancel every paid Memberspot subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run memberspot\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Memberspot in Claude or ChatGPT?

Check a member's progress in a course. Check a member's offers and expiry dates. Review exam results against the required percentage. Grant an offer to a member. Turn one offer on or off for a member. Set a custom property for a member. See [what you can do](https://usefulapi.io/memberspot/#uses) for the details.

### Is this an official Memberspot product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Memberspot. The server calls the Memberspot API with your own Memberspot access, so it sees only the data that your account can see.

### How do I connect Memberspot to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Memberspot by UsefulAPI** and the URL `https://memberspot.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Memberspot API key**. Then turn on **Memberspot by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http memberspot https://memberspot.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/memberspot/#connect).

### How do I connect Memberspot to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Memberspot by UsefulAPI** and the URL `https://memberspot.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Memberspot API key**. Then install **Memberspot by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Memberspot MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Memberspot API key**. See [Before you connect](https://usefulapi.io/memberspot/#setup) for where to find it.

### Do I put my Memberspot key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Memberspot API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Memberspot credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Memberspot API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Memberspot.

### Can the AI change my Memberspot data?

Yes, if you approve it. 3 of the 17 Memberspot tools can create or change data. The other 14 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`memberspot_usage_status` is free). They do not change the limits of the Memberspot API, which still apply. Each subscription covers this Memberspot server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `memberspot_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `memberspot_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `memberspot_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Memberspot tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `memberspot_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Memberspot MCP server page](https://usefulapi.io/memberspot/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
