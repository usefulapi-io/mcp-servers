# DynaPictures MCP server

> List templates and media; generate images from templates and build image links in DynaPictures. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by DynaPictures).

- Server URL: https://dynapictures.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/dynapictures/

## Connect DynaPictures to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name DynaPictures by UsefulAPI, URL https://dynapictures.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=DynaPictures%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fdynapictures.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http dynapictures https://dynapictures.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install dynapictures@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'DynaPictures by UsefulAPI' https://dynapictures.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add dynapictures --url https://dynapictures.usefulapi.io/mcp`, then `codex mcp login dynapictures`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name DynaPictures by UsefulAPI, URL https://dynapictures.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name DynaPictures by UsefulAPI, URL https://dynapictures.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://dynapictures.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **DynaPictures API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it at **dynapictures.com/app/account** (or in the API console of any template). The key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- List my DynaPictures templates and the layer names in the social banner one.
- Generate a certificate image for Ana Novak from the certificate template.
- Build an image link for the event banner with the speaker name and photo.
- Show the images generated this month that match the keyword 'launch'.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this DynaPictures server only.

## Tools (13)

### Read only (7)

- `dynapictures_list_workspaces`: List workspaces. List the DynaPictures workspaces the API key's user belongs to, with their id and role. Good first call: the workspace id is needed for templates and media.
- `dynapictures_list_templates`: List templates. List the templates that have 'Sync to Zapier' enabled, with their uid, name and layer names. Layer names are what generate\_image overrides. Optionally filter by workspace id.
- `dynapictures_get_template`: Get a template. Get one template by uid, with its layers (name, type, size, text). Use the layer names when you call generate\_image or build\_image\_link.
- `dynapictures_search_generated_images`: Search generated images. Find images the caller's teams generated, oldest first, up to 200 per call. Filter by keyword, metadata text, or a start and end date. Use the date filters for large result sets.
- `dynapictures_list_media_assets`: List media assets. List the images and folders in a workspace's media library, 30 per page. Use the asset url in other tools or in generate\_image layers.
- `dynapictures_get_media_asset`: Get a media asset. Get one media asset by id, with its url, thumbnail url, mime type and size.
- `dynapictures_build_image_link`: Build an image link. Build a public image URL for a template with layer overrides, with no API call and no credit used. Paste it into an \<img\> tag or a page; the image renders when the link is opened. Identical links return a cached image.

### Changes data (2)

- `dynapictures_generate_image`: Generate an image. Render a template with your data and return the image URL. Each image or PDF page uses one image credit. Requests are NOT idempotent: a repeated call uses another credit, so do not retry a call that may have succeeded.
- `dynapictures_upload_media_from_url`: Upload media from a URL. Add an image to a workspace's media library from a public URL. The new asset can then be used in template layers.

### Your UsefulAPI plan (4)

- `dynapictures_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `dynapictures_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the DynaPictures tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `dynapictures_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for DynaPictures (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `dynapictures_cancel_subscription`: Cancel the paid plan. Cancel every paid DynaPictures subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run dynapictures\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with DynaPictures in Claude or ChatGPT?

Find a template and its layer names. Generate an image from a template. Build an image link without a credit. Search the images generated this month. Add an image to the media library. See [what you can do](https://usefulapi.io/dynapictures/#uses) for the details.

### Is this an official DynaPictures product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by DynaPictures. The server calls the DynaPictures API with your own DynaPictures access, so it sees only the data that your account can see.

### How do I connect DynaPictures to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **DynaPictures by UsefulAPI** and the URL `https://dynapictures.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **DynaPictures API key**. Then turn on **DynaPictures by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http dynapictures https://dynapictures.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/dynapictures/#connect).

### How do I connect DynaPictures to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **DynaPictures by UsefulAPI** and the URL `https://dynapictures.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **DynaPictures API key**. Then install **DynaPictures by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted DynaPictures MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **DynaPictures API key**. See [Before you connect](https://usefulapi.io/dynapictures/#setup) for where to find it.

### Do I put my DynaPictures key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **DynaPictures API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my DynaPictures credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the DynaPictures API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in DynaPictures.

### Can the AI change my DynaPictures data?

Yes, if you approve it. 2 of the 9 DynaPictures tools can create or change data. The other 7 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`dynapictures_usage_status` is free). They do not change the limits of the DynaPictures API, which still apply. Each subscription covers this DynaPictures server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `dynapictures_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `dynapictures_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `dynapictures_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a DynaPictures tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `dynapictures_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [DynaPictures MCP server page](https://usefulapi.io/dynapictures/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
