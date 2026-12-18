# Teachable MCP server

> List courses, students and sales, enroll users and read webhooks in Teachable. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Teachable).

- Server URL: https://teachable.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/teachable/

## Connect Teachable to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Teachable by UsefulAPI, URL https://teachable.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Teachable%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fteachable.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http teachable https://teachable.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install teachable@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Teachable by UsefulAPI' https://teachable.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add teachable --url https://teachable.usefulapi.io/mcp`, then `codex mcp login teachable`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Teachable by UsefulAPI, URL https://teachable.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Teachable by UsefulAPI, URL https://teachable.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://teachable.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Teachable school API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Teachable → **Settings → API** → Create API Key. Only school owners can create keys, and the API needs the Growth plan or higher. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which students are enrolled in our onboarding course, and how far have they got?
- Show me the sales transactions from last week, including refunds.
- Enroll the user with ID 4821 in the spring cohort course.
- Which of our webhook deliveries failed in the last day?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Teachable server only.

## Tools (19)

### Read only (12)

- `teachable_list_courses`: List courses. List the courses at your school, with name, publish state and author. Good first call to find course ids.
- `teachable_get_course`: Get course. Fetch one course by ID, with its lectures and sections.
- `teachable_list_course_enrollments`: List course enrollments. List the active students enrolled in one course, with their progress. Filter by enrolment date.
- `teachable_get_course_progress`: Get student course progress. Fetch one student's progress through one course: completed lectures and sections.
- `teachable_get_lecture`: Get lecture. Fetch the content of one lecture in a course: text, attachments and video metadata.
- `teachable_list_users`: List users. List the users (students, owners, affiliates) of your school. Filter by email.
- `teachable_get_user`: Get user. Fetch one user by ID, with their role, sign-in details and course enrollments.
- `teachable_list_pricing_plans`: List pricing plans. List the pricing plans at your school.
- `teachable_get_pricing_plan`: Get pricing plan. Fetch one pricing plan by ID. Only course pricing plans are supported.
- `teachable_list_transactions`: List transactions. List sales transactions at your school. New sales can take up to two minutes to appear.
- `teachable_list_webhooks`: List webhooks. List the webhooks configured for your school.
- `teachable_list_webhook_events`: List webhook deliveries. List the delivery attempts of one webhook, with HTTP status codes. Use it to find failing deliveries.

### Changes data (3)

- `teachable_enroll_user`: Enroll user in course. Enroll an existing user in a course. The student gets access to the course at once.
- `teachable_unenroll_user`: Unenroll user from course. Remove a user's access to a course. The student loses access at once. Use only when the user asked for it.
- `teachable_update_user`: Update user name or source. Change a user's name or signup source (src). No other profile field can be changed.

### Your UsefulAPI plan (4)

- `teachable_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `teachable_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Teachable tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `teachable_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Teachable (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `teachable_cancel_subscription`: Cancel the paid plan. Cancel every paid Teachable subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run teachable\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Teachable in Claude or ChatGPT?

Track student progress through a course. Read the content of a lecture. Review recent sales. Find failing webhook deliveries. Enroll a user in a course. Look up a student and their enrollments. See [what you can do](https://usefulapi.io/teachable/#uses) for the details.

### Is this an official Teachable product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Teachable. The server calls the Teachable API with your own Teachable access, so it sees only the data that your account can see.

### How do I connect Teachable to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Teachable by UsefulAPI** and the URL `https://teachable.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Teachable school API key**. Then turn on **Teachable by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http teachable https://teachable.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/teachable/#connect).

### How do I connect Teachable to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Teachable by UsefulAPI** and the URL `https://teachable.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Teachable school API key**. Then install **Teachable by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Teachable MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Teachable school API key**. See [Before you connect](https://usefulapi.io/teachable/#setup) for where to find it.

### Do I put my Teachable key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Teachable school API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Teachable credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Teachable API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Teachable.

### Can the AI change my Teachable data?

Yes, if you approve it. 3 of the 15 Teachable tools can create or change data. The other 12 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`teachable_usage_status` is free). They do not change the limits of the Teachable API, which still apply. Each subscription covers this Teachable server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `teachable_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `teachable_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `teachable_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Teachable tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `teachable_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Teachable MCP server page](https://usefulapi.io/teachable/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
