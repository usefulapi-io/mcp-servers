# Bonusly MCP server

> Read bonuses, users, achievements and redemptions; give or edit bonuses in Bonusly. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Bonusly).

- Server URL: https://bonusly.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/bonusly/

## Connect Bonusly to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Bonusly by UsefulAPI, URL https://bonusly.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Bonusly%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fbonusly.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http bonusly https://bonusly.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install bonusly@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Bonusly by UsefulAPI' https://bonusly.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add bonusly --url https://bonusly.usefulapi.io/mcp`, then `codex mcp login bonusly`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Bonusly by UsefulAPI, URL https://bonusly.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Bonusly by UsefulAPI, URL https://bonusly.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://bonusly.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Bonusly Personal Access Token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create one in Bonusly → **Settings → API** (a personal token), or Company → **Integrations → API & Tokens** (a company token; Global or Tech admins only). Bonusly shows the token once. It expires within 365 days.

## Example requests

- Who gave the most bonuses to the engineering team this month?
- Show me the recent bonuses that mention #teamwork.
- Give +10 to @alice for shipping the release, #teamwork.
- Which rewards were redeemed recently?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Bonusly server only.

## Tools (21)

### Read only (15)

- `bonusly_whoami`: Show the token's company and scopes. Show which company the API token belongs to, its application name, the scopes it holds, and the user it acts as, if any. Use it first to see what this connection can do.
- `bonusly_get_company`: Get the company. Return the company of the token's user.
- `bonusly_get_me`: Get the authenticated user. Return the user the token acts as. Needs a user token; a company-scoped token gets HTTP 400.
- `bonusly_list_users`: List users. List users in the company. Set include\_archived to also see deactivated users.
- `bonusly_get_user`: Get a user. Return one user by id, scoped to the token's company.
- `bonusly_autocomplete_users`: Search users by name or email. Find users whose display name, username or email matches a search text, ranked by relevance. Returns a compact list. Use it to find the id of a person before a bonus.
- `bonusly_list_bonuses`: List bonuses. List bonuses (peer recognitions) in the company. Filter by time, giver, receiver or hashtag.
- `bonusly_get_bonus`: Get a bonus. Return one bonus by id.
- `bonusly_list_user_bonuses`: List a user's bonuses. List the bonuses one user gave or received. Set role to giver or receiver to narrow it.
- `bonusly_list_achievements`: List recent achievements. List the 50 most recent achievements earned by users in the company.
- `bonusly_list_user_achievements`: List a user's achievements. List the achievements one user has earned.
- `bonusly_list_redemptions`: List fulfilled redemptions. List fulfilled reward redemptions for the company, newest first. Admin tokens only: other tokens get HTTP 403.
- `bonusly_get_redemption`: Get a redemption. Return one reward redemption by id, scoped to the token's company.
- `bonusly_list_user_redemptions`: List a user's redemptions. List the reward redemptions of one user.
- `bonusly_list_custom_rewards_redemptions`: List custom reward redemptions. List redemptions of the company's own custom catalog items (for example branded swag), filtered by state. Admin token required.

### Changes data (2)

- `bonusly_create_bonus`: Give a bonus. WRITE: give a bonus. Bonusly parses the reason for the amount, the @recipients and the #hashtags, for example '+10 @alice @bob for shipping #teamwork'. The tool does not send the privacy option. Admin tokens may set giver\_email to give on behalf of another user.
- `bonusly_update_bonus`: Edit a bonus reason (only within the edit window). WRITE: change the reason text of one bonus. Bonusly allows this only within a limited edit window after creation (the BonusEditing policy); admins may edit other users' bonuses in that window.

### Your UsefulAPI plan (4)

- `bonusly_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `bonusly_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Bonusly tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `bonusly_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Bonusly (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `bonusly_cancel_subscription`: Cancel the paid plan. Cancel every paid Bonusly subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run bonusly\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Bonusly in Claude or ChatGPT?

Find who gave and received the most bonuses. Find a colleague's id before giving a bonus. Give a bonus for a colleague's work. Correct a bonus reason within the edit window. Review achievements and redemptions. Check which company a token can use. See [what you can do](https://usefulapi.io/bonusly/#uses) for the details.

### Is this an official Bonusly product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Bonusly. The server calls the Bonusly API with your own Bonusly access, so it sees only the data that your account can see.

### How do I connect Bonusly to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Bonusly by UsefulAPI** and the URL `https://bonusly.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Bonusly Personal Access Token**. Then turn on **Bonusly by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http bonusly https://bonusly.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/bonusly/#connect).

### How do I connect Bonusly to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Bonusly by UsefulAPI** and the URL `https://bonusly.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Bonusly Personal Access Token**. Then install **Bonusly by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Bonusly MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Bonusly Personal Access Token**. See [Before you connect](https://usefulapi.io/bonusly/#setup) for where to find it.

### Do I put my Bonusly key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Bonusly Personal Access Token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Bonusly credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Bonusly API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Bonusly.

### Can the AI change my Bonusly data?

Yes, if you approve it. 2 of the 17 Bonusly tools can create or change data. The other 15 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`bonusly_usage_status` is free). They do not change the limits of the Bonusly API, which still apply. Each subscription covers this Bonusly server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `bonusly_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `bonusly_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `bonusly_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Bonusly tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `bonusly_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Bonusly MCP server page](https://usefulapi.io/bonusly/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
