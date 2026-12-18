# Happily.ai MCP server

> Read members, survey responses and recognition; send recognition in Happily.ai. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Happily.ai).

- Server URL: https://happily-ai.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/happily-ai/

## Connect Happily.ai to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Happily.ai by UsefulAPI, URL https://happily-ai.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Happily.ai%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fhappily-ai.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http happily-ai https://happily-ai.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install happily-ai@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Happily.ai by UsefulAPI' https://happily-ai.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add happily-ai --url https://happily-ai.usefulapi.io/mcp`, then `codex mcp login happily-ai`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Happily.ai by UsefulAPI, URL https://happily-ai.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Happily.ai by UsefulAPI, URL https://happily-ai.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://happily-ai.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Happily.ai API key** and **Stage of the key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Generate a key at [my.happily.ai/integrations](https://my.happily.ai/integrations). If you do not see that page, ask your Happily.ai Customer Success contact to enable developer access. A key works for one stage only: choose the stage the key was made for. A key acts as your whole company. Your key is used only to call the Happily.ai API on your behalf; it is never shown to anyone.

## Example requests

- Which team members received recognition this month, and for what?
- Show the engagement health score and status for jordan@example.com.
- List our survey questions and the latest responses to one of them.
- Which medals are configured for our recognition program?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Happily.ai server only.

## Tools (12)

### Read only (7)

- `happily_list_members`: List members. List the company's members (name, email, team, talent type). Filter by email, team id, talent type or company id. Returns `members` and `pagination`.
- `happily_get_member_profile`: Get a member's engagement profile. Get one member's engagement profile: impact rating, engagement health score and status, and optional personal context (recent challenges, skills, values). Personal data: ask only for a member the user names.
- `happily_list_questions`: List survey questions. List the survey questions in the company's question bank. Filter by type, skill or dimension. Returns `questions` and `pagination`.
- `happily_list_responses`: List survey responses. List survey responses. Filter by member email, question id and date range. Returns `responses` and `pagination`.
- `happily_list_recognitions`: List received recognition. List recognition (coins and messages) that members received. Filter by recipient email or team name. Returns `recognitions` and `pagination`.
- `happily_get_medal`: Get a medal. Resolve a medal or reward identifier (for example `Kindness`) to the value configured for the company. If the medal is not configured, the value repeats the identifier.
- `happily_list_performance_feedback`: List performance feedback. List performance feedback entries. Filter by member email, reviewer email and date range. Personal data: ask only for people the user names. Returns `feedback` and `pagination`.

### Changes data (1)

- `happily_send_recognition`: Send recognition (gives coins). WRITE: give recognition coins from a sender to named members. This spends the sender's coins and notifies the recipients. Confirm the sender, the recipients, the amount and the message with the user first. Recipients must be explicit emails (no team, cohort or ALL\_MEMBERS).

### Your UsefulAPI plan (4)

- `happily_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `happily_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Happily.ai tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `happily_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Happily.ai (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `happily_cancel_subscription`: Cancel the paid plan. Cancel every paid Happily.ai subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run happily\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Happily.ai in Claude or ChatGPT?

Review the engagement of a team member. Summarize survey responses. See who gets recognition. Send recognition to a colleague. Read performance feedback. See [what you can do](https://usefulapi.io/happily-ai/#uses) for the details.

### Is this an official Happily.ai product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Happily.ai. The server calls the Happily.ai API with your own Happily.ai access, so it sees only the data that your account can see.

### How do I connect Happily.ai to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Happily.ai by UsefulAPI** and the URL `https://happily-ai.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Happily.ai API key** and **Stage of the key**. Then turn on **Happily.ai by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http happily-ai https://happily-ai.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/happily-ai/#connect).

### How do I connect Happily.ai to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Happily.ai by UsefulAPI** and the URL `https://happily-ai.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Happily.ai API key** and **Stage of the key**. Then install **Happily.ai by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Happily.ai MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Happily.ai API key** and **Stage of the key**. See [Before you connect](https://usefulapi.io/happily-ai/#setup) for where to find them.

### Do I put my Happily.ai key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Happily.ai API key** and **Stage of the key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Happily.ai credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Happily.ai API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Happily.ai.

### Can the AI change my Happily.ai data?

Yes, if you approve it. 1 of the 8 Happily.ai tools can create or change data. The other 7 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`happily_usage_status` is free). They do not change the limits of the Happily.ai API, which still apply. Each subscription covers this Happily.ai server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `happily_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `happily_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `happily_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Happily.ai tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `happily_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Happily.ai MCP server page](https://usefulapi.io/happily-ai/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
