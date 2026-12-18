# Plaky MCP server

> Read boards and items, create items, set field values and add comments in Plaky. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Plaky).

- Server URL: https://plaky.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/plaky/

## Connect Plaky to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Plaky by UsefulAPI, URL https://plaky.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Plaky%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fplaky.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http plaky https://plaky.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install plaky@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Plaky by UsefulAPI' https://plaky.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add plaky --url https://plaky.usefulapi.io/mcp`, then `codex mcp login plaky`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Plaky by UsefulAPI, URL https://plaky.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Plaky by UsefulAPI, URL https://plaky.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://plaky.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Plaky API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find or create it in Plaky → **Preferences → Advanced → Manage API keys**. Your key is used only to call the Plaky API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which items on our product roadmap board are still in To do?
- Create a new task called 'Fix checkout timeout' in the Engineering space, in the Backlog group.
- Add a comment to item 42 saying the fix is in review.
- Who are the admins in this workspace?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Plaky server only.

## Tools (24)

### Read only (15)

- `plaky_get_current_user`: Get current user. Return the owner of the API key: id, name, email, role (OWNER/ADMIN/MEMBER/VIEWER) and status. Good first call to verify the key works.
- `plaky_list_users`: List users. List workspace users, optionally filtered by email, status (ACTIVE/PENDING/INACTIVE) or role (OWNER/ADMIN/MEMBER/VIEWER).
- `plaky_list_teams`: List teams. List workspace teams. Use the team ids when you subscribe teams to items.
- `plaky_get_team`: Get a team. Get one team by id, with its members.
- `plaky_list_spaces`: List spaces. List spaces in the workspace. Pass expand=\['board'\] to include each space's boards.
- `plaky_get_space`: Get a space. Get one space by id. Pass expand=\['board'\] to include its boards.
- `plaky_list_boards`: List boards in a space. List the boards in one space.
- `plaky_get_board`: Get a board. Get one board: its fields (keys, titles, types, allowed values) and groups. Call it first to learn the field keys before you set values.
- `plaky_list_item_groups`: List item groups. List the item groups (sections) of a board. Use their ids for plaky\_create\_item and plaky\_move\_item\_to\_group.
- `plaky_list_items`: List items on a board. List items on a board, optionally in one board view or under one parent item. subitems\_behaviour: INCLUDE (default), EXCLUDE or EMBED.
- `plaky_get_item`: Get an item. Get one item with its field values, group and subitem count.
- `plaky_list_subitems`: List subitems. List the subitems of one item.
- `plaky_list_item_comments`: List item comments. List the comments on one item, with replies and reactions.
- `plaky_list_item_files`: List item files. List the files attached to one item (name, size, type, uploader).
- `plaky_get_item_file_download_url`: Get a file download link. Return a short-lived presigned download URL for one item file (see expiresInSeconds). The file bytes are not returned. Plaky API: GET .../files/{itemFileId}/download.

### Changes data (5)

- `plaky_create_item`: Create an item or subitem. Create an item on a board, or a subitem when parent\_id is set. Fields map a field key or title to a value. Writes data: creates a new item on each call.
- `plaky_update_item_field`: Set one field value. Set the value of one field on an item. The field is a key ('status-1') or a title ('Status'). Setting the same value again changes nothing. Plaky API: PATCH .../items/{itemId}/fields/{itemFieldKey}.
- `plaky_move_item_to_group`: Move an item to a group. Move an item to another item group on the same board. The item is added to the end of the target group. Plaky API: PATCH .../items/{itemId}/group.
- `plaky_add_item_comment`: Add a comment. Add a comment to an item, or a reply when reply\_to\_comment\_id is set. Writes data: each call posts a new comment. Plaky API: POST .../items/{itemId}/comments.
- `plaky_set_comment_reactions`: Set your reactions on a comment. Set the emoji reactions the API key's user leaves on one comment. Replaces the current reactions; an empty list removes them. Emoji codes are hex, e.g. '1f44d' (thumbs up). Plaky API: PUT .../comments/{itemCommentId}/reactions.

### Your UsefulAPI plan (4)

- `plaky_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `plaky_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Plaky tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `plaky_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Plaky (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `plaky_cancel_subscription`: Cancel the paid plan. Cancel every paid Plaky subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run plaky\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Plaky in Claude or ChatGPT?

Find items still open on a board. Create a task in a board group. Update a status and leave a comment. Find the files attached to an item. See [what you can do](https://usefulapi.io/plaky/#uses) for the details.

### Is this an official Plaky product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Plaky. The server calls the Plaky API with your own Plaky access, so it sees only the data that your account can see.

### How do I connect Plaky to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Plaky by UsefulAPI** and the URL `https://plaky.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Plaky API key**. Then turn on **Plaky by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http plaky https://plaky.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/plaky/#connect).

### How do I connect Plaky to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Plaky by UsefulAPI** and the URL `https://plaky.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Plaky API key**. Then install **Plaky by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Plaky MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Plaky API key**. See [Before you connect](https://usefulapi.io/plaky/#setup) for where to find it.

### Do I put my Plaky key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Plaky API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Plaky credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Plaky API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Plaky.

### Can the AI change my Plaky data?

Yes, if you approve it. 5 of the 20 Plaky tools can create or change data. The other 15 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`plaky_usage_status` is free). They do not change the limits of the Plaky API, which still apply. Each subscription covers this Plaky server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `plaky_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `plaky_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `plaky_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Plaky tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `plaky_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Plaky MCP server page](https://usefulapi.io/plaky/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
