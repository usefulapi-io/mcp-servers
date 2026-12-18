# Addigy MCP server

> List Mac devices, policies and alerts, and assign devices or acknowledge alerts in Addigy. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Addigy).

- Server URL: https://addigy.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/addigy/

## Connect Addigy to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Addigy by UsefulAPI, URL https://addigy.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Addigy%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Faddigy.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http addigy https://addigy.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install addigy@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Addigy by UsefulAPI' https://addigy.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add addigy --url https://addigy.usefulapi.io/mcp`, then `codex mcp login addigy`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Addigy by UsefulAPI, URL https://addigy.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Addigy by UsefulAPI, URL https://addigy.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://addigy.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Addigy API v2 key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Addigy → **Account → Integrations → API & Webhooks** (V2 tab, New API Token). Give the key only the permissions you need: it can never do more than they allow. The key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which Macs in our fleet have FileVault turned off?
- Show the unattended alerts from the last day and acknowledge the ones about disk space.
- Which devices are assigned to the Standard Mac policy?
- List the compliance benchmark results for these three laptops.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Addigy server only.

## Tools (22)

### Read only (14)

- `addigy_whoami`: Show the API key's organization. Return the name of the calling API key and the organization\_id that owns it. Use it first to confirm the connection.
- `addigy_get_permissions`: List the API key's permissions. List the permissions granted to the calling API key. Check it before a tool call that fails with HTTP 403.
- `addigy_list_available_facts`: List device facts. List the device facts available for filters and sorting, such as `device_model_name`, `filevault_enabled` or custom facts. Use the identifiers in addigy\_search\_devices.
- `addigy_search_devices`: Search devices. Find devices by fact filters, policy or free text, and return their facts. Filters combine with AND. Example: filevault\_enabled = false.
- `addigy_get_device_policies`: List a device's policies. List the policies assigned to one device.
- `addigy_get_device_tickets`: List a device's tickets. List the support tickets linked to one device.
- `addigy_get_device_compliance`: Check devices against compliance. Return whether each listed device passes its compliance benchmarks, with the result per benchmark.
- `addigy_list_policies`: List policies. List policies, including the policies of child organizations. Omit `policies` to get every policy.
- `addigy_list_alerts`: List received alerts. List monitoring alerts by status. Use `Unattended` for alerts that need action.
- `addigy_list_system_events`: List system events. List system events (audit log) in a time range, with optional text searches. Pass `search_after` from the last result to get the next page.
- `addigy_list_scripts`: List saved scripts. List the saved scripts in the organization's script library. Reading a script does not run it.
- `addigy_list_benchmarks`: List compliance benchmarks. List the compliance benchmarks the organization can see, including pre-built ones.
- `addigy_list_org_users`: List organization users. List the Addigy console users of the organization: email, name and role.
- `addigy_get_ticket_notes`: List notes on a ticket. List the notes on one ticket. Set `include_internal` to also return internal notes.

### Changes data (4)

- `addigy_assign_devices_to_policies`: Assign devices to policies. WRITE: add the listed devices to the listed policies. Re-running the same call does nothing new. Does not run commands on devices.
- `addigy_unassign_devices_from_policies`: Remove devices from policies. WRITE: remove the listed devices from the listed policies. This can stop the policy's settings and software on those devices.
- `addigy_update_alerts`: Acknowledge, mute or resolve alerts. WRITE: change the state of received alerts. `mute` needs `days_to_mute`. Resolved alerts cannot change again.
- `addigy_add_ticket_note`: Add a note to a ticket. WRITE: add a note to one ticket. Each call adds a new note; it is not idempotent.

### Your UsefulAPI plan (4)

- `addigy_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `addigy_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Addigy tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `addigy_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Addigy (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `addigy_cancel_subscription`: Cancel the paid plan. Cancel every paid Addigy subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run addigy\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Addigy in Claude or ChatGPT?

Find Macs that fail a security check. Triage unattended alerts. Review the policies and tickets of one device. Move devices between policies. Audit console activity. See [what you can do](https://usefulapi.io/addigy/#uses) for the details.

### Is this an official Addigy product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Addigy. The server calls the Addigy API with your own Addigy access, so it sees only the data that your account can see.

### How do I connect Addigy to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Addigy by UsefulAPI** and the URL `https://addigy.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Addigy API v2 key**. Then turn on **Addigy by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http addigy https://addigy.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/addigy/#connect).

### How do I connect Addigy to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Addigy by UsefulAPI** and the URL `https://addigy.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Addigy API v2 key**. Then install **Addigy by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Addigy MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Addigy API v2 key**. See [Before you connect](https://usefulapi.io/addigy/#setup) for where to find it.

### Do I put my Addigy key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Addigy API v2 key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Addigy credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Addigy API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Addigy.

### Can the AI change my Addigy data?

Yes, if you approve it. 4 of the 18 Addigy tools can create or change data. The other 14 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`addigy_usage_status` is free). They do not change the limits of the Addigy API, which still apply. Each subscription covers this Addigy server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `addigy_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `addigy_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `addigy_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Addigy tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `addigy_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Addigy MCP server page](https://usefulapi.io/addigy/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
