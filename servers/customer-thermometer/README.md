# Customer Thermometer MCP server

> Read Thermometers, scores, response rates, survey responses and comments in Customer Thermometer. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Customer Thermometer).

- Server URL: https://customer-thermometer.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/customer-thermometer/

## Connect Customer Thermometer to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Customer Thermometer by UsefulAPI, URL https://customer-thermometer.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Customer%20Thermometer%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fcustomer-thermometer.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http customer-thermometer https://customer-thermometer.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install customer-thermometer@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Customer Thermometer by UsefulAPI' https://customer-thermometer.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add customer-thermometer --url https://customer-thermometer.usefulapi.io/mcp`, then `codex mcp login customer-thermometer`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Customer Thermometer by UsefulAPI, URL https://customer-thermometer.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Customer Thermometer by UsefulAPI, URL https://customer-thermometer.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://customer-thermometer.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Customer Thermometer API key** and **Key type**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Customer Thermometer under **Automations → API Information** (owner or global admin only). Choose **Super API key** or **Sub-API key** to match the key you paste. The key is used only to call the API on your behalf and to derive a private account id.

## Example requests

- What is our NPS score for the last 30 days?
- Show the red-rated survey comments from this month.
- How many gold responses did we get in October?
- What is our response rate and how many send credits are left?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Customer Thermometer server only.

## Tools (14)

### Read only (10)

- `customerthermometer_list_thermometers`: List Thermometers. List the Thermometers (survey templates) in the account with their names and IDs. Returns XML. API: getThermometers.
- `customerthermometer_list_recipient_lists`: List recipient lists. List the recipient lists in the account with their names and IDs. Returns XML. API: getRecipientLists.
- `customerthermometer_get_send_quota`: Get send quota. Get the number of Thermometer credits left in the account. API: getSendQuota.
- `customerthermometer_get_happiness_value`: Get Happiness Factor. Get the Happiness Factor (a percentage) for the account, a Blast or a date range. Uses the newest 100 responses unless limit is set. API: getHappinessValue.
- `customerthermometer_get_nps_value`: Get NPS score. Get the Net Promoter Score (an integer, can be negative) for the account, a Blast or a date range. limit only works together with blastID or a date range. API: getNPSValue.
- `customerthermometer_get_temperature_rating`: Get Temperature Rating. Get the Temperature Rating (a percentage) for the account, a Blast or a date range. Uses the newest 100 responses unless limit is set. API: getTempRatingValue.
- `customerthermometer_get_response_rate`: Get response rate. Get the response rate (a percentage) of Email Thermometer Blasts for the account, a Blast or a date range. Uses the newest 100 responses unless limit is set. API: getResponseRateValue.
- `customerthermometer_count_responses`: Count responses. Count the responses for the account, a Blast, a date range or one temperature (1 gold, 2 green, 3 yellow, 4 red). API: getNumResponsesValue.
- `customerthermometer_get_blast_results`: Get survey responses. Get the newest survey responses (default 200) with all attached data, as XML. Filter by temperature, Blast or date range. The data holds respondent personal data. API: getBlastResults.
- `customerthermometer_get_comments`: Get response comments. Get the newest free-text comments (default 200) left with survey responses, as XML. Filter by temperature, Blast or date range. API: getComments.

### Your UsefulAPI plan (4)

- `customerthermometer_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `customerthermometer_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Customer Thermometer tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `customerthermometer_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Customer Thermometer (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `customerthermometer_cancel_subscription`: Cancel the paid plan. Cancel every paid Customer Thermometer subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run customerthermometer\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Customer Thermometer in Claude or ChatGPT?

Check customer satisfaction. Read the comments of unhappy customers. Check the response rate. Check recipient lists and send quota. See [what you can do](https://usefulapi.io/customer-thermometer/#uses) for the details.

### Is this an official Customer Thermometer product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Customer Thermometer. The server calls the Customer Thermometer API with your own Customer Thermometer access, so it sees only the data that your account can see.

### How do I connect Customer Thermometer to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Customer Thermometer by UsefulAPI** and the URL `https://customer-thermometer.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Customer Thermometer API key** and **Key type**. Then turn on **Customer Thermometer by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http customer-thermometer https://customer-thermometer.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/customer-thermometer/#connect).

### How do I connect Customer Thermometer to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Customer Thermometer by UsefulAPI** and the URL `https://customer-thermometer.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Customer Thermometer API key** and **Key type**. Then install **Customer Thermometer by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Customer Thermometer MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Customer Thermometer API key** and **Key type**. See [Before you connect](https://usefulapi.io/customer-thermometer/#setup) for where to find them.

### Do I put my Customer Thermometer key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Customer Thermometer API key** and **Key type**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Customer Thermometer credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Customer Thermometer API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Customer Thermometer.

### Can the AI change my Customer Thermometer data?

All 10 Customer Thermometer tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`customerthermometer_usage_status` is free). They do not change the limits of the Customer Thermometer API, which still apply. Each subscription covers this Customer Thermometer server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `customerthermometer_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `customerthermometer_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `customerthermometer_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Customer Thermometer tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `customerthermometer_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Customer Thermometer MCP server page](https://usefulapi.io/customer-thermometer/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
