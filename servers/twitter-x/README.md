# X (Twitter) MCP server

> Look up users, search and read posts, and publish or delete your own posts in X. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by X (Twitter)).

- Server URL: https://twitter-x.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/twitter-x/

## Connect X (Twitter) to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name X (Twitter) by UsefulAPI, URL https://twitter-x.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=X%20(Twitter)%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ftwitter-x.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http twitter-x https://twitter-x.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install twitter-x@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'X (Twitter) by UsefulAPI' https://twitter-x.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add twitter-x --url https://twitter-x.usefulapi.io/mcp`, then `codex mcp login twitter-x`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name X (Twitter) by UsefulAPI, URL https://twitter-x.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name X (Twitter) by UsefulAPI, URL https://twitter-x.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://twitter-x.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you enter your own X (Twitter) app's client ID and secret, then sign in with your X (Twitter) account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In the **X Developer Console**, open your app → **User authentication settings** → Set up: App permissions **Read and write**, Type of App **Web App, Automated App or Bot**, Callback URI **https://twitter-x.usefulapi.io/callback**, Website URL your own site. Save, then copy the **OAuth 2.0 Client ID and Client Secret** from Keys and tokens (not the API Key or the Bearer Token). The secret is stored encrypted and is used only to sign you in and refresh your X access.

This server reads users, posts, search results, follows, mentions and likes, and publishes or deletes a post only when you ask. X bills the API use to your X developer account (pay-per-usage credits). You can revoke access any time in X under Settings → Security and account access → Apps and sessions.

## Example requests

- Find the 20 most recent posts that mention our product name, English only, without retweets.
- Look up the X account @XDevelopers and show its follower count and bio.
- List the last 10 posts from our company account, excluding replies.
- Publish a post that says our release is live, then reply to it with the changelog link.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this X (Twitter) server only.

## Tools (17)

### Read only (11)

- `twitterx_get_user_by_username`: Get a user by username. Look up an X user by username and return the user object (id, name, description, public metrics). Use this first to get the numeric user id the other tools need.
- `twitterx_get_user`: Get a user by id. Get one X user by numeric id, with the requested user fields.
- `twitterx_get_me`: Get the authenticated user. Return the X account that owns the token. Needs the X sign-in (user context); an app-only Bearer Token gets an error.
- `twitterx_get_followers`: List followers. List the followers of a user, one page at a time (up to 1000 per page). Follow meta.next\_token for more.
- `twitterx_get_following`: List accounts a user follows. List the accounts one user follows, one page at a time (up to 1000 per page).
- `twitterx_get_post`: Get a post by id. Get one X post by numeric id, with the requested post fields and expansions.
- `twitterx_get_posts`: Get several posts by id. Get up to 100 X posts in one call from a comma list of numeric ids.
- `twitterx_search_recent_posts`: Search recent posts. Search X posts from the last 7 days with the X query language (operators such as from:, to:, lang:, -is:retweet). Returns up to 100 posts per page.
- `twitterx_get_user_posts`: List a user's posts. List the posts of one user, newest first, one page at a time. Replies and retweets can be excluded.
- `twitterx_get_user_mentions`: List posts that mention a user. List posts that mention one user, one page at a time.
- `twitterx_get_liked_posts`: List posts a user liked. List the posts one user liked, one page at a time.

### Changes data (2)

- `twitterx_create_post`: Create a post. Publish one post from the authenticated account, only when the user asks for it. Needs a user-context access token and uses pay-per-usage credits. Set reply\_to\_post\_id to reply to a post.
- `twitterx_delete_post`: Delete a post. Delete one post from the authenticated account, only when the user asks for it. This cannot be undone. Needs a user-context access token.

### Your UsefulAPI plan (4)

- `twitterx_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `twitterx_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the X (Twitter) tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `twitterx_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for X (Twitter) (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `twitterx_cancel_subscription`: Cancel the paid plan. Cancel every paid X (Twitter) subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run twitterx\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with X (Twitter) in Claude or ChatGPT?

Monitor mentions of a product or account. Look up an account and its audience. Review the posts of one account. Publish a post or a reply. Delete one of your posts. See [what you can do](https://usefulapi.io/twitter-x/#uses) for the details.

### Is this an official X (Twitter) product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by X (Twitter). The server calls the X (Twitter) API with your own X (Twitter) access, so it sees only the data that your account can see.

### How do I connect X (Twitter) to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **X (Twitter) by UsefulAPI** and the URL `https://twitter-x.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your own **X (Twitter)** app's client ID and secret, then sign in and approve the access. Then turn on **X (Twitter) by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http twitter-x https://twitter-x.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/twitter-x/#connect).

### How do I connect X (Twitter) to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **X (Twitter) by UsefulAPI** and the URL `https://twitter-x.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your own **X (Twitter)** app's client ID and secret, then sign in and approve the access. Then install **X (Twitter) by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted X (Twitter) MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in with your own X (Twitter) API app (see [Before you connect](https://usefulapi.io/twitter-x/#setup)). You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

A X (Twitter) account with API access and your own X (Twitter) API app (its client ID and secret). See [Before you connect](https://usefulapi.io/twitter-x/#setup) for how to create it.

### Do I add an Authorization header to the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you enter your own X (Twitter) app's client ID and secret, then sign in with your X (Twitter) account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my X (Twitter) credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the X (Twitter) API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. You can revoke the access in X (Twitter) at any time.

### Can the AI change my X (Twitter) data?

Yes, if you approve it. 2 of the 13 X (Twitter) tools can create or change data. The other 11 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`twitterx_usage_status` is free). They do not change the limits of the X (Twitter) API, which still apply. Each subscription covers this X (Twitter) server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `twitterx_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `twitterx_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `twitterx_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a X (Twitter) tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `twitterx_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [X (Twitter) MCP server page](https://usefulapi.io/twitter-x/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
