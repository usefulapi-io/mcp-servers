# respond.io MCP server

> Read contacts, messages and channels; update contacts, tags and conversations in respond.io. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by respond.io).

- Server URL: https://respond-io.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/respond-io/

## Connect respond.io to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name respond.io by UsefulAPI, URL https://respond-io.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=respond.io%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Frespond-io.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http respond-io https://respond-io.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install respond-io@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'respond.io by UsefulAPI' https://respond-io.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add respond-io --url https://respond-io.usefulapi.io/mcp`, then `codex mcp login respond-io`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name respond.io by UsefulAPI, URL https://respond-io.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name respond.io by UsefulAPI, URL https://respond-io.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://respond-io.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **respond.io Developer API access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in respond.io → **Workspace Settings → Integrations → Developer API → Add Access Token**. The Developer API needs a Growth plan or above. Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Find the contact with the phone number +60121233112 and show their last five messages.
- Which conversations are assigned to Ana and still open?
- Add the tag vip to every contact whose lifecycle stage is Customer.
- List the message templates on our WhatsApp channel.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this respond.io server only.

## Tools (26)

### Read only (12)

- `respondio_get_contact`: Get a contact. Get one contact by id, email or phone: name, identifiers, tags, lifecycle stage, custom fields and conversation status.
- `respondio_list_contacts`: List contacts. List contacts, optionally filtered. `filter` takes `$and` or `$or` lists of conditions {category: contactField|contactTag|lifecycle, field, operator, value}; operators include isEqualTo, hasAnyOf, exists, isTimestampAfter.
- `respondio_list_contact_channels`: List contact channels. List the channels (WhatsApp, Messenger, Instagram, email, ...) a contact is connected through, with last message times.
- `respondio_list_messages`: List messages. List the messages of one contact, newest first. Set include\_comments to also return internal comments.
- `respondio_get_message`: Get a message. Get one message of a contact by its message id (from respondio\_list\_messages).
- `respondio_list_users`: List users. List the workspace users (agents and admins) with role and team. Use the id or email as the assignee in respondio\_assign\_conversation.
- `respondio_get_user`: Get a user. Get one workspace user by id: name, email, role and team.
- `respondio_list_custom_fields`: List custom fields. List the workspace contact custom fields with their data type and allowed values.
- `respondio_get_custom_field`: Get a custom field. Get one contact custom field by id.
- `respondio_list_closing_notes`: List closing notes. List the closing-note categories agents pick when they close a conversation.
- `respondio_list_channels`: List channels. List the channels connected to the workspace (id, name, source). Use the id as channelId.
- `respondio_list_message_templates`: List message templates. List the approved message templates of one channel (e.g. WhatsApp templates) with their status and language.

### Changes data (10)

- `respondio_create_contact`: Create a contact. Create a new contact. The identifier in the path must not match an existing contact. Writes to the live workspace.
- `respondio_update_contact`: Update a contact. Update the given fields of an existing contact. Fields you leave out keep their values. Writes to the live workspace.
- `respondio_create_or_update_contact`: Create or update a contact. Create the contact if it does not exist, otherwise update it. Safe to repeat with the same body. Writes to the live workspace.
- `respondio_add_contact_tags`: Add contact tags. Add tags to a contact. Tags that already exist on the contact stay.
- `respondio_delete_contact_tags`: Remove contact tags. Remove the given tags from a contact. The contact keeps its other tags.
- `respondio_add_comment`: Add an internal comment. Add an internal comment to a contact. Customers do not see comments. Writes to the live workspace.
- `respondio_assign_conversation`: Assign or unassign a conversation. Assign the contact's conversation to a user (user id or email), or pass null to unassign it. Customers are not notified.
- `respondio_set_conversation_status`: Open or close a conversation. Set the conversation status of a contact to open or close. Closing can take a closing-note category and a summary.
- `respondio_update_lifecycle`: Update lifecycle stage. Set the lifecycle stage of a contact to a stage name. Pass null to remove the lifecycle stage. Writes to the live workspace.
- `respondio_create_custom_field`: Create a custom field. Create a contact custom field in the workspace. Give `allowed_values` only for the list type. Changes the live workspace schema.

### Your UsefulAPI plan (4)

- `respondio_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `respondio_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the respond.io tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `respondio_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for respond.io (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `respondio_cancel_subscription`: Cancel the paid plan. Cancel every paid respond.io subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run respondio\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with respond.io in Claude or ChatGPT?

Look up a contact and its recent messages. Filter contacts by tag, field or lifecycle. Review workspace users and closing notes. Check approved message templates. Tag contacts and set their lifecycle stage. Add an internal comment and assign a conversation. See [what you can do](https://usefulapi.io/respond-io/#uses) for the details.

### Is this an official respond.io product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by respond.io. The server calls the respond.io API with your own respond.io access, so it sees only the data that your account can see.

### How do I connect respond.io to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **respond.io by UsefulAPI** and the URL `https://respond-io.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **respond.io Developer API access token**. Then turn on **respond.io by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http respond-io https://respond-io.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/respond-io/#connect).

### How do I connect respond.io to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **respond.io by UsefulAPI** and the URL `https://respond-io.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **respond.io Developer API access token**. Then install **respond.io by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted respond.io MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **respond.io Developer API access token**. See [Before you connect](https://usefulapi.io/respond-io/#setup) for where to find it.

### Do I put my respond.io key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **respond.io Developer API access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my respond.io credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the respond.io API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in respond.io.

### Can the AI change my respond.io data?

Yes, if you approve it. 10 of the 22 respond.io tools can create or change data. The other 12 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`respondio_usage_status` is free). They do not change the limits of the respond.io API, which still apply. Each subscription covers this respond.io server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `respondio_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `respondio_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `respondio_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a respond.io tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `respondio_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [respond.io MCP server page](https://usefulapi.io/respond-io/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
