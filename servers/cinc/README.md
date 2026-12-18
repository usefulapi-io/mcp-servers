# CINC MCP server

> Read leads, notes, texts and deals; create and change leads, add notes, manage labels in CINC. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by CINC).

- Server URL: https://cinc.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/cinc/

## Connect CINC to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name CINC by UsefulAPI, URL https://cinc.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=CINC%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fcinc.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http cinc https://cinc.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install cinc@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'CINC by UsefulAPI' https://cinc.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add cinc --url https://cinc.usefulapi.io/mcp`, then `codex mcp login cinc`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name CINC by UsefulAPI, URL https://cinc.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name CINC by UsefulAPI, URL https://cinc.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://cinc.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you sign in with your CINC account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

CINC gives API access only to brokers and site owners. This server reads your agents, leads, notes, text messages, deals and labels. It creates or changes leads, notes and labels when you ask it to.

## Example requests

- Which leads registered this week and are still unworked?
- Show me the notes and text messages of the lead jane@example.com.
- Add a call note to this lead and move her to the next pipeline stage.
- Which lead sources brought the most closed leads this year?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this CINC server only.

## Tools (23)

### Read only (13)

- `cinc_get_me`: Get the signed-in user. The CINC user who connected this server: id, username and roles (such as broker or owner).
- `cinc_list_agents`: List agents. List the agents, brokers, lenders and partners of the CINC site with name, contact data, roles, status and last login. Use it to turn an agent id into a name.
- `cinc_get_agent`: Get an agent. One agent with contact data, roles, status, company and last login.
- `cinc_search_leads`: Search leads. Search or list the leads of the CINC site. All filters combine with AND. Returns contact data, status, source, buyer and seller data and assigned agent ids. It does not return labels, the pipeline stage, listings or seller properties (use cinc\_get\_lead), and CINC cannot search by label or pipeline stage. Dates are UTC.
- `cinc_get_lead`: Get a lead. One lead with everything CINC stores: contact data, buyer and seller data, pipeline stage and history, labels, assigned agents, favorited and recommended listings, email and text permissions, and whether phone automation is allowed. Use `fields` to read only some parts.
- `cinc_list_lead_notes`: List a lead's notes. The notes of one lead, newest first: category, author id, date and pin. CINC's list has no note text, so this tool also reads the text of the first notes of the page (with\_content, default 10, at most 20). For the text of another note, use cinc\_get\_note.
- `cinc_get_note`: Get a note. One lead note with its full text.
- `cinc_list_lead_texts`: List a lead's text messages. The text messages (SMS) between one lead and the team, with the sender, the time and whether CINC's AI wrote the message. This tool cannot send a text message.
- `cinc_list_deals`: List deals. List all purchase and listing deals of the site: stage, status, price, commission (a fraction: 0.025 is 2.5%), fees, dates, property, leads and agents. CINC has no deal filters: read the pages and filter the result.
- `cinc_get_deal`: Get a deal. One deal with stage, status, price, commission, fees, dates and property.
- `cinc_list_lead_deals`: List a lead's deals. All deals of one lead.
- `cinc_list_labels`: List lead labels. List the lead labels of the site with id, name, color and group. CINC shows labels only if shared labels are on for the site. More than one label can have the same name.
- `cinc_lead_report`: Lead report. Count the leads that registered in a period, by source, primary agent or month: all leads, unworked, in progress, closed, trash, buyers, sellers, the oldest unworked lead and the closed percentage (closed leads of all leads that are not in the trash). It uses each lead's status now. Dates are UTC. Period: at most 366 days; it reads at most 10000 leads, and complete=false means that there are more: use a shorter period. Report: on the Free plan each list shows only its first 5 rows; Pro, Pro+ and Max show every row.

### Changes data (6)

- `cinc_create_lead`: Create a lead. WRITE: create a lead. The email address is the lead's unique key in CINC. The tool first looks for a lead with this email and stops if there is one (change that lead with cinc\_update\_lead). If another system adds the same email at that moment, CINC updates that lead, and the result says created=false. Without is\_buyer and is\_seller, CINC makes the lead a buyer. Without source, CINC shows this connector as the source.
- `cinc_update_lead`: Update a lead. WRITE: change the given fields of one lead: contact data, buyer and seller data, status, pipeline stage or assigned agents. Other fields stay the same. CINC does not allow a change of the email address, and this tool cannot move a lead to the trash.
- `cinc_add_note`: Add a note to a lead. WRITE: add a note to one lead. CINC notifies the lead's assigned agent unless you give notify\_agent\_ids; an empty list notifies no one.
- `cinc_create_label`: Create a lead label. WRITE: create a lead label for the whole site. If a label with this name exists, CINC returns the newest one and creates nothing.
- `cinc_apply_labels`: Add labels to a lead. WRITE: add labels to one lead. CINC skips a label it cannot apply and does not say so, so this tool reads the lead again and lists such labels in not\_applied.
- `cinc_remove_labels`: Remove labels from a lead. WRITE: remove labels from one lead. CINC skips a label it cannot remove and does not say so, so this tool reads the lead again and lists such labels in not\_removed.

### Your UsefulAPI plan (4)

- `cinc_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `cinc_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the CINC tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `cinc_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for CINC (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `cinc_cancel_subscription`: Cancel the paid plan. Cancel every paid CINC subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run cinc\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with CINC in Claude or ChatGPT?

Find the leads that came in this week. Prepare a call with one lead. Review the deals of a lead. Compare lead sources for a period. Add a new lead with a first note. Tag leads with labels after a call. See [what you can do](https://usefulapi.io/cinc/#uses) for the details.

### Is this an official CINC product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by CINC. The server calls the CINC API with your own CINC access, so it sees only the data that your account can see.

### How do I connect CINC to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **CINC by UsefulAPI** and the URL `https://cinc.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the **CINC** login page: sign in and approve the access. Then turn on **CINC by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http cinc https://cinc.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/cinc/#connect).

### How do I connect CINC to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **CINC by UsefulAPI** and the URL `https://cinc.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the **CINC** login page: sign in and approve the access. Then install **CINC by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted CINC MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

A CINC account. You sign in to CINC and approve the access. You do not need an API key.

### Do I add an Authorization header to the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you sign in with your CINC account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my CINC credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the CINC API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. You can revoke the access in CINC at any time.

### Can the AI change my CINC data?

Yes, if you approve it. 6 of the 19 CINC tools can create or change data. The other 13 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`cinc_usage_status` is free). They do not change the limits of the CINC API, which still apply. Each subscription covers this CINC server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `cinc_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `cinc_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `cinc_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a CINC tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `cinc_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [CINC MCP server page](https://usefulapi.io/cinc/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
