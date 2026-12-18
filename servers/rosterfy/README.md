# Rosterfy MCP server

> Read people, events, training and rewards; assign and remove people on shifts in Rosterfy. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Rosterfy).

- Server URL: https://rosterfy.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/rosterfy/

## Connect Rosterfy to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Rosterfy by UsefulAPI, URL https://rosterfy.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Rosterfy%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Frosterfy.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http rosterfy https://rosterfy.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install rosterfy@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Rosterfy by UsefulAPI' https://rosterfy.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add rosterfy --url https://rosterfy.usefulapi.io/mcp`, then `codex mcp login rosterfy`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Rosterfy by UsefulAPI, URL https://rosterfy.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Rosterfy by UsefulAPI, URL https://rosterfy.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://rosterfy.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Rosterfy account name**, **Client id (personal access client)**, **Client secret**, **Integration user email** and **Integration user password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Use a **dedicated integration user**, not a person's own login. Your client secret and the integration user's password are stored **encrypted** in this connection's grant and used only to call the Rosterfy API for you. The account must have API access on its Rosterfy plan.

## Example requests

- Which shifts on my next event still have no one assigned?
- List the people who hold the first-aid certificate.
- How many reward points does this volunteer have?
- Put Alex on the Saturday morning shift as a team leader.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Rosterfy server only.

## Tools (19)

### Read only (13)

- `rosterfy_get_current_user`: Get the current user. Return the signed-in integration user: their profile, what they may do, and their user type. A quick check that the connection works.
- `rosterfy_list_users`: List users. List the people on the account, one page at a time, with their contact details and custom attributes. Use filter to find someone, for example attr name with operator like.
- `rosterfy_get_user`: Get a user. Return one person's full record, with their subscription and verification state.
- `rosterfy_list_events`: List events. List the events on the account, one page at a time. An event holds shifts; each shift has statuses that rosterfy\_assign\_user\_to\_shift needs.
- `rosterfy_get_event`: Get an event. Return one event: when and where it runs, who may see it, and the shift status defaults each shift inherits.
- `rosterfy_list_shift_assignments`: List shift assignments. List the people on one shift, with their status and check-in times, one page at a time.
- `rosterfy_get_shift_assignment`: Get a shift assignment. Return one person's place on one shift: their status, check-in and check-out times, break and any rating.
- `rosterfy_list_training_modules`: List training modules. List the training modules the account can use, including modules from an account above it.
- `rosterfy_list_training_assignments`: List training assignments. List the people assigned to one training module, with each person's status and progress.
- `rosterfy_list_certificate_holders`: List certificate holders. List the people a certificate was issued to, one row per issue. Give certificate\_id for one certificate, or leave it out for all.
- `rosterfy_get_reward_balance`: Get a reward point balance. Return one user's reward point balance: the points they hold now and who they belong to.
- `rosterfy_list_reports`: List reports. List the account's reports and their generation state, one page at a time. This does not regenerate any report.
- `rosterfy_get_report`: Get a report. Return one report's definition and its generation state (queued, processing, completed or failed). This does not regenerate it.

### Changes data (2)

- `rosterfy_assign_user_to_shift`: Assign a user to a shift. Put one person on one shift at the status you give. Read the status id from rosterfy\_get\_event first. A status the account treats as cancelled, or a full shift, is refused with a 422.
- `rosterfy_remove_user_from_shift`: Remove a user from a shift. Take one person off one shift. The assignment is soft-deleted, so the history stays. On a linked series, the first call returns a 400 that asks about later shifts; repeat the call with repeat set to true to remove them from those too.

### Your UsefulAPI plan (4)

- `rosterfy_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `rosterfy_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Rosterfy tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `rosterfy_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Rosterfy (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `rosterfy_cancel_subscription`: Cancel the paid plan. Cancel every paid Rosterfy subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run rosterfy\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Rosterfy in Claude or ChatGPT?

Find who is on each shift of an event. Find the people who hold a certificate. Track training progress. Look up a volunteer's reward points. Put a person on a shift. See [what you can do](https://usefulapi.io/rosterfy/#uses) for the details.

### Is this an official Rosterfy product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Rosterfy. The server calls the Rosterfy API with your own Rosterfy access, so it sees only the data that your account can see.

### How do I connect Rosterfy to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Rosterfy by UsefulAPI** and the URL `https://rosterfy.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Rosterfy account name**, **Client id (personal access client)**, **Client secret**, **Integration user email** and **Integration user password**. Then turn on **Rosterfy by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http rosterfy https://rosterfy.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/rosterfy/#connect).

### How do I connect Rosterfy to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Rosterfy by UsefulAPI** and the URL `https://rosterfy.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Rosterfy account name**, **Client id (personal access client)**, **Client secret**, **Integration user email** and **Integration user password**. Then install **Rosterfy by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Rosterfy MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Rosterfy account name**, **Client id (personal access client)**, **Client secret**, **Integration user email** and **Integration user password**. See [Before you connect](https://usefulapi.io/rosterfy/#setup) for where to find them.

### Do I put my Rosterfy key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Rosterfy account name**, **Client id (personal access client)**, **Client secret**, **Integration user email** and **Integration user password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Rosterfy credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Rosterfy API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Rosterfy.

### Can the AI change my Rosterfy data?

Yes, if you approve it. 2 of the 15 Rosterfy tools can create or change data. The other 13 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`rosterfy_usage_status` is free). They do not change the limits of the Rosterfy API, which still apply. Each subscription covers this Rosterfy server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `rosterfy_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `rosterfy_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `rosterfy_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Rosterfy tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `rosterfy_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Rosterfy MCP server page](https://usefulapi.io/rosterfy/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
