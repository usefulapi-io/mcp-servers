# Tailscale MCP server

> Read devices, users, keys, ACLs and DNS for a tailnet; manage devices, routes and auth keys. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Tailscale).

- Server URL: https://tailscale.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/tailscale/

## Connect Tailscale to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Tailscale by UsefulAPI, URL https://tailscale.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Tailscale%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ftailscale.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http tailscale https://tailscale.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install tailscale@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Tailscale by UsefulAPI' https://tailscale.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add tailscale --url https://tailscale.usefulapi.io/mcp`, then `codex mcp login tailscale`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Tailscale by UsefulAPI, URL https://tailscale.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Tailscale by UsefulAPI, URL https://tailscale.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://tailscale.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Tailscale API access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Generate one in the Tailscale admin console → **Settings → Keys → API access tokens**. Your credentials are used only to call the API on your behalf and to derive a private account id; they are never shown to anyone.

## Example requests

- Which devices in our network have not been seen in the last 30 days?
- List the users on our network and their roles.
- Which of our auth keys are about to expire?
- Rename the device 'laptop-3' to 'front-desk-pc'.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr, 100,000 tool calls / month
- Max: $95/mo · $950/yr, 1,000,000 tool calls / month

Each paid plan covers this Tailscale server only.

## Tools (27)

### Read only (14)

- `tailscale_list_devices`: List devices. List all devices in the tailnet (name, addresses, OS, last seen, tags, etc.).
- `tailscale_get_device`: Get device. Get a single device by id.
- `tailscale_list_device_routes`: List device routes. List the subnet routes a device advertises and which are enabled.
- `tailscale_list_keys`: List keys. List auth keys and API access tokens for the tailnet.
- `tailscale_get_key`: Get key. Get details of a single auth key / API access token by id (capabilities, expiry, usage).
- `tailscale_get_policy_file`: Get policy file. Get the tailnet's ACL / policy file (returned as JSON via the Accept header, not HuJSON).
- `tailscale_list_dns_nameservers`: List DNS nameservers. List the global DNS nameservers configured for the tailnet.
- `tailscale_get_dns_preferences`: Get DNS preferences. Get the tailnet's DNS preferences (e.g. whether MagicDNS is enabled).
- `tailscale_list_dns_searchpaths`: List DNS search paths. List the DNS search paths (search domains) configured for the tailnet.
- `tailscale_get_split_dns`: Get split DNS. Get the tailnet's split-DNS configuration — a map of domain → nameservers.
- `tailscale_list_users`: List users. List users of the tailnet, optionally filtered by type, role or status.
- `tailscale_get_user`: Get user. Get a single user by id.
- `tailscale_list_webhooks`: List webhooks. List the webhook endpoints configured for the tailnet.
- `tailscale_get_tailnet_settings`: Get tailnet settings. Get the tailnet's settings (device approval, key expiry, posture, etc.).

### Changes data (9)

- `tailscale_authorize_device`: Authorize device. Authorize or de-authorize a device (only relevant when device approval is enabled for the tailnet).
- `tailscale_set_device_name`: Set device name. Set (rename) a device's name.
- `tailscale_set_device_tags`: Set device tags. Set a device's ACL tags. REPLACES the device's existing tags.
- `tailscale_expire_device_key`: Expire device key. Expire a device's node key, forcing it to re-authenticate — a security response to a compromised or lost device.
- `tailscale_set_device_routes`: Set device routes. Set the subnet routes ENABLED for a device (from the routes it advertises). REPLACES the enabled set.
- `tailscale_set_policy_file`: Set policy file. WRITE: Replace the tailnet's ACL / policy file with HuJSON or JSON text. Ask the user before setting confirm to true. Without confirm, only validates and writes nothing. REPLACES the whole file; a wrong policy can cut off users and devices. Tailscale REST: POST /tailnet/{tailnet}/acl (validate: POST /tailnet/{tailnet}/acl/validate).
- `tailscale_create_auth_key`: Create auth key. Create a new auth key for the tailnet (used to register new devices).
- `tailscale_delete_key`: Delete key. Delete (revoke) an auth key or API access token by id — a security response.
- `tailscale_delete_device`: Delete device. Delete a device, removing it from the tailnet.

### Your UsefulAPI plan (4)

- `tailscale_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `tailscale_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Tailscale tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `tailscale_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Tailscale (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `tailscale_cancel_subscription`: Cancel the paid plan. Cancel every paid Tailscale subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run tailscale\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Tailscale in Claude or ChatGPT?

Find devices that have not been seen lately. Check users, keys and their expiry. Review ACLs, DNS and tailnet settings. Rename or tag devices, change approval or subnet routes. Respond to a lost device or leaked key. See [what you can do](https://usefulapi.io/tailscale/#uses) for the details.

### Is this an official Tailscale product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Tailscale. The server calls the Tailscale API with your own Tailscale access, so it sees only the data that your account can see.

### How do I connect Tailscale to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Tailscale by UsefulAPI** and the URL `https://tailscale.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Tailscale API access token**. Then turn on **Tailscale by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http tailscale https://tailscale.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/tailscale/#connect).

### How do I connect Tailscale to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Tailscale by UsefulAPI** and the URL `https://tailscale.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Tailscale API access token**. Then install **Tailscale by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Tailscale MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Tailscale API access token**. See [Before you connect](https://usefulapi.io/tailscale/#setup) for where to find it.

### Do I put my Tailscale key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Tailscale API access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Tailscale credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Tailscale API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Tailscale.

### Can the AI change my Tailscale data?

Yes, if you approve it. 9 of the 23 Tailscale tools can create or change data. The other 14 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`tailscale_usage_status` is free). They do not change the limits of the Tailscale API, which still apply. Each subscription covers this Tailscale server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `tailscale_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `tailscale_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `tailscale_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Tailscale tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `tailscale_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Tailscale MCP server page](https://usefulapi.io/tailscale/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
