# HeyGen MCP server

> Check credits, browse avatars and voices, render and read talking-avatar videos in HeyGen. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by HeyGen).

- Server URL: https://heygen.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/heygen/

## Connect HeyGen to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name HeyGen by UsefulAPI, URL https://heygen.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=HeyGen%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fheygen.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http heygen https://heygen.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install heygen@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'HeyGen by UsefulAPI' https://heygen.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add heygen --url https://heygen.usefulapi.io/mcp`, then `codex mcp login heygen`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name HeyGen by UsefulAPI, URL https://heygen.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name HeyGen by UsefulAPI, URL https://heygen.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://heygen.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **HeyGen API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in the HeyGen dashboard under **API**. The key is used only to call the HeyGen API on your behalf and to derive a private account id; it is never shown to anyone. Video creation spends credits on your account.

## Example requests

- How many credits does our HeyGen account have left?
- Which avatars can we use for a product video in English?
- Create a 30-second avatar video from this script with our default voice.
- Show the status of the video we rendered yesterday, and give me its link when it is ready.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this HeyGen server only.

## Tools (14)

### Read only (9)

- `heygen_get_user`: Get account. Show the HeyGen account behind the API key: profile, plan tier and credit balance. Call this first to check the key and the balance.
- `heygen_list_videos`: List videos. List the videos in the workspace with their status and title. Filter by folder or title. Use next\_token for the next page.
- `heygen_get_video`: Get video. Get one video: status, video\_url when completed, failure\_message when failed. Poll this after heygen\_create\_avatar\_video while the status is pending or processing; stop at completed or failed.
- `heygen_list_avatar_groups`: List avatar groups. List avatar groups: public HeyGen avatars or the workspace's own private avatars. Use next\_token for the next page.
- `heygen_list_avatar_looks`: List avatar looks. List avatar looks: the ids you pass as avatar\_id to heygen\_create\_avatar\_video. Filter by group, type or ownership.
- `heygen_list_voices`: List voices. List text-to-speech voices: public HeyGen voices or the workspace's private voices. Filter by language, gender or search text. Use the voice\_id in heygen\_create\_avatar\_video.
- `heygen_get_voice_capabilities`: Get voice capabilities. List the speech engines and models each language and accent supports. Use it to pick engine\_type and engine\_model for heygen\_create\_avatar\_video.
- `heygen_list_templates`: List templates. List the workspace's video templates. Use next\_token for the next page.
- `heygen_get_template`: Get template. Get one template by id.

### Changes data (1)

- `heygen_create_avatar_video`: Create avatar video. Start rendering a talking-avatar video from a text script (no audio upload). This spends credits on the account and cannot be undone. The render is asynchronous: it returns video\_id, then poll heygen\_get\_video. Get avatar\_id from heygen\_list\_avatar\_looks and engine\_type from heygen\_get\_voice\_capabilities. HeyGen API: POST /v3/videos (type avatar).

### Your UsefulAPI plan (4)

- `heygen_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `heygen_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the HeyGen tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `heygen_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for HeyGen (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `heygen_cancel_subscription`: Cancel the paid plan. Cancel every paid HeyGen subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run heygen\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with HeyGen in Claude or ChatGPT?

Check the account and credit balance. Pick an avatar and a voice for a video. Render a talking-avatar video from a script. Check the status of past renders. Browse templates before a new video. See [what you can do](https://usefulapi.io/heygen/#uses) for the details.

### Is this an official HeyGen product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by HeyGen. The server calls the HeyGen API with your own HeyGen access, so it sees only the data that your account can see.

### How do I connect HeyGen to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **HeyGen by UsefulAPI** and the URL `https://heygen.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **HeyGen API key**. Then turn on **HeyGen by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http heygen https://heygen.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/heygen/#connect).

### How do I connect HeyGen to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **HeyGen by UsefulAPI** and the URL `https://heygen.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **HeyGen API key**. Then install **HeyGen by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted HeyGen MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **HeyGen API key**. See [Before you connect](https://usefulapi.io/heygen/#setup) for where to find it.

### Do I put my HeyGen key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **HeyGen API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my HeyGen credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the HeyGen API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in HeyGen.

### Can the AI change my HeyGen data?

Yes, if you approve it. 1 of the 10 HeyGen tools can create or change data. The other 9 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`heygen_usage_status` is free). They do not change the limits of the HeyGen API, which still apply. Each subscription covers this HeyGen server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `heygen_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `heygen_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `heygen_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a HeyGen tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `heygen_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [HeyGen MCP server page](https://usefulapi.io/heygen/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
