# Senta MCP server

> Review Senta clients, contacts and jobs, and update client records or add notes. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Senta).

- Server URL: https://senta.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/senta/

## Connect Senta to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Senta by UsefulAPI, URL https://senta.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Senta%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsenta.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http senta https://senta.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install senta@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Senta by UsefulAPI' https://senta.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add senta --url https://senta.usefulapi.io/mcp`, then `codex mcp login senta`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Senta by UsefulAPI, URL https://senta.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Senta by UsefulAPI, URL https://senta.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://senta.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Senta workspace name** and **Senta API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

The workspace name is the part before **.senta.co** in your Senta address. Create the key in Senta under **Settings → Users → Add integration**, then generate its API key (generating a new key stops the old one). The key acts as that integration user and sees your client data. Your key is used only to call the Senta API on your behalf; it is never shown to anyone.

## Example requests

- Find the client Watchful Cobweb and show me their contacts.
- Which jobs are overdue for my clients right now?
- List the clients in my Prospects client list.
- Add a note to Hidden Cobweb: phoned about the VAT return, call back Friday.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per practice workspace, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per practice workspace, 100,000 tool calls / month
- Max: $95/mo · $950/yr per practice workspace, 1,000,000 tool calls / month

Each paid plan covers this Senta server only.

## Tools (11)

### Read only (4)

- `senta_search_clients`: Search clients. Find the practice's clients by keywords. Returns matching clients with their id (`_id`) and name (`title`). Use the id with senta\_get\_client, senta\_list\_jobs or senta\_add\_note.
- `senta_get_client`: Get a client. Read one client: name, state, type, business area, contacts (name, email, mobile, shareholding), address and the other fields the practice configured.
- `senta_list_client_view`: List clients in a saved client list. Read a saved client list of the practice (the same filter and columns as in the Senta app). The view id is the last part of the list's address: https://\<practice\>.senta.co/c/l/v08a361263f4a has the view id v08a361263f4a. Column names are the list's column titles (for example "Client name", "State").
- `senta_list_jobs`: List jobs. List jobs (id, client id `cid`, job template id `wid`, title and main date). Filter by client, job template or status (pending, ready, overdue, completed, cancelled). With no filter this is every job of the practice, so filter when you can.

### Changes data (3)

- `senta_create_client`: Create a client. WRITE: create a new client (company) in the practice. A name (title) is required; the other fields depend on the practice's own client form. Returns the new client with its id. Check senta\_search\_clients first so you do not create a duplicate.
- `senta_update_client`: Update a client. WRITE: partially update an existing client; only submitted properties are changed, per Senta's Client API. Read current contacts with senta\_get\_client before editing them and pass the contact details to update or add. Changing clientstate or enabling a service can start jobs in Senta. There is no delete tool.
- `senta_add_note`: Add a note to a client. WRITE: add a note to a client, optionally attached to one of its jobs. The text may contain simple HTML. Returns the note.

### Your UsefulAPI plan (4)

- `senta_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `senta_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Senta tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `senta_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Senta (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `senta_cancel_subscription`: Cancel the paid plan. Cancel every paid Senta subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run senta\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Senta in Claude or ChatGPT?

Review a client and their contacts. Review overdue work. Record a client follow-up. Update selected client details. See [what you can do](https://usefulapi.io/senta/#uses) for the details.

### Is this an official Senta product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Senta. The server calls the Senta API with your own Senta access, so it sees only the data that your account can see.

### How do I connect Senta to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Senta by UsefulAPI** and the URL `https://senta.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Senta workspace name** and **Senta API key**. Then turn on **Senta by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http senta https://senta.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/senta/#connect).

### How do I connect Senta to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Senta by UsefulAPI** and the URL `https://senta.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Senta workspace name** and **Senta API key**. Then install **Senta by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Senta MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Senta workspace name** and **Senta API key**. See [Before you connect](https://usefulapi.io/senta/#setup) for where to find them.

### Do I put my Senta key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Senta workspace name** and **Senta API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Senta credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Senta API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Senta.

### Can the AI change my Senta data?

Yes, if you approve it. 3 of the 7 Senta tools can create or change data. The other 4 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`senta_usage_status` is free). They do not change the limits of the Senta API, which still apply. Each subscription covers this Senta server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `senta_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `senta_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `senta_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Senta tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `senta_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Senta MCP server page](https://usefulapi.io/senta/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
