# Mighty Networks MCP server

> Read spaces, posts, members and events; create posts and comments in Mighty Networks. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Mighty Networks).

- Server URL: https://mighty-networks.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/mighty-networks/

## Connect Mighty Networks to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Mighty Networks by UsefulAPI, URL https://mighty-networks.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Mighty%20Networks%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fmighty-networks.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http mighty-networks https://mighty-networks.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install mighty-networks@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Mighty Networks by UsefulAPI' https://mighty-networks.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add mighty-networks --url https://mighty-networks.usefulapi.io/mcp`, then `codex mcp login mighty-networks`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Mighty Networks by UsefulAPI, URL https://mighty-networks.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Mighty Networks by UsefulAPI, URL https://mighty-networks.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://mighty-networks.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Network subdomain or ID** and **Mighty API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the key as a **host** in Network Admin → **Integrations → Mighty API → New API Key** (Momentum plan or above). Grant only the host scopes the tools need. The key is used only to call the API for your network.

## Example requests

- Which spaces in our community have the most members?
- Show me the posts in the Announcements space from this week and their comment counts.
- List the upcoming events and how many members have RSVP'd yes.
- Draft a welcome post in the Introductions space for review before we publish it.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Mighty Networks server only.

## Tools (16)

### Read only (10)

- `mightynetworks_get_me`: Get the authenticated host. Return the account that owns this API key: its id, name and roles. Good first call to check that the key works.
- `mightynetworks_get_network`: Get the network. Return the network's title, slug, description, URL, creation time and billing plan name.
- `mightynetworks_list_spaces`: List spaces. List the network's spaces (groups or channels) with title, URL, member count and archived flag. Page with the returned endCursor.
- `mightynetworks_get_space`: Get a space. Return one space by its id or URL slug: title, URL, member count, archived flag and creation time.
- `mightynetworks_list_space_posts`: List posts in a space. List the posts in one space, newest first, with title, plain-text body, author and comment count.
- `mightynetworks_get_post`: Get a post. Return one post by its id or URL slug, with its plain-text body, author, space, status and comment count.
- `mightynetworks_list_comments`: List comments on a post. List the comments on one post with plain-text body, author, thread depth and reply count. Set root\_only to skip replies.
- `mightynetworks_list_members`: List members. List network members with name, join date, member type, role and last activity. Emails are not returned. Filter by role or member type. Page with the returned endCursor.
- `mightynetworks_get_member`: Get a member. Return one member by id: name, location, join date, member type, roles and follower counts. Emails are not returned.
- `mightynetworks_list_events`: List events. List upcoming or past event occurrences with title, start and end times, URL and RSVP counts. Optionally limit to one space.

### Changes data (2)

- `mightynetworks_create_post`: Create a post. Create a post in a space as the host. Default status is DRAFT (not visible to members). POSTED publishes it to the space right away. notify false (default) sends no member notification.
- `mightynetworks_create_comment`: Create a comment. Add a comment to a post as the host. Pass reply\_to\_id to reply inside a thread.

### Your UsefulAPI plan (4)

- `mightynetworks_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `mightynetworks_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Mighty Networks tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `mightynetworks_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Mighty Networks (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `mightynetworks_cancel_subscription`: Cancel the paid plan. Cancel every paid Mighty Networks subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run mightynetworks\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Mighty Networks in Claude or ChatGPT?

Compare the member count of each space. Review recent posts and their comments. Check upcoming events and RSVP counts. Look up members by role. Draft a post for review before it goes live. Reply to a member comment. See [what you can do](https://usefulapi.io/mighty-networks/#uses) for the details.

### Is this an official Mighty Networks product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Mighty Networks. The server calls the Mighty Networks API with your own Mighty Networks access, so it sees only the data that your account can see.

### How do I connect Mighty Networks to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Mighty Networks by UsefulAPI** and the URL `https://mighty-networks.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Network subdomain or ID** and **Mighty API key**. Then turn on **Mighty Networks by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http mighty-networks https://mighty-networks.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/mighty-networks/#connect).

### How do I connect Mighty Networks to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Mighty Networks by UsefulAPI** and the URL `https://mighty-networks.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Network subdomain or ID** and **Mighty API key**. Then install **Mighty Networks by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Mighty Networks MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Network subdomain or ID** and **Mighty API key**. See [Before you connect](https://usefulapi.io/mighty-networks/#setup) for where to find them.

### Do I put my Mighty Networks key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Network subdomain or ID** and **Mighty API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Mighty Networks credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Mighty Networks API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Mighty Networks.

### Can the AI change my Mighty Networks data?

Yes, if you approve it. 2 of the 12 Mighty Networks tools can create or change data. The other 10 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`mightynetworks_usage_status` is free). They do not change the limits of the Mighty Networks API, which still apply. Each subscription covers this Mighty Networks server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `mightynetworks_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `mightynetworks_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `mightynetworks_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Mighty Networks tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `mightynetworks_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Mighty Networks MCP server page](https://usefulapi.io/mighty-networks/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
