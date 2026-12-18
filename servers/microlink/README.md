# Microlink MCP server

> Read web page metadata, text, links, screenshots, PDFs and Lighthouse audits in Microlink. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Microlink).

- Server URL: https://microlink.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/microlink/

## Connect Microlink to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Microlink by UsefulAPI, URL https://microlink.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Microlink%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fmicrolink.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http microlink https://microlink.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install microlink@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Microlink by UsefulAPI' https://microlink.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add microlink --url https://microlink.usefulapi.io/mcp`, then `codex mcp login microlink`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Microlink by UsefulAPI, URL https://microlink.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Microlink by UsefulAPI, URL https://microlink.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://microlink.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Microlink API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create a free key at **dashboard.microlink.io** (no card needed). The free key allows 25 requests a day; paid plans allow more. Your key is used only to call the Microlink API for you.

## Example requests

- Take a full-page screenshot of our pricing page and give me the image link.
- What is the title, description and main image of this article?
- Convert this documentation page to Markdown so you can read it.
- Which technologies does this website run on?
- List the email addresses on our contact page.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Microlink server only.

## Tools (17)

### Read only (13)

- `microlink_metadata`: Get page metadata. Read a page's normalized metadata: title, description, author, publisher, date, language, image, logo and url. Image fields come as asset objects with size and dimensions. Use it first to identify a page.
- `microlink_logo`: Get brand logo. Find the brand logo of a website. Returns an asset object with url, type and size, or null when no logo is detected.
- `microlink_screenshot`: Take a screenshot. Capture a website as an image and return a hosted image URL with width, height and size. Uses one request of the key's quota. Some sites need PRO plan options.
- `microlink_pdf`: Generate a PDF. Print a web page to a PDF and return a hosted PDF URL with size. Uses one request of the key's quota.
- `microlink_markdown`: Read page as Markdown. Convert a page to clean Markdown for reading. Navigation, scripts and styles are removed. Optional CSS selector limits the output to one element.
- `microlink_text`: Read page as plain text. Extract the readable plain text of a page. Optional CSS selector limits the output to one element.
- `microlink_html`: Read page HTML. Return the page HTML after JavaScript has run. Optional CSS selector limits the output to one element.
- `microlink_links`: List page links. List the links on a page as absolute web URLs, deduplicated. mailto:, javascript: and empty links are dropped.
- `microlink_images`: List page images. List the image URLs (img src) on a page.
- `microlink_emails`: List page email addresses. List the email addresses found on a page. Use it on contact or imprint pages.
- `microlink_technologies`: Detect page technologies. Detect the web technologies a site runs on (frameworks, analytics, CMS, hosting), using Wappalyzer rules.
- `microlink_lighthouse`: Run a Lighthouse audit. Run a Google Lighthouse audit of a page (performance, accessibility, best practices, SEO). Slow: it can take many seconds.
- `microlink_extract`: Extract custom fields. Scrape custom fields from a page with CSS selectors. Pass named rules, for example {"price": {"selector": ".price", "type": "number"}}. Returns one value per rule name.

### Your UsefulAPI plan (4)

- `microlink_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `microlink_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Microlink tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `microlink_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Microlink (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `microlink_cancel_subscription`: Cancel the paid plan. Cancel every paid Microlink subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run microlink\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Microlink in Claude or ChatGPT?

Get the title, description and main image of a page. Capture a page as a screenshot or PDF. Read a page as Markdown or plain text. List the links, images and emails on a page. Detect a site's technology and run a Lighthouse audit. Pull custom fields from a page with CSS selectors. See [what you can do](https://usefulapi.io/microlink/#uses) for the details.

### Is this an official Microlink product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Microlink. The server calls the Microlink API with your own Microlink access, so it sees only the data that your account can see.

### How do I connect Microlink to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Microlink by UsefulAPI** and the URL `https://microlink.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Microlink API key**. Then turn on **Microlink by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http microlink https://microlink.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/microlink/#connect).

### How do I connect Microlink to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Microlink by UsefulAPI** and the URL `https://microlink.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Microlink API key**. Then install **Microlink by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Microlink MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Microlink API key**. See [Before you connect](https://usefulapi.io/microlink/#setup) for where to find it.

### Do I put my Microlink key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Microlink API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Microlink credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Microlink API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Microlink.

### Can the AI change my Microlink data?

All 13 Microlink tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`microlink_usage_status` is free). They do not change the limits of the Microlink API, which still apply. Each subscription covers this Microlink server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `microlink_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `microlink_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `microlink_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Microlink tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `microlink_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Microlink MCP server page](https://usefulapi.io/microlink/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
