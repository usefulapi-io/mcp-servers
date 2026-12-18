# Concord MCP server

> Read agreements, versions, folders and approvals; update metadata and move agreements in Concord. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Concord).

- Server URL: https://concord.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/concord/

## Connect Concord to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Concord by UsefulAPI, URL https://concord.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Concord%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fconcord.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http concord https://concord.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install concord@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Concord by UsefulAPI' https://concord.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add concord --url https://concord.usefulapi.io/mcp`, then `codex mcp login concord`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Concord by UsefulAPI, URL https://concord.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Concord by UsefulAPI, URL https://concord.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://concord.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Concord API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Concord under **Automations → Integrations → Concord API**. Your key is used only to call the Concord API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which agreements are waiting for signature, and who has not signed yet?
- Show me the agreements that end in the next 30 days.
- List the folders and how many documents each one holds.
- What changed between version 2 and version 3 of the supplier agreement?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Concord server only.

## Tools (34)

### Read only (28)

- `concord_get_current_user`: Get current user. Return the Concord user behind the API key: id, name, email, timezone and current organization id. Use it to check the key.
- `concord_list_organizations`: List organizations. List the organizations this user belongs to, with their ids. Call it first to get the organizationId for other tools.
- `concord_get_organization`: Get organization. Return one organization: name, region (EU, US or AU), subscription level, sign-in and branding settings.
- `concord_get_subscription`: Get subscription. Return the organization's subscription: plan, status, feature level and seats.
- `concord_list_agreements`: List agreements. List agreements in an organization, with filters for status, tags, parties, dates and search text. Returns items plus paging totals.
- `concord_count_agreements`: Count agreements. Count agreements by status (draft, negotiation, signing, contract, trashed, inbox and others). Read-only: it only counts.
- `concord_get_agreement`: Get agreement. Return one agreement: its uid, folder, metadata (title, status, tags, source), permission and creator.
- `concord_get_agreement_metadata`: Get agreement metadata. Return an agreement's metadata: title, description, status, tags, read and bookmark flags, and signed negotiation details. Concord API: GET .../agreements/{agreementUid}/metadata.
- `concord_get_agreement_summary`: Get agreement summary. Return an agreement's summary: description, lifecycle and signature dates, end clauses, clauses, links, document type and category. Concord API: GET .../agreements/{agreementUid}/summary.
- `concord_list_agreement_versions`: List agreement versions. List every version of an agreement with its number, date, type (HTML, PDF, WORD\_MODE, WORD\_LIVE\_EDITING, SIGNED) and author. Concord API: GET .../agreements/{agreementUid}/versions.
- `concord_get_agreement_version_diff`: Get version diff. Return the text difference between two agreement versions. Concord API: GET .../agreements/{agreementUid}/versions/diff?from&to.
- `concord_get_last_version`: Get latest version. Return the latest version of an agreement: its content, fields, PDF and signature fields, track changes and comments. Can be large. Concord API: GET .../agreements/{agreementUid}/versions/last.
- `concord_list_last_version_fields`: List latest version fields. List the fillable fields of the latest agreement version and their values. Concord API: GET .../agreements/{agreementUid}/versions/last/fields.
- `concord_list_agreement_members`: List agreement members. List the users, invitations and delayed invitations on an agreement, with their permissions. Concord API: GET .../agreements/{agreementUid}/members.
- `concord_get_agreement_signature`: Get signature settings. Return an agreement's signature settings: signing order, auto request, provider, and signature slots. Concord API: GET .../agreements/{agreementUid}/signature.
- `concord_get_agreement_approval`: Get agreement approval. Return the approval workflow on an agreement: approval template, rules and status (PENDING, APPROVED, REFUSED). Concord API: GET .../agreements/{agreementUid}/approval.
- `concord_list_agreement_comments`: List agreement comments. List the comments on an agreement with their text, author, version and resolved state. Concord API: GET .../agreements/{agreementUid}/comments.
- `concord_list_agreement_attachments`: List agreement attachments. List the files attached to an agreement (metadata only, no file content). Concord API: GET .../agreements/{agreementUid}/attachments.
- `concord_list_agreement_activities`: List agreement activities. List the activity feed of an agreement: AUDIT (who did what and when) or CHAT (discussion messages). Concord API: GET .../agreements/{agreementUid}/activities?type.
- `concord_list_folders`: List folders. List the folder tree of an organization with folder ids, names, parents and document counts.
- `concord_list_folder_agreements`: List agreements in folder. List the agreements inside one folder, with status, search and paging filters.
- `concord_list_members`: List organization members. List the members of an organization (and optionally pending invitations) with roles and status. Personal contact data is returned as the API gives it.
- `concord_list_user_groups`: List user groups. List the user groups of an organization with their members.
- `concord_list_tags`: List tags. List the tags of an organization, used to filter agreements.
- `concord_list_clauses`: List clauses. List the organization's clause library (standard clause texts).
- `concord_list_reports`: List reports. List the saved reports of an organization.
- `concord_list_organization_events`: List organization events. List the organization's audit events between two timestamps. Both bounds are required.
- `concord_list_automated_templates`: List automated templates. List the automated agreement templates of an organization (templates that fill fields from Salesforce or Excel).

### Changes data (2)

- `concord_update_agreement_metadata`: Update agreement metadata. Change an agreement's title, description, tags, read or bookmark flags, or inbox state. Only the fields you pass change. Does not send, sign or trash the agreement. Concord API: PATCH .../agreements/{agreementUid}/metadata.
- `concord_move_agreement_to_folder`: Move agreement to folder. Move one agreement into a folder. Only its folder changes; its content and signatures do not. Concord API: PUT .../agreements/{agreementUid}/folder.

### Your UsefulAPI plan (4)

- `concord_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `concord_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Concord tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `concord_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Concord (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `concord_cancel_subscription`: Cancel the paid plan. Cancel every paid Concord subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run concord\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Concord in Claude or ChatGPT?

Find agreements that wait for signature. Check the members and approval of an agreement. Compare two versions of an agreement. Read the latest version and its fields. Browse folders and the agreements in them. Move an agreement into another folder. See [what you can do](https://usefulapi.io/concord/#uses) for the details.

### Is this an official Concord product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Concord. The server calls the Concord API with your own Concord access, so it sees only the data that your account can see.

### How do I connect Concord to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Concord by UsefulAPI** and the URL `https://concord.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Concord API key**. Then turn on **Concord by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http concord https://concord.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/concord/#connect).

### How do I connect Concord to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Concord by UsefulAPI** and the URL `https://concord.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Concord API key**. Then install **Concord by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Concord MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Concord API key**. See [Before you connect](https://usefulapi.io/concord/#setup) for where to find it.

### Do I put my Concord key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Concord API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Concord credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Concord API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Concord.

### Can the AI change my Concord data?

Yes, if you approve it. 2 of the 30 Concord tools can create or change data. The other 28 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`concord_usage_status` is free). They do not change the limits of the Concord API, which still apply. Each subscription covers this Concord server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `concord_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `concord_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `concord_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Concord tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `concord_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Concord MCP server page](https://usefulapi.io/concord/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
