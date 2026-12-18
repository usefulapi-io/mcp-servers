# Accredible MCP server

> Read Accredible credentials, groups, designs, analytics, skills; issue one credential as a draft. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Accredible).

- Server URL: https://accredible.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/accredible/

## Connect Accredible to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Accredible by UsefulAPI, URL https://accredible.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Accredible%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Faccredible.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http accredible https://accredible.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install accredible@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Accredible by UsefulAPI' https://accredible.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add accredible --url https://accredible.usefulapi.io/mcp`, then `codex mcp login accredible`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Accredible by UsefulAPI, URL https://accredible.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Accredible by UsefulAPI, URL https://accredible.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://accredible.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Accredible API key** and **Environment**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create or copy a key in the Accredible Dashboard ([dashboard.accredible.com](https://dashboard.accredible.com), API keys). An account-wide key sees every department; a department key only its own. Choose the environment your key belongs to: US and EU production accounts use different hosts, and sandbox accounts (Connect and Growth plans) use their own keys. Your key is used only to call the Accredible API on your behalf; it is never shown to anyone.

## Example requests

- How many badges and certificates did we issue this month?
- Search the credentials issued to a recipient email address I provide.
- Which course groups do we have set up for issuing certificates?
- Show the course groups available for a draft safety certificate.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per account, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per account, 100,000 tool calls / month
- Max: $95/mo · $950/yr per account, 1,000,000 tool calls / month

Each paid plan covers this Accredible server only.

## Tools (23)

### Read only (18)

- `accredible_get_issuer`: Get the issuer (account). The Accredible issuer (organization) behind the API key: id, name, e-mail, remaining credential credits (certificate\_left), language and URL. Good first call.
- `accredible_search_credentials`: Search credentials. Search issued credentials (badges and certificates) with filters that combine with AND, newest first by default. Returns id, uuid, encoded\_id, recipient name/e-mail, group, issued\_on, expired\_on, published state (approve), whether the recipient opened or engaged, and meta. Paging: size + offset (first 10 000 results) OR cursor: when the reply has next\_cursor pass it as cursor for the next page (cursor and offset cannot be combined). POST /v2/credentials/search (a read-only search).
- `accredible_get_credential`: Get a credential. One credential in full: recipient, group, issue and expiry dates, published state, public URL, evidence items, references, custom attributes and skills. The id is the numeric credential id or the custom id your organization set.
- `accredible_get_credential_analytics`: Get a credential's analytics events. The analytics events of one credential (recipient views, shares, privacy changes, verification and so on) with timestamps. Read-only despite being a POST.
- `accredible_list_analytics`: List credential analytics events. Account-wide credential analytics events (views, shares, downloads and similar), optionally for a date range, group or department. Paged (default 100 per page).
- `accredible_search_groups`: Search groups. Search groups (an achievement such as a course or qualification that credentials belong to). Filters combine with AND; name and course\_name match partially. Returns id, name, course name and description, design ids, language and dates. Paged: pass meta.next\_page as page. POST /v1/issuer/groups/search (a read-only search).
- `accredible_get_group`: Get a group. One group in full: name, course name and description, learning outcomes, design ids, language, skills and dates.
- `accredible_search_designs`: Search designs. List badge and certificate designs, optionally by kind or meta\_data. POST /v1/designs/search (a read-only search).
- `accredible_get_design`: Get a design. One badge or certificate design with its settings.
- `accredible_search_departments`: Search departments. List departments (independent organization units with their own designs, groups and branding). An account-wide key sees all, a department key only its own. Paged: pass meta.next\_page as page. POST /v1/departments/search (a read-only search).
- `accredible_get_department`: Get a department. One department: name, description, URL, branding and meta\_data.
- `accredible_search_collections`: Search collections. List collections (sets of groups shown together). Filters: ids, name (substring), public. Paged: pass meta.next\_page as page. POST /v1/collections/search (a read-only search).
- `accredible_search_attribute_keys`: Search custom attribute keys. List the custom attribute keys (placeholders such as a grade or date that credential designs and e-mails merge in); useful to know which custom\_attributes a credential can carry. Paged: pass meta.next\_page as page. POST /v1/attribute\_keys/search (a read-only search).
- `accredible_list_skill_frameworks`: List skill frameworks. The skills frameworks (O\*NET, ESCO, NACE or your own) enabled for a department, each with its published versions. Needs a plan that includes skills frameworks (otherwise HTTP 403 plan\_not\_entitled). Paged, max 10 per page.
- `accredible_search_skills`: Search skills in a framework version. Search the skills of one published skills-framework version by name or the publisher's identifier (partial, case-insensitive, at least 2 characters). Paged, max 50 per page.
- `accredible_list_data_exports`: List data exports. Data exports of the departments the key can access: department, status (scheduled, processing, completed, errored) and download links of completed files. Exports are created in the Accredible Dashboard.
- `accredible_get_data_export`: Get a data export. One data export: department, status and, once completed, the download links of its files.
- `accredible_get_team_member`: Get a team member. One team member of the account: name, e-mail and permissions per department. Which members are visible depends on the key (an account-wide key sees all, a department key its own department).

### Changes data (1)

- `accredible_issue_credential`: Issue a credential to ONE recipient. WRITE: creates ONE credential (badge or certificate) for ONE recipient in an existing group. By default it is created UNPUBLISHED (a draft: no e-mail is sent and no credit is used); publish it later in the Accredible Dashboard. With publish=true the credential is published immediately: Accredible then SENDS AN E-MAIL to the recipient (as configured in the group's e-mail settings) and uses one credential credit of the account; an account without credits keeps it unpublished. A sandbox-mode setting in the Dashboard overrides publish. Not idempotent: calling twice creates two credentials (set credential\_id to your own unique id to be able to find it again). No evidence, references, bulk issuing, edits or deletes.

### Your UsefulAPI plan (4)

- `accredible_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `accredible_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Accredible tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `accredible_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Accredible (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `accredible_cancel_subscription`: Cancel the paid plan. Cancel every paid Accredible subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run accredible\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Accredible in Claude or ChatGPT?

Search credentials issued to a recipient. Check views and shares of credentials. List the groups and designs for issuing. Check remaining credits and the issuer account. Prepare a draft credential for one recipient. See [what you can do](https://usefulapi.io/accredible/#uses) for the details.

### Is this an official Accredible product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Accredible. The server calls the Accredible API with your own Accredible access, so it sees only the data that your account can see.

### How do I connect Accredible to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Accredible by UsefulAPI** and the URL `https://accredible.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Accredible API key** and **Environment**. Then turn on **Accredible by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http accredible https://accredible.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/accredible/#connect).

### How do I connect Accredible to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Accredible by UsefulAPI** and the URL `https://accredible.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Accredible API key** and **Environment**. Then install **Accredible by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Accredible MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Accredible API key** and **Environment**. See [Before you connect](https://usefulapi.io/accredible/#setup) for where to find them.

### Do I put my Accredible key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Accredible API key** and **Environment**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Accredible credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Accredible API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Accredible.

### Can the AI change my Accredible data?

Yes, if you approve it. 1 of the 19 Accredible tools can create or change data. The other 18 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`accredible_usage_status` is free). They do not change the limits of the Accredible API, which still apply. Each subscription covers this Accredible server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `accredible_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `accredible_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `accredible_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Accredible tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `accredible_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Accredible MCP server page](https://usefulapi.io/accredible/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
