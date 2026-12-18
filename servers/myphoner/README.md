# myPhoner MCP server

> Work myPhoner calling lists and leads: search, log call outcomes, add, update and assign leads. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by myPhoner).

- Server URL: https://myphoner.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/myphoner/

## Connect myPhoner to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name myPhoner by UsefulAPI, URL https://myphoner.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=myPhoner%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fmyphoner.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http myphoner https://myphoner.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install myphoner@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'myPhoner by UsefulAPI' https://myphoner.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add myphoner --url https://myphoner.usefulapi.io/mcp`, then `codex mcp login myphoner`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name myPhoner by UsefulAPI, URL https://myphoner.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name myPhoner by UsefulAPI, URL https://myphoner.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://myphoner.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **myPhoner subdomain** and **myPhoner API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

The subdomain is the first part of your myPhoner address (`acme` for acme.myphoner.com). The account key is in myPhoner under **Manage → Configure → Integrations**; a user's personal key is on their preferences page under Credentials and acts with that user's rights. Your key is used only to call the myPhoner API on your behalf; it is never shown to anyone.

## Example requests

- Show the progress of my newest calling list: how many leads are new, call back, won and lost?
- Find the lead with phone number +4512345678 and tell me its state and last comment.
- Mark lead 13722820 for a call back tomorrow at 10:00 with the comment 'asked for a quote'.
- Add Ada Lovelace, Acme Ltd, +4512345678 as a new lead to my Q4 campaign list.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this myPhoner server only.

## Tools (22)

### Read only (9)

- `myphoner_list_lists`: List calling lists. All calling lists (campaigns) in the account: id, name, creation date, number of leads and whether the list guarantees the default fields. Start here to find a list id.
- `myphoner_get_list`: Get a calling list. One calling list with its lead count and its call back / winner / loser / archive / skip categories.
- `myphoner_list_columns`: List the fields of a list. The fields (columns) of a list. The `key` of each is the name to use when creating, updating or finding leads.
- `myphoner_get_list_stats`: Get list statistics. Lead counts of a list by state (new, call back, won, lost, archived) and by category within each state. Use it for campaign progress and conversion questions.
- `myphoner_list_leads`: List the leads in a list. Leads of one list, newest first by creation date (or most recently updated first with order=last\_updated\_first). Each lead has its state (new, call\_back, won, lost, archived), category, scheduled call back, who claimed it and its lead\_data fields.
- `myphoner_get_lead`: Get a lead. One lead with its state, category, claim, duplicates and all lead\_data fields.
- `myphoner_find_leads`: Find leads by field. Exact match on one or more fields of a list, for example a phone number or an email address (to check whether a lead already exists). All fields must match unless match\_all is false.
- `myphoner_search_leads`: Search leads. Free-text search across lead data and activity logs (comments, events), like the search box in myPhoner; optionally limited to some lists. Returns the total hit count and one page of leads.
- `myphoner_get_call`: Get a call. One call made from myPhoner: who called, the number dialed, duration (0 = unanswered), direction, disposition (normal, voicemail, no\_answer, busy ...), state, the lead and list it belongs to, and recording links.

### Changes data (9)

- `myphoner_create_list`: Create a calling list. Create a new, empty calling list with its fields. Creates data in the account (nothing is sent to anyone). Field kinds: none (text), phone, email, url, boolean, integer, date, text (multi-line), options, address.
- `myphoner_create_lead`: Create a lead. Add a new lead to a list. Keys of `fields` are the list's column keys (myphoner\_list\_columns). Creates data only; nothing is sent to the lead. Duplicate detection runs in the background a few minutes later (check detected\_duplicates on the lead afterwards).
- `myphoner_update_lead`: Update lead data. Change field values of an existing lead (only the fields you pass change). Keys of `fields` are the list's column keys (myphoner\_list\_columns). Overwrites the old values; use null to clear one.
- `myphoner_mark_lead_winner`: Mark a lead as winner. Mark a lead as a winner (a won deal). The lead moves to that state and an event is logged on it; nothing is sent to the lead. Optionally add a comment and an existing winner category.
- `myphoner_mark_lead_loser`: Mark a lead as loser. Mark a lead as a loser (not interested / lost). The lead moves to that state and an event is logged on it; nothing is sent to the lead. Optionally add a comment and an existing loser category.
- `myphoner_mark_lead_call_back`: Mark a lead for call back. Schedule a lead for a call back. The lead moves to that state and an event is logged on it; nothing is sent to the lead. Set when with call\_back\_in (minutes) or scheduled\_for; optionally a comment and an existing call back category.
- `myphoner_archive_lead`: Archive a lead. Archive a lead (it leaves the calling queue). The lead moves to that state and an event is logged on it; nothing is sent to the lead. Optionally add a comment and an existing archive category.
- `myphoner_delegate_lead`: Delegate or claim a lead. Give the claim on a lead to a user (the lead then shows up in that agent's queue), identified by user id or email.
- `myphoner_move_lead`: Move a lead to another list. Move a lead to another list. The destination may be the lead's current list, which with release\_claim=true just releases a claimed lead.

### Your UsefulAPI plan (4)

- `myphoner_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `myphoner_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the myPhoner tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `myphoner_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for myPhoner (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `myphoner_cancel_subscription`: Cancel the paid plan. Cancel every paid myPhoner subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run myphoner\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with myPhoner in Claude or ChatGPT?

Check the progress of a calling list. Find a lead by phone number, email or text. Log a call outcome. Add or update leads in a list. Assign or move leads between agents and lists. Create a new calling list. See [what you can do](https://usefulapi.io/myphoner/#uses) for the details.

### Is this an official myPhoner product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by myPhoner. The server calls the myPhoner API with your own myPhoner access, so it sees only the data that your account can see.

### How do I connect myPhoner to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **myPhoner by UsefulAPI** and the URL `https://myphoner.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **myPhoner subdomain** and **myPhoner API key**. Then turn on **myPhoner by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http myphoner https://myphoner.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/myphoner/#connect).

### How do I connect myPhoner to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **myPhoner by UsefulAPI** and the URL `https://myphoner.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **myPhoner subdomain** and **myPhoner API key**. Then install **myPhoner by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted myPhoner MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **myPhoner subdomain** and **myPhoner API key**. See [Before you connect](https://usefulapi.io/myphoner/#setup) for where to find them.

### Do I put my myPhoner key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **myPhoner subdomain** and **myPhoner API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my myPhoner credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the myPhoner API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in myPhoner.

### Can the AI change my myPhoner data?

Yes, if you approve it. 9 of the 18 myPhoner tools can create or change data. The other 9 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`myphoner_usage_status` is free). They do not change the limits of the myPhoner API, which still apply. Each subscription covers this myPhoner server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `myphoner_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `myphoner_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `myphoner_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a myPhoner tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `myphoner_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [myPhoner MCP server page](https://usefulapi.io/myphoner/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
