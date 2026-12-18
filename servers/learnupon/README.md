# LearnUpon MCP server

> List users and enrollments, and enroll users in courses in LearnUpon. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by LearnUpon).

- Server URL: https://learnupon.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/learnupon/

## Connect LearnUpon to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name LearnUpon by UsefulAPI, URL https://learnupon.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=LearnUpon%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Flearnupon.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http learnupon https://learnupon.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install learnupon@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'LearnUpon by UsefulAPI' https://learnupon.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add learnupon --url https://learnupon.usefulapi.io/mcp`, then `codex mcp login learnupon`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name LearnUpon by UsefulAPI, URL https://learnupon.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name LearnUpon by UsefulAPI, URL https://learnupon.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://learnupon.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **LearnUpon portal name**, **API key username** and **API key password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

As a portal admin, open **Settings → Integrations → API Keys**. Use an existing key pair, or select **Generate New Keys**: LearnUpon then invalidates every older key, so other integrations stop working. The portal name is the part before `.learnupon.com`. Your keys are used only to call your portal's API on your behalf and to derive a private account id; they are never shown to anyone. API access depends on your LearnUpon plan.

## Example requests

- Which learners are enrolled in the course 'Onboarding basics' and how far have they got?
- Find the user anna@example.com and show their enrollments.
- Enroll jordan@example.com in the course 'Security awareness' with a due date of 2027-03-31.
- Which completions were recorded for user 12345 this year?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this LearnUpon server only.

## Tools (14)

### Read only (9)

- `learnupon_list_users`: List users. List the users of the portal, 500 per page. Check pagination.has\_next\_page and request the next page for more.
- `learnupon_find_user`: Find a user. Find one user by email or username. Give one of the two. LearnUpon API: GET /users/search?email= or ?username=.
- `learnupon_get_user`: Get a user. Get one user by numeric user id.
- `learnupon_list_custom_user_data_fields`: List custom user data fields. List the custom user data field definitions of the portal (their labels and types). It returns definitions, not values.
- `learnupon_search_courses`: Search courses. Search courses by name (pattern match, case-insensitive) or by course\_id. Returns published courses unless include\_draft is true.
- `learnupon_search_enrollments`: Search enrollments. Find enrollments by user (user\_id, email or username) or by course (course\_id or course\_name). Give at least one of these. Optional date\_from and date\_to filter on the enrollment's updated\_at date.
- `learnupon_get_enrollment`: Get an enrollment. Get one enrollment by its enrollment\_id, with status, progress and dates.
- `learnupon_get_enrollment_modules`: List modules of an enrollment. List the modules of one enrollment, with the learner's progress on each.
- `learnupon_list_markcompletes`: List completions. List mark-complete records: completions set by an admin or by the API (status completed, passed or failed, score, date). Filter by id, user\_id, enrollment\_id or course\_id.

### Changes data (1)

- `learnupon_enroll_user`: Enroll a user in a course. Enroll one user in one course, so the learner gets access and the course appears in their list. Give the user (email or username) and the course (course\_id or course\_name). Optional due\_date (advisory) and expires\_at (hard end of access), both YYYY-MM-DD. Sends no invitation email by itself.

### Your UsefulAPI plan (4)

- `learnupon_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `learnupon_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the LearnUpon tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `learnupon_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for LearnUpon (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `learnupon_cancel_subscription`: Cancel the paid plan. Cancel every paid LearnUpon subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run learnupon\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with LearnUpon in Claude or ChatGPT?

Check a learner's progress in a course. Look up a learner and their enrollments. Review completions for a period. Enroll a learner in a course. See [what you can do](https://usefulapi.io/learnupon/#uses) for the details.

### Is this an official LearnUpon product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by LearnUpon. The server calls the LearnUpon API with your own LearnUpon access, so it sees only the data that your account can see.

### How do I connect LearnUpon to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **LearnUpon by UsefulAPI** and the URL `https://learnupon.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **LearnUpon portal name**, **API key username** and **API key password**. Then turn on **LearnUpon by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http learnupon https://learnupon.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/learnupon/#connect).

### How do I connect LearnUpon to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **LearnUpon by UsefulAPI** and the URL `https://learnupon.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **LearnUpon portal name**, **API key username** and **API key password**. Then install **LearnUpon by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted LearnUpon MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **LearnUpon portal name**, **API key username** and **API key password**. See [Before you connect](https://usefulapi.io/learnupon/#setup) for where to find them.

### Do I put my LearnUpon key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **LearnUpon portal name**, **API key username** and **API key password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my LearnUpon credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the LearnUpon API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in LearnUpon.

### Can the AI change my LearnUpon data?

Yes, if you approve it. 1 of the 10 LearnUpon tools can create or change data. The other 9 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`learnupon_usage_status` is free). They do not change the limits of the LearnUpon API, which still apply. Each subscription covers this LearnUpon server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `learnupon_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `learnupon_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `learnupon_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a LearnUpon tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `learnupon_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [LearnUpon MCP server page](https://usefulapi.io/learnupon/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
