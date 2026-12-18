# EchtPost MCP server

> Read and update contacts, check card text fit, and send or cancel postcards in EchtPost. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by EchtPost).

- Server URL: https://echtpost.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/echtpost/

## Connect EchtPost to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name EchtPost by UsefulAPI, URL https://echtpost.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=EchtPost%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fechtpost.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http echtpost https://echtpost.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install echtpost@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'EchtPost by UsefulAPI' https://echtpost.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add echtpost --url https://echtpost.usefulapi.io/mcp`, then `codex mcp login echtpost`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name EchtPost by UsefulAPI, URL https://echtpost.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name EchtPost by UsefulAPI, URL https://echtpost.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://echtpost.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **EchtPost API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the key in EchtPost → **Mein Konto → API-Schlüssel**. A key starting with **ep_test_** is a sandbox key: its cards are never billed, printed or posted. A key starting with **ep_live_** sends real, billed postcards. This server stores the key to call EchtPost on your behalf and never shows it to anyone; your EchtPost user id is your account here. You can delete the key in EchtPost at any time.

## Example requests

- How many EchtPost credits are left, and what does a card cost?
- Send a Christmas postcard with the 'Thanks for your trust' template to the contacts in my 'Clients' group.
- Check whether this text fits on the card at font size 12 before I send it.
- Cancel the card I sent to Anna Müller this morning, if it has not been printed yet.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this EchtPost server only.

## Tools (22)

### Read only (13)

- `echtpost_get_account`: Get account. Get the connected EchtPost account: name, country, mode (live or sandbox), the signed-in user, and the credit balance. Good first call.
- `echtpost_get_credits`: Get credits and prices. Get the credit balance and the price per card (domestic and foreign), in EUR. Check this before sending cards.
- `echtpost_list_contacts`: List contacts. List address-book contacts, with filters for name, company, city, postal code, group and your external id.
- `echtpost_get_contact`: Get a contact. Get one contact by id, including its groups and the cards sent to it.
- `echtpost_list_groups`: List groups. List contact groups with their recipient counts.
- `echtpost_get_group`: Get a group. Get one contact group by id.
- `echtpost_list_templates`: List card templates. List saved card templates (motive, text and font) that cards can be created from.
- `echtpost_get_template`: Get a card template. Get one card template by id, including its text, font and preview URL.
- `echtpost_list_motives`: List motives. List the card pictures (motives) the account can use, with search and a temporary filter.
- `echtpost_get_motive`: Get a motive. Get one motive by id, with its format, options and image URLs.
- `echtpost_list_cards`: List cards. List cards with filters for status (pending, scheduled, sent, canceled), delivery date and motive.
- `echtpost_get_card`: Get a card. Get one card by id: status, text, delivery date, recipient count, whether it can still be canceled, and its web URL.
- `echtpost_preview_card_fit`: Check text fit. Check whether card text fits the card at a font size, without creating a card. Returns fits, lines used and a suggested font size.

### Changes data (5)

- `echtpost_create_contact`: Create a contact. Create an address-book contact (a postal recipient). Creates data only; no card is sent. street, zip, city and country\_code are required.
- `echtpost_update_contact`: Update a contact. Change fields of one contact. Only the fields you pass change; the rest stay as they are. Changes the address used for future cards. A non-empty custom\_salutation also sets greeting\_style to custom.
- `echtpost_create_card_from_template`: Send a card from a template. SENDS REAL POSTCARDS: creates a card from a saved template for the given recipients. On a live account each card is billed, printed with a real stamp and posted. Confirm the recipients and the template first.
- `echtpost_create_card`: Send a custom card. SENDS REAL POSTCARDS: creates a card with your own text on a motive for the given recipients. On a live account each card is billed, printed with a real stamp and posted. Confirm the text and recipients first.
- `echtpost_cancel_card`: Cancel a card. Cancel a card that has not been printed yet. Cancellation runs asynchronously; a card that cannot be canceled returns a conflict.

### Your UsefulAPI plan (4)

- `echtpost_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `echtpost_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the EchtPost tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `echtpost_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for EchtPost (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `echtpost_cancel_subscription`: Cancel the paid plan. Cancel every paid EchtPost subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run echtpost\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with EchtPost in Claude or ChatGPT?

Check the credit balance before a send. Check that card text fits before sending. Review the recipients in a contact group. Add or correct an address in the address book. Send a card from a saved template. Cancel a card that is not printed yet. See [what you can do](https://usefulapi.io/echtpost/#uses) for the details.

### Is this an official EchtPost product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by EchtPost. The server calls the EchtPost API with your own EchtPost access, so it sees only the data that your account can see.

### How do I connect EchtPost to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **EchtPost by UsefulAPI** and the URL `https://echtpost.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **EchtPost API key**. Then turn on **EchtPost by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http echtpost https://echtpost.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/echtpost/#connect).

### How do I connect EchtPost to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **EchtPost by UsefulAPI** and the URL `https://echtpost.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **EchtPost API key**. Then install **EchtPost by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted EchtPost MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **EchtPost API key**. See [Before you connect](https://usefulapi.io/echtpost/#setup) for where to find it.

### Do I put my EchtPost key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **EchtPost API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my EchtPost credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the EchtPost API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in EchtPost.

### Can the AI change my EchtPost data?

Yes, if you approve it. 5 of the 18 EchtPost tools can create or change data. The other 13 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`echtpost_usage_status` is free). They do not change the limits of the EchtPost API, which still apply. Each subscription covers this EchtPost server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `echtpost_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `echtpost_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `echtpost_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a EchtPost tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `echtpost_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [EchtPost MCP server page](https://usefulapi.io/echtpost/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
