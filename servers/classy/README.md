# GoFundMe Pro MCP server

> Read campaigns, donations, supporters, recurring plans and fundraising pages in GoFundMe Pro. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by GoFundMe Pro).

- Server URL: https://classy.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/classy/

## Connect GoFundMe Pro to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name GoFundMe Pro by UsefulAPI, URL https://classy.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=GoFundMe%20Pro%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fclassy.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http classy https://classy.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install classy@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'GoFundMe Pro by UsefulAPI' https://classy.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add classy --url https://classy.usefulapi.io/mcp`, then `codex mcp login classy`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name GoFundMe Pro by UsefulAPI, URL https://classy.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name GoFundMe Pro by UsefulAPI, URL https://classy.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://classy.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Client ID** and **Client secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In your GoFundMe Pro account open the **API** tab, name an application and generate credentials. Free-plan users and consultants need to request access from GoFundMe Pro first. The app reaches your own organization's data, including donor names and emails. Your credentials are used only to call the API on your behalf and to derive a private account id; they are never shown to anyone.

## Example requests

- Which campaigns are active right now, and what are their goals and end dates?
- List the donations over $500 from the last 30 days with the donor names and emails.
- Show my monthly recurring donors and which plans failed their last charge.
- Who are the top fundraising pages in my peer-to-peer campaign?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this GoFundMe Pro server only.

## Tools (30)

### Read only (26)

- `classy_list_organizations`: List organizations. List the organizations this API app belongs to (id, name, currency, timezone, plan). Start here: the organization id is needed by most other tools.
- `classy_list_campaigns`: List campaigns. List an organization's campaigns (donation pages, peer-to-peer, ticketed events) with name, type, status, goal and dates. Filter e.g. status=active.
- `classy_get_campaign`: Get a campaign. One campaign's settings, goal, dates, status and URLs.
- `classy_list_campaign_transactions`: List campaign transactions. List the transactions (donations, ticket and registration purchases) of one campaign, with amounts, status, donor name and email, payment method and recurring plan.
- `classy_list_campaign_supporters`: List campaign supporters. List the supporters (donor records) connected to one campaign.
- `classy_list_campaign_fundraising_pages`: List campaign fundraising pages. List the peer-to-peer fundraising pages of one campaign with their goal; pass aggregates=true for donations, donors and amount raised.
- `classy_list_campaign_fundraising_teams`: List campaign fundraising teams. List the fundraising teams of one campaign with their goal.
- `classy_list_campaign_registrations`: List campaign registrations. List the event registrations (attendees) of one campaign.
- `classy_list_campaign_activity`: List campaign activity. The campaign's recent activity feed (donations, new pages, milestones).
- `classy_list_transactions`: List transactions. List an organization's transactions (donations, ticket and registration purchases), newest first with sort=created\_at:desc. Contains donor names, emails and billing data. Filter e.g. status=success or purchased\_at\>=2026-01-01.
- `classy_get_transaction`: Get a transaction. One transaction with amounts, fees, status, donor, payment method, campaign, fundraising page and recurring plan.
- `classy_list_transaction_items`: List transaction items. The line items of one transaction (donation, tickets, fees).
- `classy_list_supporters`: List supporters. List an organization's supporters (donor records) with name, email, phone, address and opt-in. Filter e.g. email\_address=jane@example.org or last\_name=Smith.
- `classy_get_supporter`: Get a supporter. One supporter (donor record).
- `classy_list_recurring_donation_plans`: List recurring donation plans. List an organization's recurring donation plans (monthly and other repeating gifts) with amount, frequency, status and next charge.
- `classy_get_recurring_donation_plan`: Get a recurring donation plan. One recurring donation plan.
- `classy_list_recurring_donation_plan_transactions`: List a recurring plan's transactions. The charges made under one recurring donation plan.
- `classy_list_fundraising_pages`: List fundraising pages. List an organization's peer-to-peer fundraising pages with goal and owner; pass aggregates=true for donations, donors and amount raised.
- `classy_get_fundraising_page`: Get a fundraising page. One fundraising page: title, goal, owner and status; pass aggregates=true for donations, donors and amount raised.
- `classy_list_fundraising_page_donors`: List a fundraising page's donations. Every successful donation to one fundraising page (one entry per donation, anonymous and offline gifts included). Needs an admin app.
- `classy_get_fundraising_page_overview`: Get fundraising page overview. Aggregate donation totals of one fundraising page over time, by day or week.
- `classy_list_fundraising_teams`: List fundraising teams. List an organization's fundraising teams with their goal.
- `classy_get_fundraising_team`: Get a fundraising team. One fundraising team; pass aggregates=true for its totals.
- `classy_list_fundraising_team_donors`: List a fundraising team's donations. Every successful donation to one fundraising team. Needs an admin app.
- `classy_list_designations`: List designations. List the designations (funds or causes that campaigns raise money for).
- `classy_list_registrations`: List registrations. List an organization's event registrations (attendees) across campaigns.

### Your UsefulAPI plan (4)

- `classy_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `classy_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the GoFundMe Pro tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `classy_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for GoFundMe Pro (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `classy_cancel_subscription`: Cancel the paid plan. Cancel every paid GoFundMe Pro subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run classy\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with GoFundMe Pro in Claude or ChatGPT?

Check which campaigns are active and their goals. Review the newest donations and their fees. Track recurring donors and their charge history. Compare fundraising pages in a peer-to-peer campaign. Look up a supporter record by email address. Check the attendees of an event campaign. See [what you can do](https://usefulapi.io/classy/#uses) for the details.

### Is this an official GoFundMe Pro product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by GoFundMe Pro. The server calls the GoFundMe Pro API with your own GoFundMe Pro access, so it sees only the data that your account can see.

### How do I connect GoFundMe Pro to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **GoFundMe Pro by UsefulAPI** and the URL `https://classy.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Client ID** and **Client secret**. Then turn on **GoFundMe Pro by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http classy https://classy.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/classy/#connect).

### How do I connect GoFundMe Pro to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **GoFundMe Pro by UsefulAPI** and the URL `https://classy.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Client ID** and **Client secret**. Then install **GoFundMe Pro by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted GoFundMe Pro MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Client ID** and **Client secret**. See [Before you connect](https://usefulapi.io/classy/#setup) for where to find them.

### Do I put my GoFundMe Pro key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Client ID** and **Client secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my GoFundMe Pro credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the GoFundMe Pro API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in GoFundMe Pro.

### Can the AI change my GoFundMe Pro data?

All 26 GoFundMe Pro tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`classy_usage_status` is free). They do not change the limits of the GoFundMe Pro API, which still apply. Each subscription covers this GoFundMe Pro server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `classy_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `classy_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `classy_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a GoFundMe Pro tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `classy_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [GoFundMe Pro MCP server page](https://usefulapi.io/classy/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
