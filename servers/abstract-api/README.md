# Abstract API MCP server

> Validate emails, phones, IBAN, VAT; look up IPs and companies; rates, holidays, time via Abstract. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Abstract API).

- Server URL: https://abstract-api.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/abstract-api/

## Connect Abstract API to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Abstract API by UsefulAPI, URL https://abstract-api.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Abstract%20API%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fabstract-api.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http abstract-api https://abstract-api.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install abstract-api@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Abstract API by UsefulAPI' https://abstract-api.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add abstract-api --url https://abstract-api.usefulapi.io/mcp`, then `codex mcp login abstract-api`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Abstract API by UsefulAPI, URL https://abstract-api.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Abstract API by UsefulAPI, URL https://abstract-api.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://abstract-api.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Abstract API** credentials. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Every Abstract API has its **own key** (an Email Reputation key does not work for IP Intelligence). Open the API in your Abstract dashboard (app.abstractapi.com) and copy its key. **Credits:** connecting makes one test request per key, and every tool call spends one credit of that API's plan (free plans have a monthly quota and 1 request per second). A tool for an API whose key you left empty answers with a clear message; connect again to add it. Your keys are used only to call Abstract on your behalf; they are never shown to anyone.

## Example requests

- Is jane.smith@example.com a valid email address, and is it disposable?
- What is the VAT rate in Germany, including reduced rates?
- Convert 2,500 euros to US dollars at today's rate.
- Is December 25 a public holiday in Spain this year, and what is it called?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Abstract API server only.

## Tools (18)

### Read only (14)

- `abstractapi_validate_email`: Validate email. Check one email address: deliverability (format, MX, SMTP), quality score, free/disposable/role/catch-all flags, sender details and known data breaches. Email Reputation API. Spends 1 credit of your Email Reputation plan per request (a failed request counts too); needs the Email Reputation API key.
- `abstractapi_lookup_phone`: Look up phone number. Validate and enrich one phone number: format, carrier, line type (mobile, landline, VoIP), location, line status, risk and known breaches. Phone Intelligence API. Spends 1 credit of your Phone Intelligence plan per request (a failed request counts too); needs the Phone Intelligence API key.
- `abstractapi_lookup_ip`: Look up IP address. Geolocation and security intelligence for one IPv4 or IPv6 address: VPN/proxy/Tor/hosting/abuse flags, ASN, company, location, timezone, flag and currency. IP Intelligence API. An explicit ip\_address is required (without one Abstract would look up the caller's own address, which here is this server's). Spends 1 credit of your IP Intelligence plan per request (a failed request counts too); needs the IP Intelligence API key.
- `abstractapi_enrich_company`: Enrich company. Firmographic data for a company web domain: name, description, logo, address, industry (SIC/NAICS), employee and revenue ranges, contacts, social profiles, technologies. Company Enrichment API. Spends 1 credit of your Company Enrichment plan per request (a failed request counts too); needs the Company Enrichment API key.
- `abstractapi_validate_iban`: Validate IBAN. Check the structure and check digits of one International Bank Account Number. It does not prove that the account exists. IBAN Validation API. Spends 1 credit of your IBAN Validation plan per request (a failed request counts too); needs the IBAN Validation API key.
- `abstractapi_validate_vat`: Validate VAT number. Check whether a VAT number is valid and, if it is, return the registered company name and address. VAT Validation API. Spends 1 credit of your VAT Validation plan per request (a failed request counts too); needs the VAT Validation API key.
- `abstractapi_calculate_vat`: Calculate VAT. Work out the VAT-compliant price for an amount in a country: the amounts without and with VAT, the VAT amount and the rate. Set is\_vat\_incl to true for the reverse calculation (the amount already contains VAT). VAT Validation API. Spends 1 credit of your VAT Validation plan per request (a failed request counts too); needs the VAT Validation API key.
- `abstractapi_list_vat_rates`: List VAT rates. The latest VAT rates of one country: the standard rate and each reduced-rate category with its description. VAT Validation API. Abstract answers this endpoint without checking the key and may not count it as a credit; this tool still needs the VAT API key.
- `abstractapi_get_exchange_rates`: Get exchange rates. Latest foreign-exchange and cryptocurrency rates for a base currency against one or more targets (all supported currencies if none is given). Exchange Rates API. Spends 1 credit of your Exchange Rates plan per request (a failed request counts too); needs the Exchange Rates API key.
- `abstractapi_convert_currency`: Convert currency. Convert an amount from a base currency to one target currency, at the latest rate or at the rate of a past date. Exchange Rates API. Spends 1 credit of your Exchange Rates plan per request (a failed request counts too); needs the Exchange Rates API key.
- `abstractapi_get_historical_rates`: Get historical exchange rates. Exchange rates of a base currency on a past date. Abstract lists this endpoint as closed beta: a key may be refused (HTTP 401/403) until Abstract enables it. Exchange Rates API. Spends 1 credit of your Exchange Rates plan per request (a failed request counts too); needs the Exchange Rates API key.
- `abstractapi_get_holidays`: Get public holidays. Public, local and religious holidays of a country for a date, a month or a year. Free Abstract plans require year, month and day together; paid plans default missing values to today. Public Holidays API. Spends 1 credit of your Public Holidays plan per request (a failed request counts too); needs the Public Holidays API key.
- `abstractapi_get_current_time`: Get current time. The current local date, time and timezone (name, abbreviation, GMT offset, daylight saving) of a place, coordinates or IP address. Timezone API. Spends 1 credit of your Timezone plan per request (a failed request counts too); needs the Timezone API key.
- `abstractapi_convert_time`: Convert time between locations. Convert a date and time from one location to another (places, coordinates or IP addresses). Without base\_datetime the current time is converted. Timezone API. Spends 1 credit of your Timezone plan per request (a failed request counts too); needs the Timezone API key.

### Your UsefulAPI plan (4)

- `abstractapi_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `abstractapi_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Abstract API tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `abstractapi_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Abstract API (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `abstractapi_cancel_subscription`: Cancel the paid plan. Cancel every paid Abstract API subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run abstractapi\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Abstract API in Claude or ChatGPT?

Check an email address or a phone number. Check a VAT number or an IBAN. Work out a price with or without VAT. Convert an amount between currencies. Look up an IP address or a company by domain. Check public holidays and local times. See [what you can do](https://usefulapi.io/abstract-api/#uses) for the details.

### Is this an official Abstract API product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Abstract API. The server calls the Abstract API API with your own Abstract API access, so it sees only the data that your account can see.

### How do I connect Abstract API to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Abstract API by UsefulAPI** and the URL `https://abstract-api.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Abstract API** credentials. Then turn on **Abstract API by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http abstract-api https://abstract-api.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/abstract-api/#connect).

### How do I connect Abstract API to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Abstract API by UsefulAPI** and the URL `https://abstract-api.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Abstract API** credentials. Then install **Abstract API by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Abstract API MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Abstract API** credentials. See [Before you connect](https://usefulapi.io/abstract-api/#setup) for where to find it.

### Do I put my Abstract API key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Abstract API** credentials. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Abstract API credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Abstract API API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Abstract API.

### Can the AI change my Abstract API data?

All 14 Abstract API tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`abstractapi_usage_status` is free). They do not change the limits of the Abstract API API, which still apply. Each subscription covers this Abstract API server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `abstractapi_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `abstractapi_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `abstractapi_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Abstract API tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `abstractapi_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Abstract API MCP server page](https://usefulapi.io/abstract-api/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
