# MemberArea MCP server

> Read members, courses, orders and subscriptions; create members and enroll them in MemberArea. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by MemberArea).

- Server URL: https://memberarea.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/memberarea/

## Connect MemberArea to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name MemberArea by UsefulAPI, URL https://memberarea.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=MemberArea%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fmemberarea.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http memberarea https://memberarea.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install memberarea@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'MemberArea by UsefulAPI' https://memberarea.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add memberarea --url https://memberarea.usefulapi.io/mcp`, then `codex mcp login memberarea`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name MemberArea by UsefulAPI, URL https://memberarea.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name MemberArea by UsefulAPI, URL https://memberarea.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://memberarea.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **MemberArea API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the key in your MemberArea admin under **Settings → API**. It starts with **mak_** and is shown once. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which members joined this week, and which course are they enrolled in?
- Find the member with the email address anna@example.com and tell me their course progress.
- Enroll the member with this UUID in the onboarding course.
- List the orders from the last 7 days and the subscriptions that are active.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this MemberArea server only.

## Tools (22)

### Read only (14)

- `memberarea_get_account`: Get API key context. Return the API key's context: the MemberArea it belongs to and the linked user. Good first call to confirm the connection.
- `memberarea_list_members`: List members. List members of the MemberArea, with optional search, tag, status and incremental-sync filters. Returns records in data and paging in meta.
- `memberarea_get_member`: Get a member. Return one member by UUID, optionally with tags.
- `memberarea_find_member_by_email`: Find a member by email. Look up one member by exact email address within the MemberArea.
- `memberarea_list_member_courses`: List a member's courses. List every course a member is enrolled in, with their progress.
- `memberarea_list_courses`: List courses. List the courses of the MemberArea. Set published=true for live courses only, or false for drafts.
- `memberarea_get_course`: Get a course. Return one course by UUID.
- `memberarea_list_course_members`: List members enrolled in a course. List the members directly enrolled in a course, with their progress. The key needs both courses:read and members:read.
- `memberarea_list_tags`: List tags. List the member tags of the MemberArea.
- `memberarea_list_products`: List products. List the products the MemberArea sells.
- `memberarea_list_orders`: List orders. List orders, with optional filters by status, member, email and creation date.
- `memberarea_get_order`: Get an order. Return one order by id.
- `memberarea_list_subscriptions`: List subscriptions. List subscriptions, with optional filters by status and member.
- `memberarea_list_events`: List events. List events, optionally within a date range.

### Changes data (4)

- `memberarea_create_member`: Create a member. WRITE: create a new member in the MemberArea. Not safe to repeat: a second call creates a second member. Check with memberarea\_find\_member\_by\_email first.
- `memberarea_update_member`: Update a member. WRITE: change a member's name, email or language. Send only the fields to change.
- `memberarea_attach_tag`: Attach a tag to a member. WRITE: attach one tag to one member. Repeating the call leaves the member with the same tag.
- `memberarea_enroll_member`: Enroll a member in a course. WRITE: grant a member access to a course. This changes what the member can open. Required key scope: courses:write.

### Your UsefulAPI plan (4)

- `memberarea_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `memberarea_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the MemberArea tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `memberarea_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for MemberArea (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `memberarea_cancel_subscription`: Cancel the paid plan. Cancel every paid MemberArea subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run memberarea\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with MemberArea in Claude or ChatGPT?

Find a member and read their courses. List members and tags. Review courses and who is enrolled. Review orders and subscriptions. Create a member and attach a tag. Enroll a member in a course. See [what you can do](https://usefulapi.io/memberarea/#uses) for the details.

### Is this an official MemberArea product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by MemberArea. The server calls the MemberArea API with your own MemberArea access, so it sees only the data that your account can see.

### How do I connect MemberArea to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **MemberArea by UsefulAPI** and the URL `https://memberarea.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **MemberArea API key**. Then turn on **MemberArea by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http memberarea https://memberarea.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/memberarea/#connect).

### How do I connect MemberArea to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **MemberArea by UsefulAPI** and the URL `https://memberarea.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **MemberArea API key**. Then install **MemberArea by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted MemberArea MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **MemberArea API key**. See [Before you connect](https://usefulapi.io/memberarea/#setup) for where to find it.

### Do I put my MemberArea key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **MemberArea API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my MemberArea credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the MemberArea API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in MemberArea.

### Can the AI change my MemberArea data?

Yes, if you approve it. 4 of the 18 MemberArea tools can create or change data. The other 14 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`memberarea_usage_status` is free). They do not change the limits of the MemberArea API, which still apply. Each subscription covers this MemberArea server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `memberarea_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `memberarea_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `memberarea_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a MemberArea tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `memberarea_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [MemberArea MCP server page](https://usefulapi.io/memberarea/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
