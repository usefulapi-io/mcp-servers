# Clearstream MCP server

> Read lists, subscribers, tags and texts; send texts and change subscribers in Clearstream. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Clearstream).

- Server URL: https://clearstream.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/clearstream/

## Connect Clearstream to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Clearstream by UsefulAPI, URL https://clearstream.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Clearstream%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fclearstream.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http clearstream https://clearstream.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install clearstream@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Clearstream by UsefulAPI' https://clearstream.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add clearstream --url https://clearstream.usefulapi.io/mcp`, then `codex mcp login clearstream`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Clearstream by UsefulAPI, URL https://clearstream.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Clearstream by UsefulAPI, URL https://clearstream.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://clearstream.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Clearstream API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create or copy the key inside your Clearstream account. Clearstream API integrations are for churches, non-profits, schools and government organizations. Only a subaccount key needs the Account ID. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which of our lists has the most subscribers, and how many are active for texting?
- Show the text volume for last month, incoming and outgoing.
- Add the new volunteer at +12005551234 to the Volunteers list.
- Send a reminder text about Sunday's service to the members of the Youth group list.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Clearstream server only.

## Tools (19)

### Read only (10)

- `clearstream_get_account`: Get account. Get the Clearstream account behind the API key: name, plan and settings. Good first call to confirm which account is connected.
- `clearstream_list_numbers`: List sending numbers. List the shortcodes and longcodes this account can send texts from, and which one is the default.
- `clearstream_list_lists`: List lists. List the subscriber lists (groups) in the account, with subscriber counts. Filter by name or locked state.
- `clearstream_get_list`: Get a list. Get one subscriber list: name, subscriber count, active texting subscriber count and sync status.
- `clearstream_list_subscribers_of_list`: List subscribers in a list. List the subscribers in one list, with optional name filters.
- `clearstream_list_subscribers`: List subscribers. Search the account's subscribers by name or mobile number.
- `clearstream_get_subscriber`: Get a subscriber. Get one subscriber by mobile number: name, opt-in status, lists and tags.
- `clearstream_list_tags`: List tags. List the subscriber tags in the account.
- `clearstream_list_texts`: List texts. List texts in the account's inbox history, incoming or outgoing, optionally for one number. Use the cursor from a previous reply for the next page.
- `clearstream_get_text_stats`: Get text statistics. Get text volume statistics for a date range (YYYY-MM-DD, inclusive).

### Changes data (5)

- `clearstream_send_text`: Send a text. Send one SMS to one or more numbers. This sends real messages to real phones and cannot be undone. The customer must hold explicit written consent from every recipient before you use this tool (Clearstream terms, section 4G). Opted-out numbers are skipped (for a list of numbers) or cause an error (for one number).
- `clearstream_add_subscriber`: Add a subscriber. Create or add one subscriber, with optional lists and tags. By default the subscriber must confirm opt-in by text. The customer must hold explicit written consent from every recipient before you use this tool (Clearstream terms, section 4G).
- `clearstream_add_subscriber_to_list`: Add a subscriber to a list. Add one mobile number to a subscriber list. Locked lists cannot change. The customer must hold explicit written consent from every recipient before you use this tool (Clearstream terms, section 4G).
- `clearstream_remove_subscriber_from_list`: Remove a subscriber from a list. Remove one mobile number from a subscriber list. The subscriber's opt-in status does not change. Locked lists cannot change.
- `clearstream_tag_subscribers`: Tag subscribers. Add a tag to up to 100 subscribers by mobile number. The customer must hold explicit written consent from every recipient before you use this tool (Clearstream terms, section 4G).

### Your UsefulAPI plan (4)

- `clearstream_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `clearstream_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Clearstream tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `clearstream_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Clearstream (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `clearstream_cancel_subscription`: Cancel the paid plan. Cancel every paid Clearstream subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run clearstream\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Clearstream in Claude or ChatGPT?

Check the connected account and sending numbers. Review subscriber lists and their counts. Look up one subscriber by mobile number. Review text volume and the text history. Send a text to one or more members. Add a volunteer to a subscriber list. See [what you can do](https://usefulapi.io/clearstream/#uses) for the details.

### Is this an official Clearstream product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Clearstream. The server calls the Clearstream API with your own Clearstream access, so it sees only the data that your account can see.

### How do I connect Clearstream to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Clearstream by UsefulAPI** and the URL `https://clearstream.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Clearstream API key**. Then turn on **Clearstream by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http clearstream https://clearstream.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/clearstream/#connect).

### How do I connect Clearstream to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Clearstream by UsefulAPI** and the URL `https://clearstream.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Clearstream API key**. Then install **Clearstream by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Clearstream MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Clearstream API key**. See [Before you connect](https://usefulapi.io/clearstream/#setup) for where to find it.

### Do I put my Clearstream key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Clearstream API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Clearstream credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Clearstream API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Clearstream.

### Can the AI change my Clearstream data?

Yes, if you approve it. 5 of the 15 Clearstream tools can create or change data. The other 10 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`clearstream_usage_status` is free). They do not change the limits of the Clearstream API, which still apply. Each subscription covers this Clearstream server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `clearstream_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `clearstream_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `clearstream_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Clearstream tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `clearstream_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Clearstream MCP server page](https://usefulapi.io/clearstream/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
