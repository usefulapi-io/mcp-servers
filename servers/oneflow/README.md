# Oneflow MCP server

> Read contracts, parties, data fields and files; create draft contracts and comments in Oneflow. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Oneflow).

- Server URL: https://oneflow.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/oneflow/

## Connect Oneflow to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Oneflow by UsefulAPI, URL https://oneflow.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Oneflow%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Foneflow.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http oneflow https://oneflow.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install oneflow@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Oneflow by UsefulAPI' https://oneflow.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add oneflow --url https://oneflow.usefulapi.io/mcp`, then `codex mcp login oneflow`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Oneflow by UsefulAPI, URL https://oneflow.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Oneflow by UsefulAPI, URL https://oneflow.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://oneflow.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Oneflow API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Oneflow → **Marketplace → API tokens** (Custom integration). The token is shown only once. Optionally add the email of an active Oneflow user, so requests use that user's permissions; without it the token acts as an admin.

## Example requests

- Which contracts in our workspace are still waiting for signatures?
- Show me the parties and signing status of contract 10015.
- Create a draft contract from our NDA template in the Sales workspace.
- Which contracts expire in the next 60 days? Check their data fields.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Oneflow server only.

## Tools (20)

### Read only (13)

- `oneflow_get_account`: Get account information. Get information about the connected Oneflow account (name, country, logo and similar).
- `oneflow_list_users`: List users. List users of the Oneflow account, with their ids, names, emails and active state. Use an email from here as user\_email for other tools.
- `oneflow_list_workspaces`: List workspaces. List the workspaces the acting user can see. Workspace ids are needed to create contracts.
- `oneflow_list_folders`: List folders. List folders with their workspaces. Folder ids can be passed to oneflow\_create\_contract.
- `oneflow_list_templates`: List templates. List contract templates available to the acting user. Template ids are needed to create contracts.
- `oneflow_list_tags`: List tags. List the tags of the account. Tag ids can be passed to oneflow\_create\_contract.
- `oneflow_list_contracts`: List contracts. List contracts, filterable by state, workspace, folder, template, tag, or a free-text query. Use it to find a contract id before the other contract tools.
- `oneflow_get_contract`: Get a contract. Get one contract by id: name, state, workspace, folder, tags and timestamps.
- `oneflow_list_contract_parties`: List contract parties. List the parties (counterparties and the owner side) of a contract, with their participants.
- `oneflow_get_contract_participant`: Get a contract participant. Get one participant of a party in a contract (name, email, signing state).
- `oneflow_list_contract_data_fields`: List contract data fields. List the data fields of a contract with their custom ids and current values (for example dates, prices, names).
- `oneflow_list_contract_files`: List contract files. List the files of a contract: the contract PDF, verification, attachments. Returns metadata and ids, not file contents.
- `oneflow_list_contract_comments`: List contract comments. List the comments on a contract. Oneflow requires an acting user for this call, so user\_email (or ONEFLOW\_USER\_EMAIL) must be set.

### Changes data (3)

- `oneflow_create_contract`: Create a draft contract. Create a DRAFT contract from a template in a workspace. It does not publish the contract, so nobody is sent a link to sign. Needs workspace\_id and template\_id (from oneflow\_list\_workspaces and oneflow\_list\_templates).
- `oneflow_update_contract_data_fields`: Update contract data fields. Set the values of one or more data fields on a contract. Many fields can only change before the contract is signed.
- `oneflow_create_contract_comment`: Add a contract comment. Add a comment to a contract, optionally as a reply to parent\_id.

### Your UsefulAPI plan (4)

- `oneflow_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `oneflow_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Oneflow tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `oneflow_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Oneflow (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `oneflow_cancel_subscription`: Cancel the paid plan. Cancel every paid Oneflow subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run oneflow\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Oneflow in Claude or ChatGPT?

Find contracts and check their state. Review parties and signing status. Read data fields and files. Look up workspaces, templates and folders. Create a draft contract from a template. Update data fields or add a comment. See [what you can do](https://usefulapi.io/oneflow/#uses) for the details.

### Is this an official Oneflow product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Oneflow. The server calls the Oneflow API with your own Oneflow access, so it sees only the data that your account can see.

### How do I connect Oneflow to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Oneflow by UsefulAPI** and the URL `https://oneflow.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Oneflow API token**. Then turn on **Oneflow by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http oneflow https://oneflow.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/oneflow/#connect).

### How do I connect Oneflow to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Oneflow by UsefulAPI** and the URL `https://oneflow.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Oneflow API token**. Then install **Oneflow by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Oneflow MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Oneflow API token**. See [Before you connect](https://usefulapi.io/oneflow/#setup) for where to find it.

### Do I put my Oneflow key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Oneflow API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Oneflow credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Oneflow API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Oneflow.

### Can the AI change my Oneflow data?

Yes, if you approve it. 3 of the 16 Oneflow tools can create or change data. The other 13 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`oneflow_usage_status` is free). They do not change the limits of the Oneflow API, which still apply. Each subscription covers this Oneflow server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `oneflow_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `oneflow_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `oneflow_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Oneflow tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `oneflow_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Oneflow MCP server page](https://usefulapi.io/oneflow/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
