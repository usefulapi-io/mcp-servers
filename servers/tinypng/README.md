# TinyPNG MCP server

> Compress, resize and convert images with TinyPNG by URL, and check this month's compression count. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by TinyPNG).

- Server URL: https://tinypng.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/tinypng/

## Connect TinyPNG to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name TinyPNG by UsefulAPI, URL https://tinypng.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=TinyPNG%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ftinypng.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http tinypng https://tinypng.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install tinypng@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'TinyPNG by UsefulAPI' https://tinypng.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add tinypng --url https://tinypng.usefulapi.io/mcp`, then `codex mcp login tinypng`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name TinyPNG by UsefulAPI, URL https://tinypng.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name TinyPNG by UsefulAPI, URL https://tinypng.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://tinypng.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **TinyPNG API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Get a free key (500 compressions a month) at **tinify.com/developers**, then copy it from your **API dashboard**. Every compression, resize and conversion counts against your own Tinify quota. Your key is used only to call the Tinify API on your behalf; it is never shown to anyone.

## Example requests

- How many compressions have I used this month, and is my key valid?
- Compress this product photo: https://example.com/images/shoe.jpg
- Shrink the image at https://example.com/banner.png to 800 pixels wide.
- Convert https://example.com/logo.png to WebP and tell me how much smaller it is.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per API key, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per API key, 100,000 tool calls / month
- Max: $95/mo · $950/yr per API key, 1,000,000 tool calls / month

Each paid plan covers this TinyPNG server only.

## Tools (8)

### Read only (2)

- `tinypng_download_image`: Download a compressed image. Fetch the compressed image of an earlier tinypng\_compress\_image (its output\_url, valid about 48 hours) and return it as an image with its type, byte size, width and height. Images over 1 MB are described but not returned inline. Downloading does not use extra compression quota.
- `tinypng_get_usage`: Get compression usage this month. How many compressions your Tinify API key has used this calendar month (the Compression-Count header), and whether the key is valid. The check sends an empty request that Tinify refuses, so nothing is compressed and no quota is used. Compare with your Tinify plan (the free plan includes 500 per month). POST /shrink with no body.

### Changes data (2)

- `tinypng_compress_image`: Compress an image from a URL. WRITE (uses quota): ask TinyPNG (Tinify) to fetch a public image by URL (url, or an attachment from the chat) and compress it (JPEG, PNG, WebP, AVIF or JPEG XL). Returns the output\_url (Tinify's Location address of the compressed image), the compressed size and type, the savings when the input size is known, and the Compression-Count header (compressions used this month). The image is stored by Tinify for about 48 hours; output\_url needs your API key, so use tinypng\_download\_image to get the bytes and tinypng\_transform\_image to resize, convert or keep metadata. Each compression counts against the monthly quota of your Tinify API key (the free plan includes 500 per month); resizing and converting count one extra compression each.
- `tinypng_transform_image`: Resize, convert or keep metadata of a compressed image. WRITE (uses quota): apply a resize, a format conversion and/or metadata preservation to an image compressed earlier (the output\_url from tinypng\_compress\_image, valid about 48 hours). Returns the resulting type, byte size, width, height and Compression-Count; the image itself is returned too when include\_image is true and it is under 1 MB. Resize: method scale (give width OR height), or fit / cover / thumb (give width AND height); images are never scaled up. Convert: one or more of image/webp, image/jpeg, image/png, image/avif, image/jxl (several = the smallest is returned) or \*/\* (the smallest of WebP, JPEG, PNG); converting a transparent image to JPEG needs a background colour. Preserve: copyright, creation, location (location is JPEG only) keeps that metadata, which makes the file slightly larger. Each call is a fresh request: resize and convert each count one extra compression on your monthly Tinify quota, preserve is free. Tinify returns the bytes only (no new URL), so only include\_image gives you the transformed file, and only when it is under 1 MB.

### Your UsefulAPI plan (4)

- `tinypng_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `tinypng_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the TinyPNG tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `tinypng_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for TinyPNG (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `tinypng_cancel_subscription`: Cancel the paid plan. Cancel every paid TinyPNG subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run tinypng\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with TinyPNG in Claude or ChatGPT?

Compress an image from a URL. Resize an image to a given width. Convert an image to WebP or another format. Check how many compressions you used this month. See [what you can do](https://usefulapi.io/tinypng/#uses) for the details.

### Is this an official TinyPNG product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by TinyPNG. The server calls the TinyPNG API with your own TinyPNG access, so it sees only the data that your account can see.

### How do I connect TinyPNG to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **TinyPNG by UsefulAPI** and the URL `https://tinypng.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **TinyPNG API key**. Then turn on **TinyPNG by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http tinypng https://tinypng.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/tinypng/#connect).

### How do I connect TinyPNG to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **TinyPNG by UsefulAPI** and the URL `https://tinypng.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **TinyPNG API key**. Then install **TinyPNG by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted TinyPNG MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **TinyPNG API key**. See [Before you connect](https://usefulapi.io/tinypng/#setup) for where to find it.

### Do I put my TinyPNG key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **TinyPNG API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my TinyPNG credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the TinyPNG API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in TinyPNG.

### Can the AI change my TinyPNG data?

Yes, if you approve it. 2 of the 4 TinyPNG tools can create or change data. The other 2 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`tinypng_usage_status` is free). They do not change the limits of the TinyPNG API, which still apply. Each subscription covers this TinyPNG server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `tinypng_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `tinypng_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `tinypng_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a TinyPNG tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `tinypng_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [TinyPNG MCP server page](https://usefulapi.io/tinypng/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
