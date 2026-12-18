# Rule MCP server

> Read subscribers, tags, templates and suppressions; create subscribers and add tags in Rule. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Rule).

- Server URL: https://rule-io.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/rule-io/

## Connect Rule to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Rule by UsefulAPI, URL https://rule-io.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Rule%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Frule-io.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http rule-io https://rule-io.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install rule-io@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Rule by UsefulAPI' https://rule-io.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add rule-io --url https://rule-io.usefulapi.io/mcp`, then `codex mcp login rule-io`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Rule by UsefulAPI, URL https://rule-io.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Rule by UsefulAPI, URL https://rule-io.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://rule-io.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Rule API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the key on the account settings page in Rule. Every action done with the key is attributed to its account. Delete the key in Rule to stop access.

## Example requests

- How many subscribers do we have, and which tags are the biggest?
- Which subscribers were suppressed recently, and why?
- Add the tag vip to subscriber ada@example.com.
- List our email templates and show the HTML of the welcome one.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Rule server only.

## Tools (22)

### Read only (14)

- `rule_list_subscribers`: List subscribers. List subscribers of the account, one page at a time. For the next page, pass nextPage as page with the same limit.
- `rule_get_subscriber`: Get subscriber. Get one subscriber with tags, suppression state and segments, found by id, email or phone number.
- `rule_list_subscriber_tags`: List subscriber tags. List the tags of one subscriber.
- `rule_get_subscriber_preferences`: Get subscriber preferences. Get one subscriber's opt-in state in one preference group.
- `rule_list_tags`: List tags. List the account's tags, one page at a time. For the next page, pass nextPage as page with the same limit.
- `rule_get_tag`: Get tag. Get one tag by id or name, optionally with the number of subscribers on it.
- `rule_list_segments`: List segments. List the account's segments.
- `rule_list_templates`: List templates. List the account's email templates (id and name).
- `rule_get_template`: Get template. Get one email template with its blocks and HTML/plain content.
- `rule_list_field_groups`: List subscriber field groups. List the subscriber field groups and their fields.
- `rule_get_field_group`: Get subscriber field group. Get one subscriber field group by id or name, with its fields.
- `rule_list_suppressions`: List suppressions. List suppressed subscribers (bounces and similar) with the dispatcher type and reason. For the next page, pass nextPage as page with the same limit.
- `rule_list_preference_groups`: List preference groups. List the account's preference groups (subscriber opt-in topics).
- `rule_list_journeys`: List journeys. List the account's journeys, optionally filtered by name or preference group.

### Changes data (4)

- `rule_create_subscriber`: Create subscriber. Create a subscriber by email or phone number, with optional tags and field values. update\_on\_duplicate = true updates an existing subscriber. This tool leaves the automation flag off.
- `rule_update_subscriber`: Update subscriber. Update one subscriber's email, phone number, language or field values by numeric id. Tags change through the tag tools.
- `rule_add_subscriber_tags`: Add tags to subscriber. Add tags to one subscriber. A missing tag name is created. An active automation on the tag can start.
- `rule_remove_subscriber_tag`: Remove tag from subscriber. Remove one tag from one subscriber. The tag and the other subscribers keep it.

### Your UsefulAPI plan (4)

- `rule_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `rule_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Rule tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `rule_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Rule (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `rule_cancel_subscription`: Cancel the paid plan. Cancel every paid Rule subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run rule\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Rule in Claude or ChatGPT?

Count subscribers on a tag. Find suppressed subscribers and the reason. Review an email template before a send. Add a new subscriber or a tag to a subscriber. Remove an outdated tag from one subscriber. See [what you can do](https://usefulapi.io/rule-io/#uses) for the details.

### Is this an official Rule product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Rule. The server calls the Rule API with your own Rule access, so it sees only the data that your account can see.

### How do I connect Rule to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Rule by UsefulAPI** and the URL `https://rule-io.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Rule API key**. Then turn on **Rule by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http rule-io https://rule-io.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/rule-io/#connect).

### How do I connect Rule to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Rule by UsefulAPI** and the URL `https://rule-io.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Rule API key**. Then install **Rule by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Rule MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Rule API key**. See [Before you connect](https://usefulapi.io/rule-io/#setup) for where to find it.

### Do I put my Rule key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Rule API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Rule credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Rule API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Rule.

### Can the AI change my Rule data?

Yes, if you approve it. 4 of the 18 Rule tools can create or change data. The other 14 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`rule_usage_status` is free). They do not change the limits of the Rule API, which still apply. Each subscription covers this Rule server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `rule_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `rule_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `rule_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Rule tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `rule_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Rule MCP server page](https://usefulapi.io/rule-io/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
