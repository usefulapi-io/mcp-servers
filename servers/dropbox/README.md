# Dropbox MCP server

> Search and read files, list folders, and create, copy or move items in Dropbox. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Dropbox).

- Server URL: https://dropbox.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/dropbox/

## Connect Dropbox to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Dropbox by UsefulAPI, URL https://dropbox.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Dropbox%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fdropbox.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http dropbox https://dropbox.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install dropbox@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Dropbox by UsefulAPI' https://dropbox.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add dropbox --url https://dropbox.usefulapi.io/mcp`, then `codex mcp login dropbox`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Dropbox by UsefulAPI, URL https://dropbox.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Dropbox by UsefulAPI, URL https://dropbox.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://dropbox.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you sign in with your Dropbox account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

This server reads your files, folders, sharing links and account details, and can create folders and copy or move items when you ask it to. It never deletes files. You can revoke access any time in Dropbox → Settings → Connected apps.

## Example requests

- Which files did I change in the Client Projects folder this week?
- Find the latest version of the Q3 board deck and give me its details.
- How much of my Dropbox space am I using, and which folders are largest?
- Create a folder called 2027 Invoices under Finance and move last year's invoices into it.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Dropbox server only.

## Tools (17)

### Read only (10)

- `dropbox_get_account`: Get account. Show the signed-in Dropbox account: name, email, account type and team membership.
- `dropbox_get_space_usage`: Get space usage. Show how many bytes the account uses and its storage allocation.
- `dropbox_list_folder`: List folder. List the files and subfolders in one folder. Returns a cursor and has\_more; pass the cursor to dropbox\_list\_folder\_continue for the next page.
- `dropbox_list_folder_continue`: Continue listing folder. Fetch the next page of a folder listing, using the cursor from dropbox\_list\_folder.
- `dropbox_get_metadata`: Get file or folder metadata. Show one file's or folder's metadata: size, modified time, revision and sharing flags.
- `dropbox_search`: Search files. Search file and folder names, and file contents, under an optional folder. Returns up to max\_results matches.
- `dropbox_list_revisions`: List file revisions. List the saved versions of one file, newest first.
- `dropbox_get_temporary_link`: Get temporary download link. Create a short-lived direct download link (about 4 hours) for one file. Anyone with the link can read the file until it expires.
- `dropbox_download_text`: Read text file. Read the contents of one UTF-8 text file (up to 256 KB). Binary or larger files are refused. Dropbox API: POST content.dropboxapi.com/2/files/download.
- `dropbox_list_shared_links`: List shared links. List the share links the account created, optionally for one file or folder.

### Changes data (3)

- `dropbox_create_folder`: Create folder. Create one folder. Fails when the path already exists (it never overwrites).
- `dropbox_copy_item`: Copy file or folder. Copy one file or folder to a new path. Fails on a conflict (it never overwrites).
- `dropbox_move_item`: Move or rename file or folder. Move or rename one file or folder. Fails on a conflict (it never overwrites or deletes).

### Your UsefulAPI plan (4)

- `dropbox_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `dropbox_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Dropbox tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `dropbox_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Dropbox (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `dropbox_cancel_subscription`: Cancel the paid plan. Cancel every paid Dropbox subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run dropbox\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Dropbox in Claude or ChatGPT?

Find the latest version of a file. Browse a folder page by page. Read a text file or create a download link. Check storage use and existing share links. Organize files into new folders. See [what you can do](https://usefulapi.io/dropbox/#uses) for the details.

### Is this an official Dropbox product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Dropbox. The server calls the Dropbox API with your own Dropbox access, so it sees only the data that your account can see.

### How do I connect Dropbox to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Dropbox by UsefulAPI** and the URL `https://dropbox.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the **Dropbox** login page: sign in and approve the access. Then turn on **Dropbox by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http dropbox https://dropbox.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/dropbox/#connect).

### How do I connect Dropbox to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Dropbox by UsefulAPI** and the URL `https://dropbox.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the **Dropbox** login page: sign in and approve the access. Then install **Dropbox by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Dropbox MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

A Dropbox account. You sign in to Dropbox and approve the access. You do not need an API key.

### Do I add an Authorization header to the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you sign in with your Dropbox account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Dropbox credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Dropbox API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. You can revoke the access in Dropbox at any time.

### Can the AI change my Dropbox data?

Yes, if you approve it. 3 of the 13 Dropbox tools can create or change data. The other 10 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`dropbox_usage_status` is free). They do not change the limits of the Dropbox API, which still apply. Each subscription covers this Dropbox server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `dropbox_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `dropbox_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `dropbox_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Dropbox tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `dropbox_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Dropbox MCP server page](https://usefulapi.io/dropbox/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
