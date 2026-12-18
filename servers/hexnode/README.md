# Hexnode MCP server

> Read devices, users and policies; scan, lock, restart devices and install apps in Hexnode. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Hexnode).

- Server URL: https://hexnode.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/hexnode/

## Connect Hexnode to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Hexnode by UsefulAPI, URL https://hexnode.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Hexnode%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fhexnode.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http hexnode https://hexnode.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install hexnode@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Hexnode by UsefulAPI' https://hexnode.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add hexnode --url https://hexnode.usefulapi.io/mcp`, then `codex mcp login hexnode`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Hexnode by UsefulAPI, URL https://hexnode.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Hexnode by UsefulAPI, URL https://hexnode.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://hexnode.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Hexnode portal name** and **Hexnode API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In your Hexnode portal open **Admin → API**, turn on **Enable API Access** and copy the API key. The portal name is the part before **.hexnodemdm.com**. Your key is used only to call your own portal and is never shown to anyone. We do not ask for an admin password.

## Example requests

- Which of our devices have not reported in the last week?
- Show me the apps and policies on device 42.
- Lock the devices in device group 12 with the message 'Call IT'.
- Install app 15 on the tablets in group 4.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Hexnode server only.

## Tools (23)

### Read only (15)

- `hexnode_list_devices`: List devices. List enrolled devices with OS, model, enrollment status, last-reported time and compliance. Start here to find device ids.
- `hexnode_get_device`: Get a device. Get full details of one device: hardware, OS, network, owner, installed apps, applied policies and device groups.
- `hexnode_list_device_policies`: List a device's policies. List the policies applied to one device, with their versions.
- `hexnode_list_device_apps`: List a device's apps. List the apps installed on one device, with version, status and managed flag.
- `hexnode_list_device_locations`: List a device's locations. List the locations a device reported over time (newest first as the portal returns them). Only with location tracking enabled.
- `hexnode_get_action_status`: Get action status for a device. Show the status of actions sent to one device (for example a lock, a restart or an app install), to confirm that it ran.
- `hexnode_list_users`: List users. List users of the portal with their enrollment state and devices.
- `hexnode_get_user`: Get a user. Get one user's details, including contact fields and the user's groups.
- `hexnode_list_device_groups`: List device groups. List all device groups.
- `hexnode_get_device_group`: Get a device group. Get one device group with its member devices.
- `hexnode_list_policies`: List policies. List all policies of the portal (name, version, platforms).
- `hexnode_get_policy`: Get a policy. Get the full details of one policy, including its settings.
- `hexnode_list_apps`: List apps. List apps in the portal's app library (store, web or enterprise apps), filterable by platform.
- `hexnode_get_app`: Get an app. Get the details of one app in the portal's library, including its identifier and version.
- `hexnode_list_app_groups`: List app groups. List app groups (bundles of apps that are deployed together).

### Changes data (4)

- `hexnode_scan_device`: Scan devices. Ask devices to report their inventory now (a scan). Safe to repeat.
- `hexnode_install_application`: Install an app on devices. Install one or more apps from the portal's library on devices or device groups. Use hexnode\_list\_apps to find app ids.
- `hexnode_restart_device`: Restart devices. Restart devices now. This interrupts the user's work and unsaved data can be lost. Set confirm to true to run it.
- `hexnode_lock_device`: Lock devices. Lock devices now, with an optional message on the screen. iOS and Android users unlock with their device passcode. Intel Macs need a 6-digit system\_lock\_pin to unlock. Set confirm to true to run it.

### Your UsefulAPI plan (4)

- `hexnode_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `hexnode_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Hexnode tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `hexnode_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Hexnode (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `hexnode_cancel_subscription`: Cancel the paid plan. Cancel every paid Hexnode subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run hexnode\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Hexnode in Claude or ChatGPT?

Find devices that have not reported. Check the policies and apps on a device. Read where a device was over time. Review users and device groups. Lock or restart devices after confirming. Install an app on devices or groups. See [what you can do](https://usefulapi.io/hexnode/#uses) for the details.

### Is this an official Hexnode product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Hexnode. The server calls the Hexnode API with your own Hexnode access, so it sees only the data that your account can see.

### How do I connect Hexnode to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Hexnode by UsefulAPI** and the URL `https://hexnode.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Hexnode portal name** and **Hexnode API key**. Then turn on **Hexnode by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http hexnode https://hexnode.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/hexnode/#connect).

### How do I connect Hexnode to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Hexnode by UsefulAPI** and the URL `https://hexnode.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Hexnode portal name** and **Hexnode API key**. Then install **Hexnode by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Hexnode MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Hexnode portal name** and **Hexnode API key**. See [Before you connect](https://usefulapi.io/hexnode/#setup) for where to find them.

### Do I put my Hexnode key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Hexnode portal name** and **Hexnode API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Hexnode credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Hexnode API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Hexnode.

### Can the AI change my Hexnode data?

Yes, if you approve it. 4 of the 19 Hexnode tools can create or change data. The other 15 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`hexnode_usage_status` is free). They do not change the limits of the Hexnode API, which still apply. Each subscription covers this Hexnode server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `hexnode_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `hexnode_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `hexnode_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Hexnode tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `hexnode_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Hexnode MCP server page](https://usefulapi.io/hexnode/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
