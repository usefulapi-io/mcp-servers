# Cincopa MCP server

> List assets and galleries, edit their metadata, upload from URLs and delete media in Cincopa. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Cincopa).

- Server URL: https://cincopa.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/cincopa/

## Connect Cincopa to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Cincopa by UsefulAPI, URL https://cincopa.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Cincopa%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fcincopa.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http cincopa https://cincopa.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install cincopa@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Cincopa by UsefulAPI' https://cincopa.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add cincopa --url https://cincopa.usefulapi.io/mcp`, then `codex mcp login cincopa`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Cincopa by UsefulAPI, URL https://cincopa.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Cincopa by UsefulAPI, URL https://cincopa.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://cincopa.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Cincopa api_token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in your Cincopa account under **API Tokens**. Give it the permissions you need: read-only for listing, and write or delete only if you want those tools. Your token is used only to call the API on your behalf and to derive a private account id.

## Example requests

- Which videos in our library have no tags yet?
- Show me every asset in the onboarding gallery.
- Upload this image URL into our media library and tell me its status.
- Which live streams are on our account right now?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Cincopa server only.

## Tools (19)

### Read only (7)

- `cincopa_check_connection`: Check API connection. Check that the api\_token works. Returns the account id, the user id and the permissions the token holds (for example asset.\*, gallery.\*).
- `cincopa_list_assets`: List assets. List media assets (video, image, audio, other) in the account, with search and filters. Use rid for one exact asset.
- `cincopa_get_asset_tags`: List asset tags. List the tags used on the account's assets. Use the names with cincopa\_list\_assets (tag filter).
- `cincopa_get_upload_status`: Get upload status. Check the status of an upload started with cincopa\_upload\_asset\_from\_url, by its status\_id.
- `cincopa_list_galleries`: List galleries. List galleries (video collections) in the account, with search and tag filters. Use the fid of a gallery with cincopa\_get\_gallery\_items.
- `cincopa_get_gallery_items`: List gallery items. List the assets in one gallery, by its fid.
- `cincopa_list_live_streams`: List live streams. List the live streams in the account with their state.

### Changes data (8)

- `cincopa_set_asset_meta`: Update asset metadata. Change the caption, description, tags or reference\_id of one asset. Only the fields you pass change.
- `cincopa_upload_asset_from_url`: Upload asset from URL. Start an upload where Cincopa fetches a public file URL (image, video, audio or document). Returns a status\_id; check it with cincopa\_get\_upload\_status.
- `cincopa_delete_asset`: Delete asset. Permanently delete one asset by its rid. The asset is removed from every gallery. This cannot be undone.
- `cincopa_create_gallery`: Create gallery. Create an empty gallery with a name and an optional description.
- `cincopa_set_gallery_meta`: Update gallery metadata. Change the name, description or tags of one gallery. Only the fields you pass change.
- `cincopa_add_gallery_items`: Add assets to gallery. Add one or more existing assets to a gallery, at the top or the bottom.
- `cincopa_remove_gallery_items`: Remove assets from gallery. Remove one or more assets from a gallery. The assets themselves are kept (delete\_assets is always no).
- `cincopa_delete_gallery`: Delete gallery. Delete one gallery. By default its assets are kept; set delete\_assets to true to delete the assets too.

### Your UsefulAPI plan (4)

- `cincopa_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `cincopa_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Cincopa tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `cincopa_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Cincopa (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `cincopa_cancel_subscription`: Cancel the paid plan. Cancel every paid Cincopa subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run cincopa\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Cincopa in Claude or ChatGPT?

Review the tags and find assets that need better ones. Read the assets of one gallery. Upload a file from a public URL. Build a gallery from existing assets. Check the live streams on the account. See [what you can do](https://usefulapi.io/cincopa/#uses) for the details.

### Is this an official Cincopa product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Cincopa. The server calls the Cincopa API with your own Cincopa access, so it sees only the data that your account can see.

### How do I connect Cincopa to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Cincopa by UsefulAPI** and the URL `https://cincopa.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Cincopa api_token**. Then turn on **Cincopa by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http cincopa https://cincopa.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/cincopa/#connect).

### How do I connect Cincopa to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Cincopa by UsefulAPI** and the URL `https://cincopa.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Cincopa api_token**. Then install **Cincopa by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Cincopa MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Cincopa api_token**. See [Before you connect](https://usefulapi.io/cincopa/#setup) for where to find it.

### Do I put my Cincopa key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Cincopa api_token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Cincopa credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Cincopa API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Cincopa.

### Can the AI change my Cincopa data?

Yes, if you approve it. 8 of the 15 Cincopa tools can create or change data. The other 7 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`cincopa_usage_status` is free). They do not change the limits of the Cincopa API, which still apply. Each subscription covers this Cincopa server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `cincopa_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `cincopa_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `cincopa_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Cincopa tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `cincopa_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Cincopa MCP server page](https://usefulapi.io/cincopa/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
