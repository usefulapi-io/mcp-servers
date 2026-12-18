# Bannerbear MCP server

> Generate images, videos, and screenshots from your Bannerbear templates via AI. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Bannerbear).

- Server URL: https://bannerbear.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/bannerbear/

## Connect Bannerbear to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Bannerbear by UsefulAPI, URL https://bannerbear.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Bannerbear%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fbannerbear.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http bannerbear https://bannerbear.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install bannerbear@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Bannerbear by UsefulAPI' https://bannerbear.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add bannerbear --url https://bannerbear.usefulapi.io/mcp`, then `codex mcp login bannerbear`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Bannerbear by UsefulAPI, URL https://bannerbear.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Bannerbear by UsefulAPI, URL https://bannerbear.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://bannerbear.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Bannerbear API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in the Bannerbear dashboard → your **project → Settings → API Key**. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- How much of my image quota have I used this month?
- List my templates so I can pick one for a sale banner.
- Show the last 10 images I generated and whether they finished.
- Make a banner from my 'Sale' template with the headline 'Summer Sale 20% off'.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr, 100,000 tool calls / month
- Max: $95/mo · $950/yr, 1,000,000 tool calls / month

Each paid plan covers this Bannerbear server only.

## Tools (19)

### Read only (11)

- `bannerbear_get_account`: Get account. Get account details and usage: api\_usage, api\_quota, and paid\_plan\_name.
- `bannerbear_list_templates`: List templates. List the templates in the project. Filter/paginate with page, tag, name, and limit.
- `bannerbear_get_template`: Get template. Get a single template incl. its available\_modifications (the layers you can override when generating).
- `bannerbear_list_template_sets`: List template sets. List the template sets in the project (used by collections).
- `bannerbear_get_template_set`: Get template set. Get a single template set and the templates it contains.
- `bannerbear_list_images`: List images. List generated images in the project (paginated).
- `bannerbear_get_image`: Get image. Get a single generated image — poll this to check an async render (status: pending | completed | failed; image\_url populates on completion).
- `bannerbear_get_video`: Get video. Get a single generated video — poll this to check an async render (status: pending | completed | failed; video\_url populates on completion).
- `bannerbear_get_collection`: Get collection. Get a single collection — poll this to check an async render (status: pending | completed | failed; image\_urls map populates on completion).
- `bannerbear_list_fonts`: List fonts. List the fonts available for use in template modifications.
- `bannerbear_list_effects`: List effects. List the image effects available for use in template modifications.

### Changes data (4)

- `bannerbear_create_image`: Create image. Generate an image from a template (additive; CONSUMES API quota). Async by default: returns a `pending` image whose uid you poll with bannerbear\_get\_image. Set synchronous:true to block and receive the finished image (image\_url populated) via the sync host.
- `bannerbear_create_collection`: Create collection. Generate a collection of images from a template set (additive; CONSUMES API quota). Async: returns a `pending` collection whose uid you poll with bannerbear\_get\_collection (image\_urls map populates on completion).
- `bannerbear_create_screenshot`: Create screenshot. Capture a screenshot of a web page (additive; CONSUMES API quota). Async by default: returns a `pending` screenshot to poll. Set synchronous:true to block and receive the finished screenshot via the sync host.
- `bannerbear_create_video`: Create video. Generate a video from a video template (additive; CONSUMES API quota). Async: returns a `pending` video whose uid you poll with bannerbear\_get\_video (video\_url populates on completion).

### Your UsefulAPI plan (4)

- `bannerbear_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `bannerbear_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Bannerbear tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `bannerbear_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Bannerbear (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `bannerbear_cancel_subscription`: Cancel the paid plan. Cancel every paid Bannerbear subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run bannerbear\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Bannerbear in Claude or ChatGPT?

Generate an image from a template. Create a set of images from a template set. Capture a screenshot of a web page. Make a video from a video template. Browse templates, fonts and effects. Check recent images and API usage. See [what you can do](https://usefulapi.io/bannerbear/#uses) for the details.

### Is this an official Bannerbear product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Bannerbear. The server calls the Bannerbear API with your own Bannerbear access, so it sees only the data that your account can see.

### How do I connect Bannerbear to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Bannerbear by UsefulAPI** and the URL `https://bannerbear.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Bannerbear API key**. Then turn on **Bannerbear by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http bannerbear https://bannerbear.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/bannerbear/#connect).

### How do I connect Bannerbear to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Bannerbear by UsefulAPI** and the URL `https://bannerbear.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Bannerbear API key**. Then install **Bannerbear by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Bannerbear MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Bannerbear API key**. See [Before you connect](https://usefulapi.io/bannerbear/#setup) for where to find it.

### Do I put my Bannerbear key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Bannerbear API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Bannerbear credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Bannerbear API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Bannerbear.

### Can the AI change my Bannerbear data?

Yes, if you approve it. 4 of the 15 Bannerbear tools can create or change data. The other 11 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`bannerbear_usage_status` is free). They do not change the limits of the Bannerbear API, which still apply. Each subscription covers this Bannerbear server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `bannerbear_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `bannerbear_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `bannerbear_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Bannerbear tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `bannerbear_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Bannerbear MCP server page](https://usefulapi.io/bannerbear/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
