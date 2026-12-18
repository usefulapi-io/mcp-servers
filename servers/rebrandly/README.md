# Rebrandly MCP server

> Read short links, domains and tags, and create or update short links in Rebrandly. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Rebrandly).

- Server URL: https://rebrandly.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/rebrandly/

## Connect Rebrandly to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Rebrandly by UsefulAPI, URL https://rebrandly.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Rebrandly%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Frebrandly.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http rebrandly https://rebrandly.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install rebrandly@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Rebrandly by UsefulAPI' https://rebrandly.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add rebrandly --url https://rebrandly.usefulapi.io/mcp`, then `codex mcp login rebrandly`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Rebrandly by UsefulAPI, URL https://rebrandly.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Rebrandly by UsefulAPI, URL https://rebrandly.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://rebrandly.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Rebrandly API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create one in Rebrandly → **Settings → API** (New API key). The key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- How many links do I have on rebrand.ly, and how many are favourites?
- Create a short link to https://example.com/summer-sale with the slashtag summer-sale.
- Find every link whose destination mentions our pricing page.
- Show me the details and click count for the link with slashtag spring-offer.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Rebrandly server only.

## Tools (15)

### Read only (9)

- `rebrandly_get_account`: Get account. Get the Rebrandly account behind the API key: id, email, name and plan subscription. A good first call to confirm which account is connected.
- `rebrandly_list_workspaces`: List workspaces. List the workspaces on the account (the Main Workspace has default=true). Use the ids as workspace\_id in other tools.
- `rebrandly_list_domains`: List domains. List the branded domains (for example rebrand.ly or a custom domain) available in a workspace. Use the id as domain\_id when you create or filter links.
- `rebrandly_list_tags`: List tags. List the tags used to group links in a workspace.
- `rebrandly_list_links`: List links. List branded short links in a workspace, newest first by default. Each link has slashtag, shortUrl, destination, clicks and status. Filter by domain, slashtag or favourite.
- `rebrandly_search_links`: Search links. Search links by text in the destination, slashtag or title, optionally by domain or tag.
- `rebrandly_count_links`: Count links. Count the links in a workspace, optionally on one domain or only favourites.
- `rebrandly_get_link`: Get link. Get one link by its public id: destination, slashtag, shortUrl, title, description, clicks, status and dates.
- `rebrandly_list_link_tags`: List link tags. List the tags attached to one link.

### Changes data (2)

- `rebrandly_create_link`: Create link. Create a branded short link that redirects to destination. It is public as soon as it exists. Omit slashtag to get a generated one. Omit workspace\_id to use the Main Workspace.
- `rebrandly_update_link`: Update link. Change one link: its destination, slashtag, title, description or favourite flag. Changing the destination of a live link sends its visitors to the new URL at once.

### Your UsefulAPI plan (4)

- `rebrandly_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `rebrandly_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Rebrandly tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `rebrandly_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Rebrandly (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `rebrandly_cancel_subscription`: Cancel the paid plan. Cancel every paid Rebrandly subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run rebrandly\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Rebrandly in Claude or ChatGPT?

Count links and check the favorites. Search links by destination or title. Check the clicks on one link. Create a short link for a campaign. Change where a short link points. See [what you can do](https://usefulapi.io/rebrandly/#uses) for the details.

### Is this an official Rebrandly product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Rebrandly. The server calls the Rebrandly API with your own Rebrandly access, so it sees only the data that your account can see.

### How do I connect Rebrandly to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Rebrandly by UsefulAPI** and the URL `https://rebrandly.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Rebrandly API key**. Then turn on **Rebrandly by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http rebrandly https://rebrandly.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/rebrandly/#connect).

### How do I connect Rebrandly to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Rebrandly by UsefulAPI** and the URL `https://rebrandly.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Rebrandly API key**. Then install **Rebrandly by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Rebrandly MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Rebrandly API key**. See [Before you connect](https://usefulapi.io/rebrandly/#setup) for where to find it.

### Do I put my Rebrandly key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Rebrandly API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Rebrandly credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Rebrandly API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Rebrandly.

### Can the AI change my Rebrandly data?

Yes, if you approve it. 2 of the 11 Rebrandly tools can create or change data. The other 9 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`rebrandly_usage_status` is free). They do not change the limits of the Rebrandly API, which still apply. Each subscription covers this Rebrandly server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `rebrandly_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `rebrandly_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `rebrandly_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Rebrandly tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `rebrandly_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Rebrandly MCP server page](https://usefulapi.io/rebrandly/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
