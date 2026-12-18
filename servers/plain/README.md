# Plain MCP server

> Read support threads and customers; add notes, labels, assignments and priority in Plain. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Plain).

- Server URL: https://plain.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/plain/

## Connect Plain to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Plain by UsefulAPI, URL https://plain.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Plain%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fplain.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http plain https://plain.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install plain@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Plain by UsefulAPI' https://plain.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add plain --url https://plain.usefulapi.io/mcp`, then `codex mcp login plain`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Plain by UsefulAPI, URL https://plain.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Plain by UsefulAPI, URL https://plain.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://plain.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Plain API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Plain under **Settings → Machine users & agents**: add a machine user, then add an API key with only the permissions you need. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Show me all urgent support threads that are still open.
- Which threads are assigned to me, and what is the oldest one?
- Find the customer with the email address jane@example.com and show their open threads.
- Add an internal note to this customer's thread saying the refund is approved.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Plain server only.

## Tools (18)

### Read only (6)

- `plain_get_workspace`: Get workspace. Get the Plain workspace this API key belongs to: id, name, public name and domain names. No arguments. Plain GraphQL query: myWorkspace.
- `plain_list_threads`: List threads. List support threads (conversations) with optional filters: statuses (TODO, SNOOZED, DONE), priorities (0 urgent to 3 low), customer ids, assignee user ids, label type ids, and whether a thread is assigned. Optional sort by CREATED\_AT, STATUS\_CHANGED\_AT, PRIORITY, LAST\_INBOUND\_MESSAGE\_AT or CLOSEST\_TO\_BREACH\_SLA. Paginate with `after` (endCursor). Plain GraphQL query: threads.
- `plain_get_thread`: Get thread. Get one support thread by its id: title, preview, status, priority, assignee, customer and labels. Plain GraphQL query: thread.
- `plain_get_customer`: Get customer. Get one customer (the person who writes to support) by `customerId` OR by `email` (give exactly one): name, email, external id and dates. Plain GraphQL query: customer or customerByEmail.
- `plain_list_label_types`: List label types. List the active (not archived) label types of the workspace: id, name, description and color. Use the ids with plain\_add\_labels and plain\_list\_threads. Plain GraphQL query: labelTypes.
- `plain_list_users`: List assignable users. List the workspace users who can be assigned to threads: id, full name, public name, email and status. Use the ids with plain\_assign\_thread. Plain GraphQL query: users.

### Changes data (8)

- `plain_add_note`: Add internal note. Add an internal note to a customer, optionally on one thread. Notes stay with the team and never reach the customer. Plain GraphQL mutation: createNote.
- `plain_add_labels`: Add labels to thread. Add one or more label types to a thread. Get label type ids from plain\_list\_label\_types. Plain GraphQL mutation: addLabels.
- `plain_remove_labels`: Remove labels from thread. Remove labels from threads by label id (the id of the label on the thread, from plain\_get\_thread, not the label type id). Plain GraphQL mutation: removeLabels.
- `plain_assign_thread`: Assign thread. Assign a thread to a workspace user. Replaces the current assignee. Get user ids from plain\_list\_users. Plain GraphQL mutation: assignThread.
- `plain_unassign_thread`: Unassign thread. Remove the assignee from a thread. Plain GraphQL mutation: unassignThread.
- `plain_set_thread_priority`: Set thread priority. Set the priority of a thread: 0 = Urgent, 1 = High, 2 = Normal, 3 = Low. Plain GraphQL mutation: changeThreadPriority.
- `plain_mark_thread_done`: Mark thread done. Mark a thread as DONE (closed). Plain GraphQL mutation: markThreadAsDone.
- `plain_reopen_thread`: Reopen thread (mark todo). Move a thread back to TODO (open). Plain GraphQL mutation: markThreadAsTodo.

### Your UsefulAPI plan (4)

- `plain_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `plain_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Plain tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `plain_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Plain (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `plain_cancel_subscription`: Cancel the paid plan. Cancel every paid Plain subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run plain\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Plain in Claude or ChatGPT?

Triage open urgent threads. Look up a customer and their threads. Add an internal note. Assign a thread and set its priority. Label and close a resolved thread. See [what you can do](https://usefulapi.io/plain/#uses) for the details.

### Is this an official Plain product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Plain. The server calls the Plain API with your own Plain access, so it sees only the data that your account can see.

### How do I connect Plain to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Plain by UsefulAPI** and the URL `https://plain.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Plain API key**. Then turn on **Plain by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http plain https://plain.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/plain/#connect).

### How do I connect Plain to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Plain by UsefulAPI** and the URL `https://plain.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Plain API key**. Then install **Plain by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Plain MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Plain API key**. See [Before you connect](https://usefulapi.io/plain/#setup) for where to find it.

### Do I put my Plain key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Plain API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Plain credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Plain API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Plain.

### Can the AI change my Plain data?

Yes, if you approve it. 8 of the 14 Plain tools can create or change data. The other 6 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`plain_usage_status` is free). They do not change the limits of the Plain API, which still apply. Each subscription covers this Plain server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `plain_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `plain_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `plain_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Plain tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `plain_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Plain MCP server page](https://usefulapi.io/plain/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
