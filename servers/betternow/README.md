# BetterNow MCP server

> Read fundraisers, donations, teams and events; create fundraisers and teams in BetterNow. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by BetterNow).

- Server URL: https://betternow.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/betternow/

## Connect BetterNow to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name BetterNow by UsefulAPI, URL https://betternow.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=BetterNow%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fbetternow.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http betternow https://betternow.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install betternow@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'BetterNow by UsefulAPI' https://betternow.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add betternow --url https://betternow.usefulapi.io/mcp`, then `codex mcp login betternow`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name BetterNow by UsefulAPI, URL https://betternow.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name BetterNow by UsefulAPI, URL https://betternow.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://betternow.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **BetterNow client ID**, **BetterNow client secret** and **Anchor (optional)**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the application in the BetterNow charity dashboard → **Integrations**. The client secret is shown once, when you create it. The anchor is the resource the token may use, such as `charity:42`; leave it empty if the application has only one.

## Example requests

- Which fundraisers in our charity raised the most this month?
- Show the donations to the spring appeal fundraiser, with amounts and dates.
- List the teams in our 2026 marathon event and their goals.
- Create a fundraising page for Jane Smith under the youth project on site 12.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this BetterNow server only.

## Tools (28)

### Read only (20)

- `betternow_get_organisation`: Get an organisation. Get one charity (organisation) by id: name, description, and links to its projects, fundraisers and donations.
- `betternow_list_organisation_projects`: List an organisation's projects. List the projects (campaigns) of one organisation. Paginated: 50 per range.
- `betternow_list_organisation_fundraisers`: List an organisation's fundraisers. List the fundraising pages of one organisation. Paginated: 50 per range.
- `betternow_list_organisation_donations`: List an organisation's donations. List the donations received by one organisation (public donation fields, no donor details). Paginated.
- `betternow_get_project`: Get a project. Get one project by id: name, description, state, and links to its fundraisers and donations.
- `betternow_list_project_fundraisers`: List a project's fundraisers. List the fundraising pages that support one project. Paginated.
- `betternow_list_events`: List events. List the events (for example sports events) that use BetterNow fundraising. Paginated.
- `betternow_get_event`: Get an event. Get one event by id: name, dates, location, and links to its projects, fundraisers and teams.
- `betternow_list_sites`: List sites. List the BetterNow and branded sites (hostname, subdomain, custom domain) of the anchor. Paginated.
- `betternow_list_fundraisers`: List fundraisers. List the fundraising pages visible to the anchor (name, goal, state, owner links). Paginated: 50 per range.
- `betternow_get_fundraiser`: Get a fundraiser. Get one fundraising page by id or slug: goal, end date, state, owner, team and project links.
- `betternow_list_fundraiser_donations`: List a fundraiser's donations. List the donations made to one fundraising page (amount, comment, date; no donor details). Paginated.
- `betternow_list_fundraiser_updates`: List a fundraiser's updates. List the progress updates posted on one fundraising page. Paginated.
- `betternow_get_donation`: Get a donation. Get one donation by id: amount, comment, date, and the fundraiser, team, project and event it went to. Public fields only.
- `betternow_get_donation_details`: Get private donation details. Get the PRIVATE details of one donation (donor name, address, tax id, payment). Needs the donation\_details:read scope. Use the id from the donation's private\_details\_url.
- `betternow_get_person`: Get a person. Get one person (donor or fundraiser) by id: name, email, phone, consent and links to their donations, fundraisers and teams. Needs people:read.
- `betternow_list_person_donations`: List a person's donations. List the donations made by one person. Needs people:read. Paginated.
- `betternow_list_teams`: List teams. List the fundraising teams of the anchor (name, goal, captain, state). Paginated.
- `betternow_get_team`: Get a team. Get one team by id: name, goal, captain, state, and links to its fundraisers, donations and projects.
- `betternow_list_team_fundraisers`: List a team's fundraisers. List the fundraising pages that are members of one team. Paginated.

### Changes data (4)

- `betternow_create_fundraiser`: Create a fundraiser. CREATES a public fundraising page for a person under a project and site. Needs fundraisers:write. Only call when the user asks for it.
- `betternow_create_team`: Create a team. CREATES a public fundraising team under an event and site. Needs teams:write. Only call when the user asks for it.
- `betternow_add_fundraiser_to_team`: Add a fundraiser to a team. CHANGES a team: adds one fundraising page as a member. Needs team\_memberships:write.
- `betternow_remove_fundraiser_from_team`: Remove a fundraiser from its team. CHANGES a team: removes one fundraising page from its team (the page stays). Needs team\_memberships:write.

### Your UsefulAPI plan (4)

- `betternow_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `betternow_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the BetterNow tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `betternow_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for BetterNow (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `betternow_cancel_subscription`: Cancel the paid plan. Cancel every paid BetterNow subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run betternow\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with BetterNow in Claude or ChatGPT?

Review fundraisers and their donations. See a charity's projects and donations. Review an event and its teams. Create a fundraising page. Create a team or add a page to a team. See [what you can do](https://usefulapi.io/betternow/#uses) for the details.

### Is this an official BetterNow product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by BetterNow. The server calls the BetterNow API with your own BetterNow access, so it sees only the data that your account can see.

### How do I connect BetterNow to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **BetterNow by UsefulAPI** and the URL `https://betternow.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **BetterNow client ID**, **BetterNow client secret** and **Anchor (optional)**. Then turn on **BetterNow by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http betternow https://betternow.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/betternow/#connect).

### How do I connect BetterNow to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **BetterNow by UsefulAPI** and the URL `https://betternow.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **BetterNow client ID**, **BetterNow client secret** and **Anchor (optional)**. Then install **BetterNow by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted BetterNow MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **BetterNow client ID**, **BetterNow client secret** and **Anchor (optional)**. See [Before you connect](https://usefulapi.io/betternow/#setup) for where to find them.

### Do I put my BetterNow key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **BetterNow client ID**, **BetterNow client secret** and **Anchor (optional)**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my BetterNow credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the BetterNow API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in BetterNow.

### Can the AI change my BetterNow data?

Yes, if you approve it. 4 of the 24 BetterNow tools can create or change data. The other 20 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`betternow_usage_status` is free). They do not change the limits of the BetterNow API, which still apply. Each subscription covers this BetterNow server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `betternow_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `betternow_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `betternow_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a BetterNow tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `betternow_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [BetterNow MCP server page](https://usefulapi.io/betternow/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
