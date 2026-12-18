# LearnWorlds MCP server

> Check LearnWorlds courses, learners, progress, grades and payments, and enroll or tag users. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by LearnWorlds).

- Server URL: https://learnworlds.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/learnworlds/

## Connect LearnWorlds to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name LearnWorlds by UsefulAPI, URL https://learnworlds.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=LearnWorlds%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Flearnworlds.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http learnworlds https://learnworlds.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install learnworlds@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'LearnWorlds by UsefulAPI' https://learnworlds.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add learnworlds --url https://learnworlds.usefulapi.io/mcp`, then `codex mcp login learnworlds`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name LearnWorlds by UsefulAPI, URL https://learnworlds.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name LearnWorlds by UsefulAPI, URL https://learnworlds.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://learnworlds.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **School URL**, **API Client ID** and **Access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

All three are in your school admin → **Settings → Developers → API**: the school URL is the host of the **API URL** shown there (a bare subdomain like `myschool` also works), the **Client ID** is listed there, and the access token is created under **Access Tokens → Create** (tokens expire — reconnect with a new one when it does). API access is only available on LearnWorlds plans that include it. Your credentials are used only to call your school's API on your behalf and to derive a private account id; they are never shown to anyone.

## Example requests

- How many students are enrolled in each of my courses?
- Show course progress for the student at learner@example.com.
- Which payments came in last week and for which products?
- Tag the student at learner@example.com as VIP in my school.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this LearnWorlds server only.

## Tools (24)

### Read only (15)

- `learnworlds_list_courses`: List courses. List the school's courses, newest first, 50 per page — title, price fields, access (paid/free/draft...), categories and author. A cheap way to confirm the credentials work.
- `learnworlds_get_course`: Get a course. Fetch one course by id (its slug).
- `learnworlds_get_course_contents`: Get course contents. The course outline: its sections (with drip-feed settings) and the learning activities (videos, PDFs, SCORM, assessments, certificates...) in each, with their ids.
- `learnworlds_get_course_analytics`: Get course analytics. Course-level analytics: students, learning units, average score and success rate, total study time, average time to finish, social interactions and certificates issued.
- `learnworlds_list_course_users`: List users enrolled in a course. The users enrolled in one course, newest first (20 per page by default).
- `learnworlds_get_course_grades`: Get course grades. Assessment grades of the users enrolled in a course — per user and learning unit, with submission time.
- `learnworlds_list_users`: List users. List the school's users, newest first (20 per page by default), filterable by status, role, tags, registration date and custom fields. All filters are ANDed.
- `learnworlds_get_user`: Get a user. Fetch one user by id or email — profile, role, tags, sign-up fields, UTMs and last login.
- `learnworlds_list_user_courses`: List a user's course enrollments. The courses a user is enrolled in, with enrollment and expiry dates (50 per page).
- `learnworlds_get_user_course_progress`: Get a user's progress in a course. A user's progress in one course — status, progress rate, average score, time on course, completed units, and a per-section / per-activity breakdown.
- `learnworlds_list_payments`: List payments. List payments, newest first (50 per page by default) — product, price, discount, tax, coupon, affiliate, gateway and billing info. All filters are ANDed.
- `learnworlds_get_payment`: Get a payment. Fetch one payment by payment id or transaction id.
- `learnworlds_list_certificates`: List certificates. Certificates awarded, newest first (20 per page), for a course and/or a user — at least one of course\_id or user\_id is required.
- `learnworlds_list_user_groups`: List user groups. List the school's user groups (cohorts / B2B seats), newest first — title, products, group managers, capacity and tags.
- `learnworlds_list_event_logs`: List event logs. The school's activity log (50 per page) — registrations, logins, purchases, enrollments, course completions, certificates, subscription changes and more, filterable by user, activity and time.

### Changes data (5)

- `learnworlds_create_user`: Create a user. WRITE: create a learner account. Deliberately no password or admin flag — set send\_registration\_email so the learner sets their own password.
- `learnworlds_update_user`: Update a user. WRITE: update a user's email, username, marketing consent, sign-up fields or tags. Only the fields you pass are sent. Passing `tags` REPLACES the tag list — use learnworlds\_update\_user\_tags to add/remove individual tags.
- `learnworlds_update_user_tags`: Attach or detach user tags. WRITE: add (attach) or remove (detach) tags on a user, leaving their other tags untouched. Reversible with the opposite action.
- `learnworlds_enroll_user`: Enroll a user in a product. WRITE: manually enroll a user in a course, bundle or subscription. This grants access and records a manual enrollment at the given price (use 0 for a free grant) — it does not charge the learner's card. Optionally emails the learner.
- `learnworlds_add_user_to_group`: Add a user to a user group. WRITE: add an existing user to a user group (which may enroll them in the group's products).

### Your UsefulAPI plan (4)

- `learnworlds_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `learnworlds_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the LearnWorlds tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `learnworlds_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for LearnWorlds (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `learnworlds_cancel_subscription`: Cancel the paid plan. Cancel every paid LearnWorlds subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run learnworlds\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with LearnWorlds in Claude or ChatGPT?

Check enrollment and results of a course. Check how a student is doing. Review grades and certificates of a course. Review payments and what was bought. Read the outline of a course. Add, enroll, tag or group a learner. See [what you can do](https://usefulapi.io/learnworlds/#uses) for the details.

### Is this an official LearnWorlds product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by LearnWorlds. The server calls the LearnWorlds API with your own LearnWorlds access, so it sees only the data that your account can see.

### How do I connect LearnWorlds to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **LearnWorlds by UsefulAPI** and the URL `https://learnworlds.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **School URL**, **API Client ID** and **Access token**. Then turn on **LearnWorlds by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http learnworlds https://learnworlds.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/learnworlds/#connect).

### How do I connect LearnWorlds to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **LearnWorlds by UsefulAPI** and the URL `https://learnworlds.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **School URL**, **API Client ID** and **Access token**. Then install **LearnWorlds by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted LearnWorlds MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **School URL**, **API Client ID** and **Access token**. See [Before you connect](https://usefulapi.io/learnworlds/#setup) for where to find them.

### Do I put my LearnWorlds key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **School URL**, **API Client ID** and **Access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my LearnWorlds credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the LearnWorlds API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in LearnWorlds.

### Can the AI change my LearnWorlds data?

Yes, if you approve it. 5 of the 20 LearnWorlds tools can create or change data. The other 15 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`learnworlds_usage_status` is free). They do not change the limits of the LearnWorlds API, which still apply. Each subscription covers this LearnWorlds server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `learnworlds_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `learnworlds_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `learnworlds_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a LearnWorlds tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `learnworlds_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [LearnWorlds MCP server page](https://usefulapi.io/learnworlds/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
