# Ziflow MCP server

> Search and read proofs, comments and activity, and add or resolve comments in Ziflow. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Ziflow).

- Server URL: https://ziflow.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/ziflow/

## Connect Ziflow to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Ziflow by UsefulAPI, URL https://ziflow.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Ziflow%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fziflow.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http ziflow https://ziflow.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install ziflow@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Ziflow by UsefulAPI' https://ziflow.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add ziflow --url https://ziflow.usefulapi.io/mcp`, then `codex mcp login ziflow`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Ziflow by UsefulAPI, URL https://ziflow.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Ziflow by UsefulAPI, URL https://ziflow.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://ziflow.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Ziflow API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Ziflow → **View Profile → API Key**. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which of our proofs are late or have changes required?
- List the open, unresolved comments on the spring brochure proof.
- Show the activity log for the packaging proof from last week.
- Reply to the reviewer's comment on page 3 and mark it resolved.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Ziflow server only.

## Tools (21)

### Read only (13)

- `ziflow_list_proofs`: List proofs. List proofs (review items) visible to the API user, with name, status, owner and deadlines. Good first call to discover proof ids.
- `ziflow_get_proof`: Get a proof. Get one proof by id: its name, status, stages, reviewers, deadlines, folder and version data.
- `ziflow_search_proofs`: Search proofs. Search proofs by name and status. Use proof\_status to find, for example, proofs with changes\_required or late.
- `ziflow_list_proof_activities`: List proof activity. List the activity log of one proof (who did what, and when), optionally between two dates.
- `ziflow_list_comments`: List comments. List the comments on one proof, with their author, location (page or time), and resolved state. Returns one page: items, total, returned and next\_offset (null when no comments are left); use limit and offset to read the rest.
- `ziflow_get_comment`: Get a comment. Get one comment on a proof by its id, including its replies, labels and resolved state.
- `ziflow_list_folders`: List root folders. List the root folders the API user can see.
- `ziflow_get_folder`: Get a folder. Get one folder by id, with its name and contents.
- `ziflow_list_users`: List users. List the users of the Ziflow account, with their roles and status.
- `ziflow_get_user`: Get a user. Get one user by id or email address.
- `ziflow_list_contacts`: List contacts. List the contacts (external reviewers saved in the account), with name and email.
- `ziflow_list_workflow_templates`: List workflow templates. List the workflow templates (review stages and reviewer sets) that new proofs can start from.
- `ziflow_list_webhooks`: List webhook subscriptions. List the webhook subscriptions set up on the account, with their event types and target URLs.

### Changes data (4)

- `ziflow_create_proof`: Create proof from file or video URLs. WRITE: import files/videos into new Ziflow proofs from URLs Ziflow can download (including signed URLs or S3 with a configured credentials nickname). Local file bytes are not accepted by this API: upload them to approved storage first. Set approver/commenter permissions per stage and include owner\_email as a reviewer in at least one stage. Multiple sources create a batch unless combine=true (combining depends on the Ziflow plan). Processing is asynchronous; use ziflow\_get\_proof to check completion. May email reviewers after processing; suppress\_all\_emails=true disables proof emails. Not idempotent: never automatically repeat creation after an uncertain result.
- `ziflow_add_reviewers`: Add approvers or commenters to a stage. WRITE: add reviewers to an existing proof stage, with explicit approver (comment + decision) or commenter (comment only) permissions. Neither grants management or sharing rights. May notify reviewers. Does not move reviewers out of other stages. Get proof/stage IDs with ziflow\_get\_proof. Not idempotent; do not automatically retry.
- `ziflow_add_comment`: Add a comment. Add a comment to a proof at a page (or a time range for audio/video). The comment is visible to every reviewer on the proof. Not idempotent: each call adds a new comment.
- `ziflow_resolve_comment`: Resolve or reopen a comment. Mark a comment as resolved, or reopen it. Setting the same state twice is harmless.

### Your UsefulAPI plan (4)

- `ziflow_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `ziflow_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Ziflow tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `ziflow_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Ziflow (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `ziflow_cancel_subscription`: Cancel the paid plan. Cancel every paid Ziflow subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run ziflow\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Ziflow in Claude or ChatGPT?

Find late proofs or proofs that need changes. Review open comments on a proof. Read the activity log of a proof. Add a comment and resolve a comment. See [what you can do](https://usefulapi.io/ziflow/#uses) for the details.

### Is this an official Ziflow product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Ziflow. The server calls the Ziflow API with your own Ziflow access, so it sees only the data that your account can see.

### How do I connect Ziflow to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Ziflow by UsefulAPI** and the URL `https://ziflow.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Ziflow API key**. Then turn on **Ziflow by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http ziflow https://ziflow.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/ziflow/#connect).

### How do I connect Ziflow to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Ziflow by UsefulAPI** and the URL `https://ziflow.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Ziflow API key**. Then install **Ziflow by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Ziflow MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Ziflow API key**. See [Before you connect](https://usefulapi.io/ziflow/#setup) for where to find it.

### Do I put my Ziflow key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Ziflow API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Ziflow credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Ziflow API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Ziflow.

### Can the AI change my Ziflow data?

Yes, if you approve it. 4 of the 17 Ziflow tools can create or change data. The other 13 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`ziflow_usage_status` is free). They do not change the limits of the Ziflow API, which still apply. Each subscription covers this Ziflow server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `ziflow_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `ziflow_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `ziflow_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Ziflow tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `ziflow_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Ziflow MCP server page](https://usefulapi.io/ziflow/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
