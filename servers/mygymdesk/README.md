# MyGymDesk MCP server

> Read timetables, membership plans, session prices and shop stock; capture leads in MyGymDesk. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by MyGymDesk).

- Server URL: https://mygymdesk.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/mygymdesk/

## Connect MyGymDesk to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name MyGymDesk by UsefulAPI, URL https://mygymdesk.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=MyGymDesk%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fmygymdesk.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http mygymdesk https://mygymdesk.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install mygymdesk@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'MyGymDesk by UsefulAPI' https://mygymdesk.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add mygymdesk --url https://mygymdesk.usefulapi.io/mcp`, then `codex mcp login mygymdesk`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name MyGymDesk by UsefulAPI, URL https://mygymdesk.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name MyGymDesk by UsefulAPI, URL https://mygymdesk.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://mygymdesk.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **MyGymDesk Website API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

The gym owner creates it in the MyGymDesk dashboard (Website API settings). MyGymDesk shows the key only once. The Website API needs the Enterprise plan or the Full Website API add-on, except lead capture (Pro and above). Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- What classes are on our timetable this week at the main branch?
- What do our membership plans cost, and which one is featured?
- Log a new enquiry from Asha Menon, 9876543210, interested in Personal Training.
- Which shop products are in stock right now?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this MyGymDesk server only.

## Tools (12)

### Read only (7)

- `mygymdesk_list_class_types`: List class types. List the gym's class types with sport, intensity (1 low, 2 medium, 3 high), duration, capacity and price. Prices are in major currency units. Requires the Enterprise plan or the Website API add-on.
- `mygymdesk_list_class_timetable`: List class timetable. List the gym's weekly class timetable: day of week (0 Sunday to 6 Saturday), start time in the gym's local time, instructor, spots booked and total, and the branch. Each row's id is the next real occurrence and changes over time.
- `mygymdesk_list_membership_plans`: List membership plans. List the gym's published membership and package plans with price, currency, interval, duration in days, features and whether a plan is featured. Read the currency per row.
- `mygymdesk_list_services`: List bookable services. List the gym's active, published bookable services (for example physio, sauna, court hire) with duration, capacity, member and non-member prices and branch.
- `mygymdesk_list_service_timetable`: List service timetable. List the weekly timetable of bookable services with day of week, start time, category and spots. Same shape as the class timetable, with category in place of sport.
- `mygymdesk_get_session_price`: Get session price. Get the authoritative non-member price of one class or service session, taken from a session id in the timetable. Amounts are in major units. valid false means the session has no price set. There is no member price on this API.
- `mygymdesk_list_shop_products`: List shop products. List the gym's published shop products with price (all-in, major units), currency, brand, size, and stock status (in\_stock, low\_stock or out\_of\_stock; no exact quantities). Filter by branch, category, brand, or in-stock only.

### Changes data (1)

- `mygymdesk_capture_lead`: Capture a lead. Create a lead in the gym's CRM, or record a re-enquiry when the phone number already exists (both count as success). Writes personal data of the prospect: only send what the prospect gave you for this enquiry. Phone must have 8 to 15 digits.

### Your UsefulAPI plan (4)

- `mygymdesk_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `mygymdesk_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the MyGymDesk tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `mygymdesk_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for MyGymDesk (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `mygymdesk_cancel_subscription`: Cancel the paid plan. Cancel every paid MyGymDesk subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run mygymdesk\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with MyGymDesk in Claude or ChatGPT?

Share this week's class timetable. Answer questions about membership prices. Check bookable services and their timetable. Check shop stock before a visitor asks. Log a new enquiry from the website. See [what you can do](https://usefulapi.io/mygymdesk/#uses) for the details.

### Is this an official MyGymDesk product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by MyGymDesk. The server calls the MyGymDesk API with your own MyGymDesk access, so it sees only the data that your account can see.

### How do I connect MyGymDesk to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **MyGymDesk by UsefulAPI** and the URL `https://mygymdesk.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **MyGymDesk Website API key**. Then turn on **MyGymDesk by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http mygymdesk https://mygymdesk.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/mygymdesk/#connect).

### How do I connect MyGymDesk to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **MyGymDesk by UsefulAPI** and the URL `https://mygymdesk.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **MyGymDesk Website API key**. Then install **MyGymDesk by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted MyGymDesk MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **MyGymDesk Website API key**. See [Before you connect](https://usefulapi.io/mygymdesk/#setup) for where to find it.

### Do I put my MyGymDesk key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **MyGymDesk Website API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my MyGymDesk credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the MyGymDesk API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in MyGymDesk.

### Can the AI change my MyGymDesk data?

Yes, if you approve it. 1 of the 8 MyGymDesk tools can create or change data. The other 7 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`mygymdesk_usage_status` is free). They do not change the limits of the MyGymDesk API, which still apply. Each subscription covers this MyGymDesk server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `mygymdesk_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `mygymdesk_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `mygymdesk_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a MyGymDesk tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `mygymdesk_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [MyGymDesk MCP server page](https://usefulapi.io/mygymdesk/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
