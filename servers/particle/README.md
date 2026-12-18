# Particle MCP server

> Read devices and variables; call device functions and rename devices in Particle. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Particle).

- Server URL: https://particle.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/particle/

## Connect Particle to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Particle by UsefulAPI, URL https://particle.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Particle%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fparticle.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http particle https://particle.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install particle@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Particle by UsefulAPI' https://particle.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add particle --url https://particle.usefulapi.io/mcp`, then `codex mcp login particle`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Particle by UsefulAPI, URL https://particle.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Particle by UsefulAPI, URL https://particle.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://particle.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Particle access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create one with **particle token create** in the Particle CLI, or an API user token in the Particle console. Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which of our devices are offline right now?
- What is the current temperature reading from the device in the lobby?
- Show me all devices in the Field Sensors product, newest connection first.
- Call the reset function on device 3a2b1c and tell me what it returns.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Particle server only.

## Tools (13)

### Read only (7)

- `particle_get_user`: Get account. Show the signed-in Particle account: username, name, MFA status, and the Wi-Fi and cellular device counts that count against plan caps. Cheapest check that the access token works.
- `particle_get_access_token`: Get access token info. Show the access token in use: when it expires (0 means it never expires), the client that created it, its scopes, and the orgs it can reach.
- `particle_list_devices`: List devices. List the devices this account can see: claimed to it, or in a product it is on the team of. Newest handshake first, with online status, platform and product.
- `particle_list_product_devices`: List product devices. List the devices in one product, with paging and filters by ID, name, serial number or group. Default: 25 per page, newest connection first.
- `particle_get_device`: Get device. Get one device: name, owner, online status, last IP address, and the variables and functions it exposes.
- `particle_get_device_variable`: Get device variable. Read the current value of a variable that the device exposes.
- `particle_get_product`: Get product. Get one product: its ID, slug and name.

### Changes data (2)

- `particle_call_function`: Call device function. Call a function that the device exposes, with one optional text argument (max 63 characters). The device runs its own code, so the effect depends on the device. Returns the function's return value.
- `particle_rename_device`: Rename device. Set the name of a device. Renaming to the same name again changes nothing. Particle API: PUT /v1/devices/{device\_id} with name.

### Your UsefulAPI plan (4)

- `particle_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `particle_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Particle tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `particle_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Particle (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `particle_cancel_subscription`: Cancel the paid plan. Cancel every paid Particle subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run particle\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Particle in Claude or ChatGPT?

Find devices that are offline. Read a sensor value from a device. Check the access token and the account. Call a device function. Rename a device. See [what you can do](https://usefulapi.io/particle/#uses) for the details.

### Is this an official Particle product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Particle. The server calls the Particle API with your own Particle access, so it sees only the data that your account can see.

### How do I connect Particle to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Particle by UsefulAPI** and the URL `https://particle.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Particle access token**. Then turn on **Particle by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http particle https://particle.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/particle/#connect).

### How do I connect Particle to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Particle by UsefulAPI** and the URL `https://particle.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Particle access token**. Then install **Particle by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Particle MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Particle access token**. See [Before you connect](https://usefulapi.io/particle/#setup) for where to find it.

### Do I put my Particle key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Particle access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Particle credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Particle API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Particle.

### Can the AI change my Particle data?

Yes, if you approve it. 2 of the 9 Particle tools can create or change data. The other 7 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`particle_usage_status` is free). They do not change the limits of the Particle API, which still apply. Each subscription covers this Particle server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `particle_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `particle_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `particle_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Particle tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `particle_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Particle MCP server page](https://usefulapi.io/particle/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
