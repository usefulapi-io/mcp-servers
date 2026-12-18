# Spruce Health MCP server

> Read Spruce Health contacts, conversations, messages, phone lines and team members (read-only). A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Spruce Health).

- Server URL: https://spruce-health.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/spruce-health/

## Connect Spruce Health to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Spruce Health by UsefulAPI, URL https://spruce-health.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Spruce%20Health%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fspruce-health.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http spruce-health https://spruce-health.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install spruce-health@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Spruce Health by UsefulAPI' https://spruce-health.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add spruce-health --url https://spruce-health.usefulapi.io/mcp`, then `codex mcp login spruce-health`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Spruce Health by UsefulAPI, URL https://spruce-health.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Spruce Health by UsefulAPI, URL https://spruce-health.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://spruce-health.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Spruce API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

An organization admin creates the token in the Spruce web app → **Settings → API Access**. API access needs the Communicator plan and must first be enabled by Spruce Support. Your token is used only to call the Spruce API on your behalf; it is never shown to anyone.

## Example requests

- Which conversations are open and who are they assigned to?
- Find the contact record for patient Jane Smith.
- Show the latest messages in Jane Smith's conversation.
- Which phone lines and teammates are set up in our organization?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per organization, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per organization, 100,000 tool calls / month
- Max: $95/mo · $950/yr per organization, 1,000,000 tool calls / month

Each paid plan covers this Spruce Health server only.

## Tools (28)

### Read only (24)

- `sprucehealth_get_organization`: Get the organization. Your Spruce organization (id and name). The id is the owner/member id used by other objects. Good first call.
- `sprucehealth_list_members`: List organization members. All members of the organization: teammates (name, email, admin, suspended), teams and the organization itself. Paged with hasMore/paginationToken; totalCount included.
- `sprucehealth_get_member`: Get an organization member. One organization member (teammate, team or the organization) by id.
- `sprucehealth_list_team_members`: List a team's members. The members of one team (team ids come from sprucehealth\_list\_members, type 'team'). Paged.
- `sprucehealth_list_contacts`: List contacts. Contacts of the organization (patients, professionals, clinics): name, date of birth, phones, emails, tags, custom fields, integration links. Paged with hasMore/paginationToken; totalCount included. Use sprucehealth\_search\_contacts to find someone.
- `sprucehealth_search_contacts`: Search contacts. Find contacts by free text and/or filters (category, tags, name, phone, email, invite state, created time). Filters combine with AND; values inside one filter match ANY (tags can use all/none). Paged; totalCount with totalCountRelation (eq = exact, gte = lower bound). A read: POST /contacts/search changes nothing.
- `sprucehealth_get_contact`: Get a contact. One contact by Spruce contact id (entity\_…): demographics, phones, emails, tags, custom and organization fields, integration links.
- `sprucehealth_list_contact_conversations`: List a contact's conversations. The conversations (secure, SMS/phone, email, fax…) associated with one contact.
- `sprucehealth_list_contact_integration_links`: List a contact's integration links. Links between a contact and external systems (Elation, Hint, athena, custom): type, external id, url.
- `sprucehealth_list_contact_tags`: List contact tags. All contact tags of the organization. Paged with hasMore/paginationToken; totalCount included.
- `sprucehealth_list_contact_fields`: List organization contact fields. The organization-wide contact fields shown on every contact. Paged; totalCount included.
- `sprucehealth_list_conversations`: List conversations. Conversations of the organization (title, type, tags, archived, assignee, participants, last message time), ordered by creation or last message. With start\_from, only conversations whose ordering time is at or after it (useful for 'what changed since…'). Eventually consistent. Paged; give start\_from OR pagination\_token, not both.
- `sprucehealth_get_conversation`: Get a conversation. One conversation by id (t\_…).
- `sprucehealth_list_conversation_items`: List conversation messages. The items (messages, internal notes, calls, voicemails, faxes, attachments with short-lived signed URLs) in one conversation. Order newest\_first (default) or oldest\_first; start\_from = only items created after that time. Paged with hasMore/paginationToken; totalCount is a best-effort count.
- `sprucehealth_get_conversation_item`: Get a conversation message. One conversation item (message, note, call, voicemail…) by id (ti\_…).
- `sprucehealth_list_read_receipts`: List a message's read receipts. Who has read one conversation item and when they first read it (oldest first).
- `sprucehealth_get_transcription`: Get a call or voicemail transcription. The full transcription text and its summary (if any) for a transcription id (the transcriptionId on a call/voicemail attachment). Status pending/completed/failed/noSpeech.
- `sprucehealth_list_conversation_tags`: List conversation tags. All conversation tags of the organization. Paged; totalCount included.
- `sprucehealth_list_conversation_scheduled_messages`: List a conversation's scheduled messages. Messages scheduled to be sent later in one conversation (read only; nothing is sent or cancelled).
- `sprucehealth_list_scheduled_messages`: List scheduled messages. All messages scheduled to be sent from the organization (read only). Paged with hasMore/paginationToken; totalCount included.
- `sprucehealth_list_saved_messages`: List saved messages. Saved message templates (private and organization-wide): title, text, internal/shared flags. Paged with hasMore/paginationToken.
- `sprucehealth_list_internal_endpoints`: List internal endpoints. The organization's own channels: Spruce phone and fax numbers, email addresses and Spruce Links, with their owner and members.
- `sprucehealth_list_phone_lines`: List phone lines. All phone lines of the organization (id, name); totalCount included.
- `sprucehealth_get_phone_line`: Get a phone line. One phone line by id (pd\_…).

### Your UsefulAPI plan (4)

- `sprucehealth_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `sprucehealth_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Spruce Health tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `sprucehealth_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Spruce Health (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `sprucehealth_cancel_subscription`: Cancel the paid plan. Cancel every paid Spruce Health subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run sprucehealth\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Spruce Health in Claude or ChatGPT?

List the staff and teams of the organization. Review phone lines and channels. Check the saved message templates. Review the tags and contact fields in use. Confirm which organization is connected. See [what you can do](https://usefulapi.io/spruce-health/#uses) for the details.

### Is this an official Spruce Health product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Spruce Health. The server calls the Spruce Health API with your own Spruce Health access, so it sees only the data that your account can see.

### Can I use this server with patient data (PHI)?

No. Do not use this server with protected health information (PHI). We do not sign HIPAA Business Associate Agreements (BAAs). See [Terms, Health data](https://usefulapi.io/terms/#5-acceptable-use).

### How do I connect Spruce Health to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Spruce Health by UsefulAPI** and the URL `https://spruce-health.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Spruce API token**. Then turn on **Spruce Health by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http spruce-health https://spruce-health.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/spruce-health/#connect).

### How do I connect Spruce Health to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Spruce Health by UsefulAPI** and the URL `https://spruce-health.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Spruce API token**. Then install **Spruce Health by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Spruce Health MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Spruce API token**. See [Before you connect](https://usefulapi.io/spruce-health/#setup) for where to find it.

### Do I put my Spruce Health key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Spruce API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Spruce Health credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Spruce Health API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Spruce Health.

### Can the AI change my Spruce Health data?

All 24 Spruce Health tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`sprucehealth_usage_status` is free). They do not change the limits of the Spruce Health API, which still apply. Each subscription covers this Spruce Health server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `sprucehealth_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `sprucehealth_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `sprucehealth_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Spruce Health tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `sprucehealth_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Spruce Health MCP server page](https://usefulapi.io/spruce-health/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
