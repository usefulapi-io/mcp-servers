# Cartesia MCP server

> Generate speech, transcribe audio, manage voices and read credit usage in Cartesia. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Cartesia).

- Server URL: https://cartesia.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/cartesia/

## Connect Cartesia to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Cartesia by UsefulAPI, URL https://cartesia.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Cartesia%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fcartesia.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http cartesia https://cartesia.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install cartesia@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Cartesia by UsefulAPI' https://cartesia.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add cartesia --url https://cartesia.usefulapi.io/mcp`, then `codex mcp login cartesia`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Cartesia by UsefulAPI, URL https://cartesia.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Cartesia by UsefulAPI, URL https://cartesia.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://cartesia.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Cartesia API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create or copy a key at **play.cartesia.ai/keys**. Your key is used only to call the Cartesia API on your behalf and to derive a private account id; it is never shown to anyone. Your Cartesia plan must allow commercial use for business work.

## Example requests

- Read this paragraph aloud with a calm British voice and give me the mp3.
- Transcribe this call recording and tell me the spoken language and length.
- List the English voices in my account and show which ones I cloned.
- How many Cartesia credits did we use this month?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Cartesia server only.

## Tools (14)

### Read only (5)

- `cartesia_list_models`: List models. List the callable Sonic (text-to-speech) and Ink (speech-to-text) model ids. Use it to choose a model\_id for cartesia\_text\_to\_speech.
- `cartesia_list_voices`: List voices. List voices your account can use: your own clones and the public library. Filter by search text, language or gender. The result has has\_more; pass the last voice id as starting\_after to get the next page.
- `cartesia_get_voice`: Get a voice. Get one voice by id: name, language, accents, gender, status and access.
- `cartesia_list_accents`: List accents. List catalog accents with their ids. Use is\_localizable=true to find accents for cartesia\_localize\_voice.
- `cartesia_get_usage_credits`: Get credit usage. Get the credit usage of the account for a time window (ISO 8601 date-times). Use it to check spend before a large batch.

### Changes data (5)

- `cartesia_text_to_speech`: Text to speech. Generate speech from text with a Cartesia voice. Returns the audio as base64 (mp3 by default, or wav). Uses Cartesia credits. Audio above 2 MB is refused: shorten the text.
- `cartesia_speech_to_text`: Transcribe audio. Transcribe an audio file (wav, mp3, flac, m4a, ogg, webm and more; up to 10 MB) to text with the Ink model. Send exactly one of file or content\_base64. file: a file the user attached in the chat, or a public https link to the file. Never invent file contents, hashes or links. Returns the text, language and duration.
- `cartesia_clone_voice`: Clone a voice. Create a new voice from one audio clip (up to 10 MB). Send exactly one of file or content\_base64. file: a file the user attached in the chat, or a public https link to the file. Never invent file contents, hashes or links. Use only a voice whose speaker gave explicit consent, as the Cartesia Acceptable Use Policy requires. Returns the new voice (its id goes to cartesia\_text\_to\_speech).
- `cartesia_localize_voice`: Localize a voice. Create a new voice from one of your voices, adapted to another accent (for example british). Get accent ids from cartesia\_list\_accents with is\_localizable=true.
- `cartesia_update_voice`: Update a voice. Change the name, tagline or description of one of your voices. Give at least one field.

### Your UsefulAPI plan (4)

- `cartesia_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `cartesia_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Cartesia tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `cartesia_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Cartesia (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `cartesia_cancel_subscription`: Cancel the paid plan. Cancel every paid Cartesia subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run cartesia\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Cartesia in Claude or ChatGPT?

Read text aloud in a chosen voice. Transcribe an audio recording. Search voices by language or gender. Create a localized voice in another accent. Clone a voice with the speaker's consent. Check credit use before a large batch. See [what you can do](https://usefulapi.io/cartesia/#uses) for the details.

### Is this an official Cartesia product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Cartesia. The server calls the Cartesia API with your own Cartesia access, so it sees only the data that your account can see.

### How do I connect Cartesia to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Cartesia by UsefulAPI** and the URL `https://cartesia.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Cartesia API key**. Then turn on **Cartesia by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http cartesia https://cartesia.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/cartesia/#connect).

### How do I connect Cartesia to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Cartesia by UsefulAPI** and the URL `https://cartesia.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Cartesia API key**. Then install **Cartesia by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Cartesia MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Cartesia API key**. See [Before you connect](https://usefulapi.io/cartesia/#setup) for where to find it.

### Do I put my Cartesia key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Cartesia API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Cartesia credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Cartesia API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Cartesia.

### Can the AI change my Cartesia data?

Yes, if you approve it. 5 of the 10 Cartesia tools can create or change data. The other 5 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`cartesia_usage_status` is free). They do not change the limits of the Cartesia API, which still apply. Each subscription covers this Cartesia server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `cartesia_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `cartesia_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `cartesia_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Cartesia tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `cartesia_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Cartesia MCP server page](https://usefulapi.io/cartesia/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
