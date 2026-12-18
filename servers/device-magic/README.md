# Device Magic MCP server

> Read Device Magic forms, submissions, devices and groups; send and revoke dispatches. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Device Magic).

- Server URL: https://device-magic.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/device-magic/

## Connect Device Magic to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Device Magic by UsefulAPI, URL https://device-magic.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Device%20Magic%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fdevice-magic.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http device-magic https://device-magic.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install device-magic@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Device Magic by UsefulAPI' https://device-magic.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add device-magic --url https://device-magic.usefulapi.io/mcp`, then `codex mcp login device-magic`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Device Magic by UsefulAPI, URL https://device-magic.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Device Magic by UsefulAPI, URL https://device-magic.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://device-magic.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **API access token** and **Organization id**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find the token in Device Magic under **Account Settings → API Access** (resetting it creates a new one). The organization id is the number in your dashboard URL (app.devicemagic.com/organizations/**12345**/...). Dispatching needs the Enterprise plan. Your token is used only to call the Device Magic API on your behalf; it is never shown to anyone.

## Example requests

- List my forms and show the submissions of the Site Inspection form from last week.
- Which devices are waiting for approval?
- Show the outstanding dispatches for the whole team.
- Send the Safety Check form to Anna's tablet, prefilled with site 'Warehouse 3'.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Device Magic server only.

## Tools (21)

### Read only (14)

- `devicemagic_list_forms`: List forms. List the organization's forms: id, namespace (the form's unique id used for dispatching), version, description and group.
- `devicemagic_get_form`: Get form definition. One form's definition: title and its questions/pages with identifiers and types (the identifiers are the keys inside submissions and dispatch payloads). Optionally a specific version.
- `devicemagic_list_submissions`: List form submissions. Submitted data of one form, newest data as stored in the form's Device Magic Database destination (it must be active on that form). Each record has form info, metadata (device, user, submitted\_at, received\_at, submission\_id) and the answers. The reply says current\_page, total\_pages and total\_count. Filter by from\_date/to\_date (yyyy-mm-dd).
- `devicemagic_list_devices`: List devices. List the organization's devices (phones, tablets, web-form users): id, identifier, owner, description, group and whether approval is pending.
- `devicemagic_get_device`: Get device. One device: id, identifier, owner, description, pending\_approval, groups and custom attributes.
- `devicemagic_list_groups`: List groups. List the organization's groups (which devices see which forms), optionally narrowed by a name filter or by tags.
- `devicemagic_list_resources`: List resources. List the organization's resources (lookup tables and files used by forms): id, original filename, version, description.
- `devicemagic_describe_resource`: Describe resource. Metadata of one resource: status, version and, for spreadsheets, its tables and columns. The file content itself is not downloaded.
- `devicemagic_list_destinations`: List form destinations. List where one form's submissions are sent (e-mail, Dropbox, database, ...): id, active flag, format and transport types, timestamps.
- `devicemagic_get_destination`: Get form destination. One destination of a form. Credentials and tokens of the destination are never returned.
- `devicemagic_list_dispatches`: List outstanding dispatches. Outstanding dispatches (prefilled forms pushed to devices and not yet completed) of the whole organization: id, form name and namespace, device, scheduled time. Dispatch is an Enterprise-plan feature.
- `devicemagic_list_device_dispatches`: List a device's outstanding dispatches. Outstanding dispatches of one device.
- `devicemagic_get_dispatch`: Get dispatch with prefilled values. One dispatch of a device including the values it was prefilled with.
- `devicemagic_list_dispatch_recipients`: List dispatch recipients. Devices and web-forms users a dispatch can be sent to (first 100 by default; use items and page for more).

### Changes data (3)

- `devicemagic_send_dispatch`: Send a form to a device (dispatch). WRITE: pushes a form, optionally prefilled, to one device where its user will see it (like assigning a job). Not idempotent: calling it twice sends two dispatches. Needs the Enterprise plan. The form is named by its namespace (list\_forms); `payload` maps question identifiers (get\_form) to prefilled values (subforms = nested objects, repeat groups = arrays).
- `devicemagic_revoke_dispatch`: Revoke a dispatch. WRITE: withdraws one outstanding dispatch from a device (the form disappears from the device). It cannot be undone, but the dispatch can be sent again.
- `devicemagic_approve_device`: Approve a pending device. WRITE: approves a device that is waiting for approval (pending\_approval is true) so it can receive forms. Approving an approved device has no effect.

### Your UsefulAPI plan (4)

- `devicemagic_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `devicemagic_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Device Magic tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `devicemagic_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Device Magic (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `devicemagic_cancel_subscription`: Cancel the paid plan. Cancel every paid Device Magic subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run devicemagic\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Device Magic in Claude or ChatGPT?

Read the submissions of a form. Find devices waiting for approval. Check outstanding dispatches. Review groups, resources and form destinations. Send or revoke prefilled forms, or approve devices. See [what you can do](https://usefulapi.io/device-magic/#uses) for the details.

### Is this an official Device Magic product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Device Magic. The server calls the Device Magic API with your own Device Magic access, so it sees only the data that your account can see.

### How do I connect Device Magic to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Device Magic by UsefulAPI** and the URL `https://device-magic.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **API access token** and **Organization id**. Then turn on **Device Magic by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http device-magic https://device-magic.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/device-magic/#connect).

### How do I connect Device Magic to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Device Magic by UsefulAPI** and the URL `https://device-magic.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **API access token** and **Organization id**. Then install **Device Magic by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Device Magic MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **API access token** and **Organization id**. See [Before you connect](https://usefulapi.io/device-magic/#setup) for where to find them.

### Do I put my Device Magic key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **API access token** and **Organization id**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Device Magic credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Device Magic API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Device Magic.

### Can the AI change my Device Magic data?

Yes, if you approve it. 3 of the 17 Device Magic tools can create or change data. The other 14 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`devicemagic_usage_status` is free). They do not change the limits of the Device Magic API, which still apply. Each subscription covers this Device Magic server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `devicemagic_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `devicemagic_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `devicemagic_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Device Magic tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `devicemagic_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Device Magic MCP server page](https://usefulapi.io/device-magic/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
