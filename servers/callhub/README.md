# CallHub MCP server

> List contacts and phonebooks, create contacts and read campaigns in CallHub. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by CallHub).

- Server URL: https://callhub.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/callhub/

## Connect CallHub to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name CallHub by UsefulAPI, URL https://callhub.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=CallHub%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fcallhub.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http callhub https://callhub.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install callhub@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'CallHub by UsefulAPI' https://callhub.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add callhub --url https://callhub.usefulapi.io/mcp`, then `codex mcp login callhub`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name CallHub by UsefulAPI, URL https://callhub.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name CallHub by UsefulAPI, URL https://callhub.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://callhub.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **CallHub API key** and **Region (from your API Domain, e.g. na1)**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find both in CallHub → **Settings → Account → API Key**. The region is part of the API Domain shown there (api-\<region\>.callhub.io). Your key is used only to call the CallHub API on your behalf; it is never shown to anyone.

## Example requests

- Which phonebooks do we have, and how many numbers are in each?
- Find the contact for jane@example.com and show her tags and fields.
- Show our SMS and voice broadcast campaigns and their status.
- Add contact 1234 to phonebook 56.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this CallHub server only.

## Tools (21)

### Read only (15)

- `callhub_get_users`: List account users. List the users (team members) of the CallHub account. Good first call to check that the key works.
- `callhub_list_teams`: List teams. List the teams of the account.
- `callhub_list_agents`: List agents. List the agents (callers and texters) of the account.
- `callhub_list_webhooks`: List webhooks. List the webhooks that send campaign notifications from the account.
- `callhub_list_contacts`: List or search contacts. List contacts, or search them by name, phone number or email with 'search'. Search is limited to 1 request per second.
- `callhub_get_contact`: Get contact. Get one contact by its id, with its fields and tags.
- `callhub_get_contact_fields`: List contact fields. List the standard and custom contact fields of the account, to fill in contact data.
- `callhub_list_custom_fields`: List custom fields. List the custom contact fields defined for the account.
- `callhub_list_phonebooks`: List phonebooks. List the phonebooks (contact lists) of the account.
- `callhub_get_phonebook_contacts`: List phonebook contacts. List the contacts in one phonebook.
- `callhub_get_phonebook_numbers_count`: Count phonebook numbers. Count the phone numbers in one phonebook, by type.
- `callhub_list_sms_campaigns`: List SMS campaigns. List the text (SMS) campaigns of the account with their status.
- `callhub_list_voice_broadcasts`: List voice broadcasts. List the voice broadcast campaigns of the account with their status.
- `callhub_list_callcenter_campaigns`: List call center campaigns. List the call center (power dialer) campaigns of the account with their status.
- `callhub_list_dnc_lists`: List do-not-call lists. List the do-not-call (DNC) lists of the account. Read only: this tool does not add or remove numbers.

### Changes data (2)

- `callhub_create_contact`: Create contact. Create one contact. 'contact' is the phone number that voice campaigns call; 'mobile' is the number that text campaigns use. CallHub may instead update the existing contact that has this phone number, and overwrite the fields you send; if several contacts share the number, it can create another. It does not message anyone. Limited to 1 create per second.
- `callhub_add_contacts_to_phonebook`: Add contacts to phonebook. Add existing contacts to one phonebook by their ids. It changes the phonebook membership only; it does not message anyone.

### Your UsefulAPI plan (4)

- `callhub_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `callhub_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the CallHub tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `callhub_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for CallHub (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `callhub_cancel_subscription`: Cancel the paid plan. Cancel every paid CallHub subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run callhub\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with CallHub in Claude or ChatGPT?

Find a contact and read its fields. Count the numbers in each phonebook. Compare SMS, voice and call center campaigns. Check do-not-call lists before a campaign. Add a new lead to a phonebook. See [what you can do](https://usefulapi.io/callhub/#uses) for the details.

### Is this an official CallHub product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by CallHub. The server calls the CallHub API with your own CallHub access, so it sees only the data that your account can see.

### How do I connect CallHub to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **CallHub by UsefulAPI** and the URL `https://callhub.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **CallHub API key** and **Region (from your API Domain, e.g. na1)**. Then turn on **CallHub by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http callhub https://callhub.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/callhub/#connect).

### How do I connect CallHub to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **CallHub by UsefulAPI** and the URL `https://callhub.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **CallHub API key** and **Region (from your API Domain, e.g. na1)**. Then install **CallHub by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted CallHub MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **CallHub API key** and **Region (from your API Domain, e.g. na1)**. See [Before you connect](https://usefulapi.io/callhub/#setup) for where to find them.

### Do I put my CallHub key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **CallHub API key** and **Region (from your API Domain, e.g. na1)**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my CallHub credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the CallHub API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in CallHub.

### Can the AI change my CallHub data?

Yes, if you approve it. 2 of the 17 CallHub tools can create or change data. The other 15 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`callhub_usage_status` is free). They do not change the limits of the CallHub API, which still apply. Each subscription covers this CallHub server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `callhub_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `callhub_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `callhub_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a CallHub tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `callhub_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [CallHub MCP server page](https://usefulapi.io/callhub/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
