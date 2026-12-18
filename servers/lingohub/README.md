# LingoHub MCP server

> Localization projects, resources, exports and repository pushes. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by LingoHub).

- Server URL: https://lingohub.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/lingohub/

## Connect LingoHub to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name LingoHub by UsefulAPI, URL https://lingohub.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=LingoHub%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Flingohub.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http lingohub https://lingohub.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install lingohub@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'LingoHub by UsefulAPI' https://lingohub.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add lingohub --url https://lingohub.usefulapi.io/mcp`, then `codex mcp login lingohub`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name LingoHub by UsefulAPI, URL https://lingohub.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name LingoHub by UsefulAPI, URL https://lingohub.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://lingohub.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Lingohub API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Lingohub → workspace menu → **Administration → API keys** → Create a new API key (workspace owners and admins only), then copy it right away: it is shown only once. Give it only the permissions you want an AI to have (View only is enough for reading). Use a dedicated key for this UsefulAPI connection. Requested project text, resource files and context-image metadata pass to your chosen AI client and its LLM provider; connect only content you are authorized to share. When requested, tools create projects or exports, upload or delete resources/context images, and push changes to a configured repository. Revoke or disable this key in LingoHub to stop vendor access. Billing is per key; rotating it starts a new usage and billing identity.

## Example requests

- Show the localization projects my LingoHub key can access.
- Which locales still need translations in this project?
- List the resource files in this localization project.
- Request an export of the current translations.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per API key, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per API key, 100,000 tool calls / month
- Max: $95/mo · $950/yr per API key, 1,000,000 tool calls / month

Each paid plan covers this LingoHub server only.

## Tools (18)

### Read only (8)

- `lingohub_list_projects`: List projects. List every Lingohub project this API key can see (owned and shared, across workspaces). Each entry has the title, its links and the workspace\_url + project\_url slugs that every other tool needs.
- `lingohub_get_project`: Get project. One project: title, description, owner email, configured locales (project\_locales), timestamps and links.
- `lingohub_get_project_status`: Get project file status. Translation status of one project: each resource file with per-locale segment counts (NOT\_TRANSLATED, DRAFT, TRANSLATED, APPROVED, ...), failing quality checks, the export formats it supports and whether a Git repository is connected and can be pushed to. GET .../projects/{project\_url}/status.
- `lingohub_get_workspace_status`: Get workspace translation status. Translation progress of every project in one workspace: title, app URL, total segment count and per-locale counts by status (NOT\_TRANSLATED, DRAFT, TRANSLATED, PREFILLED, APPROVED).
- `lingohub_list_resources`: List resource files. List a project's resource files: name, locale and links (including a download link). GET .../projects/{project\_url}/resources.
- `lingohub_download_resource`: Download resource file. Download one resource file as text, in one language. file\_name is the file name as list\_resources shows it (the folder goes in `path`). Long files are cut at 40000 characters (truncated: true); use request\_export for a full copy. GET .../projects/{project\_url}/resources/{file\_name}.
- `lingohub_get_export`: Get export status. Status of an export started with request\_export: overall and per-file status (NEW, SCHEDULED, PROCESSING, SUCCESS, SKIPPED, ERROR), error details and, when done, the pre-signed download URL of the ZIP. GET .../projects/{project\_url}/exports/{export\_id}.
- `lingohub_list_context_images`: List context images. List the context images (screenshots that show translators where a text is used) of a project, with connected-segment counts and processing status. Paginated; page is zero-based. GET .../projects/{project\_url}/contextImages.

### Changes data (6)

- `lingohub_create_project`: Create project. WRITE: create a new localization project in a workspace (needs settings-management permission on the key). Returns the new project with its links. It adds a project and changes nothing existing; repeating the call can create a second project.
- `lingohub_upload_resource_file`: Upload resource file. WRITE: upload one text resource file (JSON, properties, XLIFF, PO, ...) into a project. The language comes from the file name or from `language`. The import flags decide whether existing segments are changed or deactivated: with updating or deactivation on, translations already in Lingohub can be overwritten or switched off, so state the flags you want. Never retried. POST .../projects/{project\_url}/resources.
- `lingohub_delete_resource`: Delete resource file. WRITE, DESTRUCTIVE: delete a resource container: the source-language file AND all its target-language files with their translations. file\_name and path must address the source-language file. This cannot be undone through the API. Never retried. DELETE .../projects/{project\_url}/resources/{file\_name}.
- `lingohub_request_export`: Request export. Start an asynchronous export of a project's resource files as a ZIP. It creates an export job and changes no project data. Returns the export id; poll get\_export until its status is SUCCESS to get the download URL. Without filters it exports every file and language. POST .../projects/{project\_url}/exports.
- `lingohub_delete_context_image`: Delete context image. WRITE, DESTRUCTIVE: delete one context image and its connections to text segments. Never retried. DELETE .../projects/{project\_url}/contextImages/{image\_id}.
- `lingohub_push_to_repository`: Push translations to repository. WRITE: push the project's resource files to its linked Git repository (GitHub, GitLab, Bitbucket or Azure DevOps; the connection must already exist). Depending on push\_type this commits to a branch or opens a pull request, so it changes the user's repository. Never retried. POST .../projects/{project\_url}/push.

### Your UsefulAPI plan (4)

- `lingohub_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `lingohub_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Lingohub tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `lingohub_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Lingohub (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `lingohub_cancel_subscription`: Cancel the paid plan. Cancel every paid Lingohub subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run lingohub\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with LingoHub in Claude or ChatGPT?

Review translation progress. Inspect localization resources. Export current translations. Upload a reviewed resource file. See [what you can do](https://usefulapi.io/lingohub/#uses) for the details.

### Is this an official LingoHub product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by LingoHub. The server calls the LingoHub API with your own LingoHub access, so it sees only the data that your account can see.

### How do I connect LingoHub to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **LingoHub by UsefulAPI** and the URL `https://lingohub.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Lingohub API key**. Then turn on **LingoHub by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http lingohub https://lingohub.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/lingohub/#connect).

### How do I connect LingoHub to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **LingoHub by UsefulAPI** and the URL `https://lingohub.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Lingohub API key**. Then install **LingoHub by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted LingoHub MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Lingohub API key**. See [Before you connect](https://usefulapi.io/lingohub/#setup) for where to find it.

### Do I put my LingoHub key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Lingohub API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my LingoHub credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the LingoHub API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in LingoHub.

### Can the AI change my LingoHub data?

Yes, if you approve it. 6 of the 14 LingoHub tools can create or change data. The other 8 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`lingohub_usage_status` is free). They do not change the limits of the LingoHub API, which still apply. Each subscription covers this LingoHub server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `lingohub_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `lingohub_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `lingohub_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a LingoHub tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `lingohub_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [LingoHub MCP server page](https://usefulapi.io/lingohub/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
