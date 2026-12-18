# FreshLearn MCP server

> Read members, enrollments, completions and payments; enroll and unenroll members in FreshLearn. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by FreshLearn).

- Server URL: https://freshlearn.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/freshlearn/

## Connect FreshLearn to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name FreshLearn by UsefulAPI, URL https://freshlearn.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=FreshLearn%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ffreshlearn.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http freshlearn https://freshlearn.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install freshlearn@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'FreshLearn by UsefulAPI' https://freshlearn.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add freshlearn --url https://freshlearn.usefulapi.io/mcp`, then `codex mcp login freshlearn`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name FreshLearn by UsefulAPI, URL https://freshlearn.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name FreshLearn by UsefulAPI, URL https://freshlearn.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://freshlearn.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **FreshLearn API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in FreshLearn Admin → **Settings → User**: open your user and copy the **API Key**. Your key is used only to call the FreshLearn API on your behalf; it is never shown to anyone.

## Example requests

- How many members joined our academy this month?
- Who completed the Operations 101 course in the last 30 days?
- Enroll jane@example.com in course 157636 with transaction TX-1001.
- Show the last 20 payments that failed.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this FreshLearn server only.

## Tools (19)

### Read only (11)

- `freshlearn_list_members`: List members. List and search members, newest first. Filter by exact email, free text, source or creation time. Cursor-paginated: pass pageInfo.nextCursor back as cursor.
- `freshlearn_get_member`: Get member. Retrieve one member by ID.
- `freshlearn_count_members`: Count members. Count members that match the same filters as freshlearn\_list\_members.
- `freshlearn_list_course_enrollments`: List course enrollments. List course enrollments, newest first. Filter by member email, course, pricing plan or enrollment time. Cursor-paginated.
- `freshlearn_get_course_enrollment`: Get course enrollment. Retrieve one course enrollment by ID.
- `freshlearn_list_course_completions`: List course completions. List members who completed a course (completion of 100% or more), most recent first. Cursor-paginated.
- `freshlearn_get_course_structure`: Get course structure. Return a course's structure: modules and chapters. Only enabled modules and published chapters are returned.
- `freshlearn_list_product_enrollments`: List product enrollments. List enrollments for one product type (bundle, digital download or masterclass), newest first. The type is required. Cursor-paginated.
- `freshlearn_list_payments`: List payments. List and search payments, newest first. Filter by member email, status, payment platform, amount or time. Cursor-paginated.
- `freshlearn_get_payment`: Get payment. Retrieve one payment by ID.
- `freshlearn_list_assessment_results`: List assessment results. List assessment attempts, newest first: member, course, score and pass/fail, with per-question results. Cursor-paginated.

### Changes data (4)

- `freshlearn_create_member`: Create member. Create a new member in the FreshLearn account. email, fullName and source are required. Creates a real member record.
- `freshlearn_update_member`: Update member. Update an existing member, matched by email. The email itself cannot change. fullName and source are required. Setting the same values again has no further effect.
- `freshlearn_enroll_member_in_course`: Enroll member in course. Enroll an existing member in a course with a payment record. courseId, planId, memberEmail, transactionId and source are required. Grants course access.
- `freshlearn_unenroll_member_from_course`: Unenroll member from course. Remove a member's enrollment from a course, which removes their access. If the member is not enrolled, nothing changes.

### Your UsefulAPI plan (4)

- `freshlearn_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `freshlearn_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the FreshLearn tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `freshlearn_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for FreshLearn (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `freshlearn_cancel_subscription`: Cancel the paid plan. Cancel every paid FreshLearn subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run freshlearn\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with FreshLearn in Claude or ChatGPT?

Count and list members. Find who completed a course. Review payments. Review assessment results. Create a member and enroll them. Remove a member from a course. See [what you can do](https://usefulapi.io/freshlearn/#uses) for the details.

### Is this an official FreshLearn product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by FreshLearn. The server calls the FreshLearn API with your own FreshLearn access, so it sees only the data that your account can see.

### How do I connect FreshLearn to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **FreshLearn by UsefulAPI** and the URL `https://freshlearn.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **FreshLearn API key**. Then turn on **FreshLearn by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http freshlearn https://freshlearn.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/freshlearn/#connect).

### How do I connect FreshLearn to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **FreshLearn by UsefulAPI** and the URL `https://freshlearn.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **FreshLearn API key**. Then install **FreshLearn by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted FreshLearn MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **FreshLearn API key**. See [Before you connect](https://usefulapi.io/freshlearn/#setup) for where to find it.

### Do I put my FreshLearn key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **FreshLearn API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my FreshLearn credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the FreshLearn API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in FreshLearn.

### Can the AI change my FreshLearn data?

Yes, if you approve it. 4 of the 15 FreshLearn tools can create or change data. The other 11 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`freshlearn_usage_status` is free). They do not change the limits of the FreshLearn API, which still apply. Each subscription covers this FreshLearn server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `freshlearn_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `freshlearn_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `freshlearn_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a FreshLearn tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `freshlearn_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [FreshLearn MCP server page](https://usefulapi.io/freshlearn/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
