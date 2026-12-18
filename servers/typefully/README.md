# Typefully MCP server

> Create, edit and delete drafts and create tags; read queues and review comments in Typefully. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Typefully).

- Server URL: https://typefully.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/typefully/

## Connect Typefully to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Typefully by UsefulAPI, URL https://typefully.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Typefully%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ftypefully.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http typefully https://typefully.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install typefully@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Typefully by UsefulAPI' https://typefully.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add typefully --url https://typefully.usefulapi.io/mcp`, then `codex mcp login typefully`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Typefully by UsefulAPI, URL https://typefully.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Typefully by UsefulAPI, URL https://typefully.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://typefully.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Typefully API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Typefully → **Settings → API**. Your key is used only to call the Typefully API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Draft a three-post X thread about our launch and save it as a draft.
- What is in my queue for next week?
- Schedule this LinkedIn post for the next free slot.
- List the unresolved review comments on draft 123.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Typefully server only.

## Tools (21)

### Read only (10)

- `typefully_get_current_user`: Get current user. Return the Typefully user that owns the API key (id, name, email, API key label). Use it to check the key works.
- `typefully_list_social_sets`: List social sets. List the social sets (account groups) the key can access. Use the id as social\_set\_id in other tools; typefully\_get\_social\_set shows its connected platforms.
- `typefully_get_social_set`: Get a social set. Return one social set with its connected platform accounts.
- `typefully_resolve_linkedin_organization`: Resolve a LinkedIn organization. Resolve a LinkedIn company or school URL into organization metadata, for a LinkedIn mention (@\[Name\](urn:li:organization:ID)) in post text. Resolver only, not a search.
- `typefully_list_drafts`: List drafts. List drafts in one social set, optionally filtered by status (draft, scheduled, planned, published, error, publishing) or by tag slugs.
- `typefully_get_draft`: Get a draft. Return one draft with its platform posts, tags, status and share URL. Set exclude\_comment\_markers for read-only use (plain text, no comment markers).
- `typefully_list_comment_threads`: List comment threads on a draft. List the review comment threads on one draft (unresolved by default).
- `typefully_list_tags`: List tags. List the tags in one social set. Draft tags are the slugs listed here.
- `typefully_get_queue`: Get the queue. List queue slots and the scheduled and planned drafts in them, between two dates (inclusive, social set timezone). Planned drafts never auto-publish until confirmed. The range may not exceed 62 days.
- `typefully_get_media_status`: Get media status. Return the processing state of an uploaded media item.

### Changes data (7)

- `typefully_get_queue_schedule`: Get the queue schedule. Return the posting-slot rules of the queue (which weekdays and times next-free-slot uses). If the social set has no schedule yet, Typefully creates one with defaults.
- `typefully_create_draft`: Create a draft. Create a draft with per-platform posts. Omit publish\_at to save a draft. Immediate publishing (publish\_at "now") needs confirm\_publish true: ask the user first. publish\_at "now" publishes right away and is asynchronous; a datetime schedules it; "next-free-slot" uses the queue. Scheduled and published posts appear publicly on the connected accounts and must follow the X automation rules.
- `typefully_update_draft`: Update a draft. Change a draft's posts, title, tags, schedule or sharing. Only the fields you send change. publish\_at "now" publishes right away. Edits that remove comment markers fail unless force\_overwrite\_comments is true.
- `typefully_delete_draft`: Delete a draft. Permanently delete one draft. This cannot be undone.
- `typefully_create_tag`: Create a tag. Create a tag in one social set. The slug is generated from the name.
- `typefully_create_comment_thread`: Start a comment thread on a draft. Start a review comment on a draft post, anchored to a span of its text.
- `typefully_resolve_comment_thread`: Resolve a comment thread. Resolve one comment thread on a draft. This removes its comment markers from the draft text, so the anchor is lost. Typefully API: POST .../comment-threads/{comment\_thread\_id}/resolve.

### Your UsefulAPI plan (4)

- `typefully_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `typefully_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Typefully tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `typefully_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Typefully (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `typefully_cancel_subscription`: Cancel the paid plan. Cancel every paid Typefully subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run typefully\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Typefully in Claude or ChatGPT?

Draft a post for several platforms. Review the queue for next week. Schedule a post for the next open queue slot. Resolve review comments on a draft. See [what you can do](https://usefulapi.io/typefully/#uses) for the details.

### Is this an official Typefully product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Typefully. The server calls the Typefully API with your own Typefully access, so it sees only the data that your account can see.

### How do I connect Typefully to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Typefully by UsefulAPI** and the URL `https://typefully.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Typefully API key**. Then turn on **Typefully by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http typefully https://typefully.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/typefully/#connect).

### How do I connect Typefully to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Typefully by UsefulAPI** and the URL `https://typefully.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Typefully API key**. Then install **Typefully by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Typefully MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Typefully API key**. See [Before you connect](https://usefulapi.io/typefully/#setup) for where to find it.

### Do I put my Typefully key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Typefully API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Typefully credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Typefully API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Typefully.

### Can the AI change my Typefully data?

Yes, if you approve it. 7 of the 17 Typefully tools can create or change data. The other 10 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`typefully_usage_status` is free). They do not change the limits of the Typefully API, which still apply. Each subscription covers this Typefully server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `typefully_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `typefully_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `typefully_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Typefully tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `typefully_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Typefully MCP server page](https://usefulapi.io/typefully/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
