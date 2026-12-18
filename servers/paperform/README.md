# Paperform MCP server

> Read Paperform forms, submissions, products and coupons, Papersign documents, and manage coupons. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Paperform).

- Server URL: https://paperform.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/paperform/

## Connect Paperform to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Paperform by UsefulAPI, URL https://paperform.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Paperform%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fpaperform.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http paperform https://paperform.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install paperform@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Paperform by UsefulAPI' https://paperform.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add paperform --url https://paperform.usefulapi.io/mcp`, then `codex mcp login paperform`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Paperform by UsefulAPI, URL https://paperform.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Paperform by UsefulAPI, URL https://paperform.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://paperform.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Paperform API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Paperform → **Account → Developer** (paperform.co/account/developer). API access comes with Paperform plans that include the Standard or Business API, or Papersign plans with the Papersign API. Your key is used only to call the Paperform API on your behalf; it is never shown to anyone.

## Example requests

- How many submissions did my contact form get this week?
- Show the latest 10 submissions on my booking form.
- Which coupon codes are active on my order form?
- How many units of each product have been sold on my shop form?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Paperform server only.

## Tools (27)

### Read only (19)

- `paperform_list_forms`: List forms. List the forms in the Paperform account (id, slug, custom\_slug, title, url, live, tags, submission\_count, space\_id, dates), newest first. Search by title, or also by slug/custom\_slug with search\_fields. Start here to find the slug or id the other tools need.
- `paperform_get_form`: Get a form. Fetch one form by slug, custom slug or id: title, description, url, live flag, tags, submission\_count, space and dates.
- `paperform_list_form_fields`: List form fields. List a form's questions (key, title, type, required, custom\_key, description, options). The field keys are the keys of a submission's `data` object, so read this to interpret answers.
- `paperform_list_submissions`: List submissions. List one page of a form's completed submissions, newest first: answers (`data`, keyed by field key — see paperform\_list\_form\_fields), device and UTM info, payment `charge`, generated PDFs and created\_at. Page with skip/next\_skip or after\_id/last\_id; filter by date.
- `paperform_get_submission`: Get a submission. Fetch one submission by id, with every answer, device info, payment charge and PDFs.
- `paperform_list_partial_submissions`: List partial submissions. List one page of a form's partial submissions (someone started the form), newest first: answers so far, last\_answered field, dates. Partials that were later completed stay in the list with submitted\_at set; only those with submitted\_at null are abandoned. Useful for drop-off analysis and follow-ups.
- `paperform_get_partial_submission`: Get a partial submission. Fetch one partial submission by id, with the answers given so far. It may have been completed since (submitted\_at set); submitted\_at null means abandoned.
- `paperform_list_products`: List form products. List the products sold on a form (SKU, name, price, quantity in stock, sold, minimum/maximum, discountable, images).
- `paperform_get_product`: Get a form product. Fetch one product on a form by SKU: price, quantity in stock, sold count, limits.
- `paperform_list_coupons`: List form coupons. List a form's coupon codes (code, enabled, target, discountAmount or discountPercentage, expiresAt).
- `paperform_get_coupon`: Get a form coupon. Fetch one coupon on a form by code.
- `paperform_list_webhooks`: List form webhooks. List the webhooks on a form (id, target\_url, triggers: submission / partial\_submission, dates). Needs the Business API.
- `paperform_list_spaces`: List spaces. List the account's spaces (folders that group forms): id, name, dates. Needs the Business API.
- `paperform_list_space_forms`: List the forms in a space. List the forms in one space. Needs the Business API.
- `paperform_list_papersign_documents`: List Papersign documents. List Papersign e-signature documents (id, name, status, folder, space, signers, variables, source form/submission, sent/completed dates), filtered by name, status, folder, space or the Paperform submission that created them. Needs the Papersign API.
- `paperform_get_papersign_document`: Get a Papersign document. Fetch one Papersign document by id: status, signers and their progress, variables, folder, space and dates. Needs the Papersign API.
- `paperform_get_signed_document_url`: Get the signed PDF link. Get a download link for a completed (fully signed) Papersign document as a PDF. A fresh link is made on each call and is valid for one week (expires\_at\_utc). Needs the Papersign API.
- `paperform_list_papersign_folders`: List Papersign folders. List Papersign folders (id, name, parent\_id, space\_id), optionally inside one space or folder. Needs the Papersign API.
- `paperform_list_papersign_spaces`: List Papersign spaces. List Papersign spaces (id, name, root\_folder\_id). Needs the Papersign API.

### Changes data (4)

- `paperform_create_coupon`: Create a form coupon. WRITE: create a coupon code on a form, with a fixed discountAmount or a discountPercentage (not both), an optional target (price or subscription) and expiry. Respondents can use it at checkout as soon as it is enabled. Undo: paperform\_update\_coupon with enabled=false.
- `paperform_update_coupon`: Update a form coupon. WRITE: change a coupon on a form — enable or disable it, change its discount (amount or percentage), target or expiry (null = never expires). Only the fields you pass are sent.
- `paperform_set_product_quantity`: Set a product's stock quantity. WRITE: set how many units of a form product are available (its stock quantity), e.g. after restocking. Replaces the current value; read it first with paperform\_get\_product. Not atomic: it overwrites rather than adjusts, so a sale between your read and this write is lost.
- `paperform_set_product_sold`: Set a product's sold count. WRITE: set the number of units of a form product recorded as sold (e.g. to correct it after a refund or an offline sale). Replaces the current value; read it first with paperform\_get\_product. Not atomic: it overwrites rather than adjusts, so a sale between your read and this write is lost.

### Your UsefulAPI plan (4)

- `paperform_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `paperform_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Paperform tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `paperform_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Paperform (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `paperform_cancel_subscription`: Cancel the paid plan. Cancel every paid Paperform subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run paperform\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Paperform in Claude or ChatGPT?

Read the latest submissions of a form. Find people who started a form but did not finish. Check product stock and sales on a shop form. Check, add, enable or disable coupon codes. Check Papersign documents and get a signed PDF. See [what you can do](https://usefulapi.io/paperform/#uses) for the details.

### Is this an official Paperform product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Paperform. The server calls the Paperform API with your own Paperform access, so it sees only the data that your account can see.

### How do I connect Paperform to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Paperform by UsefulAPI** and the URL `https://paperform.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Paperform API key**. Then turn on **Paperform by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http paperform https://paperform.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/paperform/#connect).

### How do I connect Paperform to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Paperform by UsefulAPI** and the URL `https://paperform.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Paperform API key**. Then install **Paperform by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Paperform MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Paperform API key**. See [Before you connect](https://usefulapi.io/paperform/#setup) for where to find it.

### Do I put my Paperform key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Paperform API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Paperform credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Paperform API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Paperform.

### Can the AI change my Paperform data?

Yes, if you approve it. 4 of the 23 Paperform tools can create or change data. The other 19 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`paperform_usage_status` is free). They do not change the limits of the Paperform API, which still apply. Each subscription covers this Paperform server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `paperform_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `paperform_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `paperform_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Paperform tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `paperform_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Paperform MCP server page](https://usefulapi.io/paperform/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
