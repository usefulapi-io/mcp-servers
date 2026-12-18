# Recruitis MCP server

> Read candidates, positions, checklists, hiring NPS and offers in Recruitis. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Recruitis).

- Server URL: https://recruitis.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/recruitis/

## Connect Recruitis to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Recruitis by UsefulAPI, URL https://recruitis.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Recruitis%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Frecruitis.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http recruitis https://recruitis.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install recruitis@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Recruitis by UsefulAPI' https://recruitis.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add recruitis --url https://recruitis.usefulapi.io/mcp`, then `codex mcp login recruitis`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Recruitis by UsefulAPI, URL https://recruitis.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Recruitis by UsefulAPI, URL https://recruitis.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://recruitis.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Recruitis company API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Recruitis under **API settings** (Integration). Use a company token, not a personal one. Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- How many candidates did we get for our open positions in October?
- Which positions were opened in the last three months and how many answers does each have?
- Show the hiring managers' NPS ratings from this quarter with their comments.
- Show the hiring proposal for application 1234.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Recruitis server only.

## Tools (13)

### Read only (9)

- `recruitis_get_account`: Get API account. Show the company and token behind the API key: company name, token permissions and expiry. Use it to check the connection.
- `recruitis_list_candidates`: List candidates (BI). List candidates created in a date range, with status, source, state history, interview dates, hiring dates, rejection reason and an offer summary. date\_from and date\_to are inclusive candidate creation dates (yyyy-mm-dd). The range must not exceed 3 months. Paging stops after the first 10000 records: narrow the range for more.
- `recruitis_get_candidate`: Get candidate (BI). Show one BI candidate row by its id: status, state history, interviews, hiring dates, rejection, notes and offer summary.
- `recruitis_list_positions`: List positions (BI). List job positions created in a date range, with title, end date, answer count, offer request, author, sharing, filters and publication channels. date\_from and date\_to are inclusive position creation dates (yyyy-mm-dd). The range must not exceed 3 months. Paging stops after the first 10000 records: narrow the range for more.
- `recruitis_get_position`: Get position (BI). Show one job position by id, with its places, filters, publication channels and author.
- `recruitis_list_checklists`: List checklist states (BI). List checklist fill states in a date range: status, timeliness, the answer, checklist, item, offer, flow and author. date\_from and date\_to are inclusive checklist fill date (last state change) dates (yyyy-mm-dd). The range must not exceed 3 months. Paging stops after the first 10000 records: narrow the range for more.
- `recruitis_list_nps`: List hiring NPS answers (BI). List hiring-manager NPS answers in a date range: rating, opinion, position and flow names, and the recruiters. date\_from and date\_to are inclusive NPS sent date dates (yyyy-mm-dd). The range must not exceed 3 months. Paging stops after the first 10000 records: narrow the range for more.
- `recruitis_get_candidate_personal_data`: Get candidate personal data. Show a candidate's personal-data form fields and custom fields. This is personal data: use it only for the customer's own hiring.
- `recruitis_get_answer_offer`: Get hiring proposal (offer). Show the latest hiring proposal (offer) for an answer, the application of one candidate to one position: data, approval and template fields.

### Your UsefulAPI plan (4)

- `recruitis_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `recruitis_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Recruitis tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `recruitis_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Recruitis (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `recruitis_cancel_subscription`: Cancel the paid plan. Cancel every paid Recruitis subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run recruitis\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Recruitis in Claude or ChatGPT?

Count candidates and positions for a period. Trace the history of one candidate. Check checklist progress in a period. Review hiring-manager feedback. Read the hiring proposal for an application. See [what you can do](https://usefulapi.io/recruitis/#uses) for the details.

### Is this an official Recruitis product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Recruitis. The server calls the Recruitis API with your own Recruitis access, so it sees only the data that your account can see.

### How do I connect Recruitis to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Recruitis by UsefulAPI** and the URL `https://recruitis.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Recruitis company API token**. Then turn on **Recruitis by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http recruitis https://recruitis.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/recruitis/#connect).

### How do I connect Recruitis to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Recruitis by UsefulAPI** and the URL `https://recruitis.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Recruitis company API token**. Then install **Recruitis by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Recruitis MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Recruitis company API token**. See [Before you connect](https://usefulapi.io/recruitis/#setup) for where to find it.

### Do I put my Recruitis key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Recruitis company API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Recruitis credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Recruitis API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Recruitis.

### Can the AI change my Recruitis data?

All 9 Recruitis tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`recruitis_usage_status` is free). They do not change the limits of the Recruitis API, which still apply. Each subscription covers this Recruitis server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `recruitis_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `recruitis_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `recruitis_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Recruitis tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `recruitis_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Recruitis MCP server page](https://usefulapi.io/recruitis/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
