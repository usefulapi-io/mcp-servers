# beehiiv MCP server

> Read subscribers, posts and segments; add subscribers, tags and draft posts in beehiiv. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by beehiiv).

- Server URL: https://beehiiv.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/beehiiv/

## Connect beehiiv to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name beehiiv by UsefulAPI, URL https://beehiiv.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=beehiiv%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fbeehiiv.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http beehiiv https://beehiiv.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install beehiiv@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'beehiiv by UsefulAPI' https://beehiiv.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add beehiiv --url https://beehiiv.usefulapi.io/mcp`, then `codex mcp login beehiiv`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name beehiiv by UsefulAPI, URL https://beehiiv.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name beehiiv by UsefulAPI, URL https://beehiiv.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://beehiiv.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **beehiiv API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the key in beehiiv → **Settings → Workspace Settings → API**. beehiiv may ask you to verify your identity with Stripe first. Your key is used only to call the beehiiv API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- How many active subscribers does our newsletter have, and how many are premium?
- List the 10 most recent published posts with their open-rate stats.
- Add tag 'vip' to the subscriber with this email address.
- Create a draft post titled 'Monthly roundup' from this HTML.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this beehiiv server only.

## Tools (26)

### Read only (17)

- `beehiiv_list_publications`: List publications. List the publications this API key can access. Use it first to find a publication id.
- `beehiiv_get_publication`: Get a publication. Get one publication: name, description, time zone, reply-to address and double opt-in setting.
- `beehiiv_list_subscriptions`: List subscriptions. List subscribers of a publication with status, tier, tags and optional stats. Filter by status or tier, or by exact email. Use cursor for the next page.
- `beehiiv_get_subscription`: Get a subscription. Get one subscriber by id: status, tier, tags, custom fields and newsletter lists.
- `beehiiv_get_subscription_by_email`: Get a subscriber by email. Find one subscriber by email address.
- `beehiiv_list_posts`: List posts. List posts (newsletter issues) of a publication. Filter by status (draft, confirmed, archived) or audience.
- `beehiiv_get_post`: Get a post. Get one post by id: title, subtitle, status, publish date, audience and web/email settings.
- `beehiiv_list_automations`: List automations. List automations (email sequences) of a publication with their status.
- `beehiiv_get_automation`: Get an automation. Get one automation by id.
- `beehiiv_list_segments`: List segments. List audience segments of a publication with their status and subscriber counts.
- `beehiiv_get_segment`: Get a segment. Get one segment by id: its filter definition and status.
- `beehiiv_list_custom_fields`: List custom fields. List the custom subscriber fields defined on a publication.
- `beehiiv_list_tiers`: List premium tiers. List the premium tiers (paid subscription levels) of a publication.
- `beehiiv_list_newsletter_lists`: List newsletter lists. List the newsletter lists (sub-audiences a subscriber can join) of a publication.
- `beehiiv_list_webhooks`: List webhooks. List the webhook endpoints registered on a publication.
- `beehiiv_list_polls`: List polls. List polls of a publication, optionally for one post.
- `beehiiv_get_referral_program`: Get the referral program. Get the referral program settings of a publication (reward tiers and whether it is on).

### Changes data (5)

- `beehiiv_create_subscription`: Add a subscriber. Add an email address as a subscriber of a publication. Only add people who asked to join. Set reactivate\_existing only when the person consented again.
- `beehiiv_update_subscription`: Update a subscriber. Change a subscriber's tier, newsletter lists, or unsubscribe them from the publication. Send only the fields to change.
- `beehiiv_add_subscription_tags`: Add tags to a subscriber. Add tags to one subscriber. Tags group subscribers; they do not send anything.
- `beehiiv_remove_subscription_tags`: Remove tags from a subscriber. Remove tags from one subscriber. The tag stays on the publication.
- `beehiiv_create_draft_post`: Create a draft post. Create a draft post (newsletter issue) from HTML. The post is saved as a draft only: it is not scheduled or sent. Review it in beehiiv before you publish.

### Your UsefulAPI plan (4)

- `beehiiv_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `beehiiv_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the beehiiv tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `beehiiv_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for beehiiv (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `beehiiv_cancel_subscription`: Cancel the paid plan. Cancel every paid beehiiv subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run beehiiv\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with beehiiv in Claude or ChatGPT?

Report subscribers by tier. Review recent posts. Tag a subscriber by email address. Add a subscriber who asked to join. Draft a newsletter issue for review. See [what you can do](https://usefulapi.io/beehiiv/#uses) for the details.

### Is this an official beehiiv product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by beehiiv. The server calls the beehiiv API with your own beehiiv access, so it sees only the data that your account can see.

### How do I connect beehiiv to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **beehiiv by UsefulAPI** and the URL `https://beehiiv.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **beehiiv API key**. Then turn on **beehiiv by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http beehiiv https://beehiiv.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/beehiiv/#connect).

### How do I connect beehiiv to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **beehiiv by UsefulAPI** and the URL `https://beehiiv.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **beehiiv API key**. Then install **beehiiv by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted beehiiv MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **beehiiv API key**. See [Before you connect](https://usefulapi.io/beehiiv/#setup) for where to find it.

### Do I put my beehiiv key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **beehiiv API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my beehiiv credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the beehiiv API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in beehiiv.

### Can the AI change my beehiiv data?

Yes, if you approve it. 5 of the 22 beehiiv tools can create or change data. The other 17 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`beehiiv_usage_status` is free). They do not change the limits of the beehiiv API, which still apply. Each subscription covers this beehiiv server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `beehiiv_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `beehiiv_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `beehiiv_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a beehiiv tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `beehiiv_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [beehiiv MCP server page](https://usefulapi.io/beehiiv/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
