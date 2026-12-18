# Telegram MCP server

> Read chats and members; send, edit and delete messages with a bot in Telegram. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Telegram).

- Server URL: https://telegram.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/telegram/

## Connect Telegram to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Telegram by UsefulAPI, URL https://telegram.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Telegram%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ftelegram.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http telegram https://telegram.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install telegram@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Telegram by UsefulAPI' https://telegram.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add telegram --url https://telegram.usefulapi.io/mcp`, then `codex mcp login telegram`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Telegram by UsefulAPI, URL https://telegram.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Telegram by UsefulAPI, URL https://telegram.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://telegram.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Telegram bot token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Open **@BotFather** in Telegram, send /newbot (or /mybots, then API Token). The token looks like 123456789:AA... It is used only to call the Bot API for your bot and to derive a private account id.

## Example requests

- Show the messages that people sent to my bot since yesterday.
- How many members does my channel have, and who are the administrators?
- Send the text 'Deploy finished' to my team group.
- Edit the last message that the bot sent and fix the typo.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Telegram server only.

## Tools (22)

### Read only (6)

- `telegram_get_me`: Get the bot. Return the bot's own profile (id, name, username, group-join and inline settings). Use it to confirm the token works. Bot API: getMe.
- `telegram_get_chat`: Get a chat. Get the details of a chat the bot belongs to: type, title, username, description, pinned message, permissions. Bot API: getChat.
- `telegram_get_chat_member_count`: Count chat members. Get the number of members in a chat. Bot API: getChatMemberCount.
- `telegram_get_chat_member`: Get a chat member. Get one member of a chat: status (creator, administrator, member, restricted, left, kicked) and rights. Bot API: getChatMember.
- `telegram_get_chat_administrators`: List chat administrators. List the administrators of a group or channel (not other bots' hidden admins). Bot API: getChatAdministrators.
- `telegram_get_file`: Get file details. Get a file's path and size from a file\_id in a message (bots can get files up to 20 MB). Returns file\_id, file\_path and file\_size only: the download link contains the bot token, so it is never returned. Bot API: getFile.

### Changes data (12)

- `telegram_get_updates`: Get pending updates. Read the messages and events that users sent to the bot and that wait in Telegram's queue (short poll, no wait). Without offset the same updates return again. A positive offset above an update\_id, or a negative offset, deletes older updates in Telegram (this cannot be undone). allowed\_updates changes the bot's saved update filter. Fails with HTTP 409 if the bot has a webhook. Bot API: getUpdates.
- `telegram_send_message`: Send a message. WRITE: send a text message from the bot to a chat. The message is visible to real people and cannot be unsent except with telegram\_delete\_message. Bot API: sendMessage.
- `telegram_edit_message_text`: Edit a message. WRITE: change the text of a message that the bot sent. This replaces the old text. Telegram removes the inline buttons of an edited message and cannot return them: if the message has buttons, tell the user first. Bot API: editMessageText.
- `telegram_delete_message`: Delete a message. WRITE: delete a message. This cannot be undone. A bot can delete its own messages and incoming private-chat messages. In groups it needs the delete-messages admin right for other messages. Telegram allows deletion only for messages up to 48 hours old in most cases. Bot API: deleteMessage.
- `telegram_send_media`: Send media. WRITE: send one photo, video, document, audio, voice message or animation from the bot to a chat. Give a public https URL or an existing file\_id. URL limits: photo 5 MB, other types 20 MB; the file needs its correct MIME type; a document URL must end in .pdf or .zip; a voice URL must be OGG (OPUS) up to 1 MB. file\_ids have no size limit. Ask the user before sending. Bot API: sendPhoto, sendVideo, sendDocument, sendAudio, sendVoice, sendAnimation.
- `telegram_send_media_group`: Send an album. WRITE: send 2-10 photos, videos, documents or audio files as one album. Give public https URLs (photo 5 MB, other types 20 MB; a document URL must end in .pdf or .zip) or file\_ids. Documents and audio files can only be grouped with items of the same type. Ask the user before sending. Bot API: sendMediaGroup.
- `telegram_send_poll`: Send a poll. WRITE: send a native poll with 1-12 options to a chat. Use type quiz with correct\_option\_ids (0-based option indexes) for a quiz. Ask the user before sending. Bot API: sendPoll.
- `telegram_send_location`: Send a location. WRITE: send a map point, or a venue when title and address are both given. Live locations are not supported. Ask the user before sending. Bot API: sendLocation, sendVenue.
- `telegram_pin_message`: Pin a message. WRITE: pin one message in a chat. Notifications are off by default. The bot needs can\_pin\_messages in a group, or can\_edit\_messages in a channel. Bot API: pinChatMessage.
- `telegram_unpin_message`: Unpin a message. WRITE: remove one pinned message from a chat. Other pinned messages stay. The bot needs can\_pin\_messages in a group, or can\_edit\_messages in a channel. Bot API: unpinChatMessage.
- `telegram_edit_message_caption`: Edit a media caption. WRITE: replace the caption of a photo, video, document, audio, voice or animation message that the bot sent. Text messages have no caption. Telegram removes the inline buttons of an edited message and cannot return them: if the message has buttons, tell the user first. Bot API: editMessageCaption.
- `telegram_set_message_reaction`: React to a message. WRITE: set the bot's emoji reaction on a message. Omit emoji to remove the bot's reaction. Telegram accepts only its fixed emoji list. Bot API: setMessageReaction.

### Your UsefulAPI plan (4)

- `telegram_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `telegram_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Telegram tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `telegram_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Telegram (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `telegram_cancel_subscription`: Cancel the paid plan. Cancel every paid Telegram subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run telegram\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Telegram in Claude or ChatGPT?

Check a group or channel. Look up one chat member. Read the messages that wait for the bot. Send an announcement. Correct or remove a message. See [what you can do](https://usefulapi.io/telegram/#uses) for the details.

### Is this an official Telegram product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Telegram. The server calls the Telegram API with your own Telegram access, so it sees only the data that your account can see.

### How do I connect Telegram to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Telegram by UsefulAPI** and the URL `https://telegram.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Telegram bot token**. Then turn on **Telegram by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http telegram https://telegram.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/telegram/#connect).

### How do I connect Telegram to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Telegram by UsefulAPI** and the URL `https://telegram.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Telegram bot token**. Then install **Telegram by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Telegram MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Telegram bot token**. See [Before you connect](https://usefulapi.io/telegram/#setup) for where to find it.

### Do I put my Telegram key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Telegram bot token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Telegram credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Telegram API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Telegram.

### Can the AI change my Telegram data?

Yes, if you approve it. 12 of the 18 Telegram tools can create or change data. The other 6 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`telegram_usage_status` is free). They do not change the limits of the Telegram API, which still apply. Each subscription covers this Telegram server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `telegram_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `telegram_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `telegram_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Telegram tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `telegram_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Telegram MCP server page](https://usefulapi.io/telegram/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
