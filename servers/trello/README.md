# Trello MCP server

> Read boards, lists, cards and notifications; create and update cards, add comments in Trello. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Trello).

- Server URL: https://trello.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/trello/

## Connect Trello to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Trello by UsefulAPI, URL https://trello.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Trello%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ftrello.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http trello https://trello.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install trello@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Trello by UsefulAPI' https://trello.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add trello --url https://trello.usefulapi.io/mcp`, then `codex mcp login trello`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Trello by UsefulAPI, URL https://trello.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Trello by UsefulAPI, URL https://trello.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://trello.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you sign in with your Trello account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

This server reads your boards, lists, cards and workspaces, and can create and update cards and lists and add comments when you ask it to. You can revoke access any time in your Atlassian account's connected apps.

## Example requests

- Which cards on our Doing list have no due date?
- Move the card 'Prepare Q1 report' to the Done list and add a comment.
- List the boards in our Marketing workspace.
- Show the notifications I have not read yet.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Trello server only.

## Tools (24)

### Read only (15)

- `trello_get_member`: Get a member. Get a Trello member profile (id, username, full name, bio, avatar, and the organizations and boards the member belongs to). Default is the signed-in user.
- `trello_list_boards`: List boards. List the boards of a member: open, closed, starred, or all. Each board has an id, name, url and idOrganization. Default is the signed-in user.
- `trello_list_organizations`: List workspaces. List the Trello workspaces (organizations) of a member. Workspace ids are used to find their boards.
- `trello_list_notifications`: List notifications. List the notifications of a member (mentions, assignments, comments, card moves). Filter by read state. Newest first.
- `trello_get_board`: Get a board. Get one board by id or short link: name, description, url, closed state, workspace id and preferences.
- `trello_list_board_lists`: List lists on a board. List the lists (columns) of a board, in board order. Lists are the stages cards move through.
- `trello_list_board_cards`: List cards on a board. List the cards of a board, with their list id, labels, members and due date. Use the filter to limit to open, closed, visible or all cards.
- `trello_list_board_members`: List board members. List the members of a board, with their ids, usernames and full names.
- `trello_list_board_labels`: List board labels. List the labels of a board (id, name, color). Use the ids in trello\_create\_card or trello\_update\_card.
- `trello_get_list`: Get a list. Get one list by id: name, board id, closed state and position.
- `trello_list_list_cards`: List cards in a list. List the cards in one list, in position order.
- `trello_get_card`: Get a card. Get one card by id: name, description, list and board ids, due date, labels, members and checklists (optional).
- `trello_list_card_checklists`: List card checklists. List the checklists of one card, with their check items and completion state.
- `trello_list_card_actions`: List card activity. List the activity of one card: comments, moves and edits, newest first. Set filter to action types such as commentCard or updateCard, comma-separated.
- `trello_search`: Search Trello. Search boards, cards, members and workspaces by text. Trello search syntax applies (for example 'is:open', 'list:Doing').

### Changes data (5)

- `trello_create_card`: Create a card. Create a card in a list. Name and list id are required. Optional description, position, due date (ISO 8601), member ids and label ids.
- `trello_update_card`: Update a card. Change one card: name, description, list (moves it), due date, completion, member ids, label ids, position, or closed (true archives it, false restores it). Member and label lists REPLACE the current ones. Send at least one field.
- `trello_add_card_comment`: Comment on a card. Add a comment to a card. The comment appears in the card activity and notifies its members.
- `trello_create_list`: Create a list. Create a list (column) on a board.
- `trello_update_list`: Update a list. Rename, move, or archive a list (closed true archives it, false restores it). Send at least one field.

### Your UsefulAPI plan (4)

- `trello_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `trello_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Trello tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `trello_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Trello (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `trello_cancel_subscription`: Cancel the paid plan. Cancel every paid Trello subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run trello\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Trello in Claude or ChatGPT?

Find cards without a due date on the Doing list. Catch up on unread Trello notifications. Search work in progress across workspaces. Check the open items on a card before a review. Mark a card done and leave a comment. See [what you can do](https://usefulapi.io/trello/#uses) for the details.

### Is this an official Trello product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Trello. The server calls the Trello API with your own Trello access, so it sees only the data that your account can see.

### How do I connect Trello to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Trello by UsefulAPI** and the URL `https://trello.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the **Trello** login page: sign in and approve the access. Then turn on **Trello by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http trello https://trello.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/trello/#connect).

### How do I connect Trello to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Trello by UsefulAPI** and the URL `https://trello.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the **Trello** login page: sign in and approve the access. Then install **Trello by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Trello MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

A Trello account. You sign in to Trello and approve the access. You do not need an API key.

### Do I add an Authorization header to the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you sign in with your Trello account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Trello credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Trello API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. You can revoke the access in Trello at any time.

### Can the AI change my Trello data?

Yes, if you approve it. 5 of the 20 Trello tools can create or change data. The other 15 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`trello_usage_status` is free). They do not change the limits of the Trello API, which still apply. Each subscription covers this Trello server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `trello_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `trello_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `trello_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Trello tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `trello_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Trello MCP server page](https://usefulapi.io/trello/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
