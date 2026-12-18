# Balena MCP server

> Read applications, devices, health and releases; rename devices and set notes in Balena. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Balena).

- Server URL: https://balena.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/balena/

## Connect Balena to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Balena by UsefulAPI, URL https://balena.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Balena%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fbalena.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http balena https://balena.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install balena@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Balena by UsefulAPI' https://balena.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add balena --url https://balena.usefulapi.io/mcp`, then `codex mcp login balena`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Balena by UsefulAPI, URL https://balena.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Balena by UsefulAPI, URL https://balena.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://balena.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Balena named API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create a named API key in your balenaCloud account settings. The key is used only to call the Balena API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which of our devices are offline right now, and in which application?
- Show the CPU, memory and storage of device 1a2b3c.
- What release is the staging fleet running, and which release has commit 4f9e2a1?
- Rename the device at the warehouse to 'Dock 3 gateway'.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Balena server only.

## Tools (14)

### Read only (8)

- `balena_get_current_user`: Get the account of the API key. Return the Balena user that the configured API key belongs to. Use it to confirm which account the tools act for.
- `balena_list_applications`: List applications. List the applications (fleets) the key can access, optionally only those in one organization (by handle). Each row has id, app\_name, slug and the device type. Returns { d: \[...\] }.
- `balena_get_application`: Get an application. Get one application by numeric id or by slug (org/app), with the devices it owns (expanded). Balena API: GET /v7/application(\<id\>) or GET /v7/application?$filter=slug eq '\<slug\>'.
- `balena_list_devices`: List devices. List devices, optionally only those in one application and/or only online or offline devices. Returns id, uuid, device\_name, is\_online, overall\_status, status, last\_connectivity\_event and version fields.
- `balena_get_device`: Get a device. Get one device by uuid or numeric id, with its application expanded. Balena API: GET /v7/device(uuid='\<uuid\>')?$expand=belongs\_to\_\_application or GET /v7/device(\<id\>).
- `balena_get_device_health`: Get device health. Get one device's online state, overall\_status, last connectivity event, CPU, memory and storage figures. Balena API: GET /v7/device(uuid='\<uuid\>')?$select=....
- `balena_list_releases`: List releases. List the releases (builds) of one application, optionally only the release with one commit hash. Returns id, commit, raw\_version, status and is\_invalidated.
- `balena_get_release`: Get a release. Get one release by its numeric id. Balena API: GET /v7/release(\<id\>).

### Changes data (2)

- `balena_rename_device`: Rename a device. Set the display name of one device. It changes only the name; it does not touch the running software. Balena API: PATCH /v7/device(uuid='\<uuid\>') with { device\_name }.
- `balena_add_device_note`: Set a device note. Replace the free-text note on one device, for example an owner or a location reminder. It does not touch the running software. Balena API: PATCH /v7/device(uuid='\<uuid\>') with { note }.

### Your UsefulAPI plan (4)

- `balena_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `balena_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Balena tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `balena_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Balena (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `balena_cancel_subscription`: Cancel the paid plan. Cancel every paid Balena subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run balena\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Balena in Claude or ChatGPT?

Find devices that are offline. Check the health of one device. Find the release with a commit. Rename a device or set its note. Confirm which account a key acts for. See [what you can do](https://usefulapi.io/balena/#uses) for the details.

### Is this an official Balena product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Balena. The server calls the Balena API with your own Balena access, so it sees only the data that your account can see.

### How do I connect Balena to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Balena by UsefulAPI** and the URL `https://balena.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Balena named API key**. Then turn on **Balena by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http balena https://balena.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/balena/#connect).

### How do I connect Balena to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Balena by UsefulAPI** and the URL `https://balena.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Balena named API key**. Then install **Balena by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Balena MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Balena named API key**. See [Before you connect](https://usefulapi.io/balena/#setup) for where to find it.

### Do I put my Balena key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Balena named API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Balena credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Balena API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Balena.

### Can the AI change my Balena data?

Yes, if you approve it. 2 of the 10 Balena tools can create or change data. The other 8 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`balena_usage_status` is free). They do not change the limits of the Balena API, which still apply. Each subscription covers this Balena server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `balena_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `balena_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `balena_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Balena tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `balena_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Balena MCP server page](https://usefulapi.io/balena/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
