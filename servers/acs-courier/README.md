# ACS Courier MCP server

> Track shipments, find areas, quote Greece shipping, and create or delete vouchers in ACS Courier. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by ACS Courier).

- Server URL: https://acs-courier.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/acs-courier/

## Connect ACS Courier to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name ACS Courier by UsefulAPI, URL https://acs-courier.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=ACS%20Courier%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Facs-courier.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http acs-courier https://acs-courier.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install acs-courier@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'ACS Courier by UsefulAPI' https://acs-courier.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add acs-courier --url https://acs-courier.usefulapi.io/mcp`, then `codex mcp login acs-courier`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name ACS Courier by UsefulAPI, URL https://acs-courier.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name ACS Courier by UsefulAPI, URL https://acs-courier.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://acs-courier.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **ACS API key**, **Company ID**, **Company password**, **User ID** and **User password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

ACS Web Services access is enabled for ACS customers through their serving ACS store or account representative. The API key and web services credentials are issued by ACS. Login checks the API key; ACS checks your company and user credentials on each operation. If your key is IP-locked, ACS must allow the hosted server's egress IPs.

## Example requests

- Track ACS voucher 7227889174 and show its latest status.
- Find the ACS station and service area for postal code 13231.
- Calculate the price for a 0.5 kg shipment from ΑΘ to ΧΝ.
- Create one confirmed ACS shipment voucher for this recipient.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this ACS Courier server only.

## Tools (15)

### Read only (9)

- `acscourier_get_tracking_summary`: Get shipment tracking summary. Return the latest status of one ACS shipment by voucher number. Requires an ACS Web Services account and the account credentials connected at login.
- `acscourier_get_tracking_details`: Get shipment tracking history. Return the checkpoints for one ACS shipment by voucher number.
- `acscourier_get_voucher_by_reference`: Find ACS voucher by reference. Find a finalized shipment by its unique ACS Reference\_Key1; ACS keeps reference results for up to two months. The lookup only covers shipments already finalized on a pickup list.
- `acscourier_find_area_by_zipcode`: Find ACS service area by postal code. Find ACS service regions and their serving branch by a Greek 5-digit or Cypriot 4-digit postal code. This is the vendor's area lookup endpoint.
- `acscourier_find_station_by_zipcode`: Find serving ACS station by postal code. Return the ACS station and branch serving a Greek or Cypriot postal code.
- `acscourier_list_stations`: List ACS stations and pickup points. List ACS points in Greece or Cyprus. ACS\_SHOP\_KIND: 1 central stores, 2 or 3 sub-branches, 4 Xpress points; the vendor documents additional kinds for kiosks and lockers.
- `acscourier_get_content_types`: List ACS Cyprus shipment content types. Return ACS's valid content type IDs for describing shipments to Cyprus. ACS requires a valid Content\_Type\_ID for these shipments.
- `acscourier_calculate_shipping_price`: Calculate ACS shipping price. Calculate a domestic Greece shipment quote from the customer's ACS price list. The API does not calculate prices to Cyprus or other countries. Use the two-character origin code from the billing code and a destination code from ACS station data; ACS examples include A0 to XN. Weight is a decimal number in kg.
- `acscourier_get_cod_beneficiary_info`: Get ACS cash-on-delivery settlement details. Return the vendor's COD settlement details for a specific payment date and response language. The date is a single day, not a since-date range.

### Changes data (2)

- `acscourier_create_voucher`: Create one ACS shipment voucher. Create and bill one ACS shipment voucher for delivery within Greece or Cyprus. This submits shipment details to ACS. Item\_Quantity is fixed at 1; create one call per shipment. Cyprus shipments require Content\_Type\_ID. For delivery from an ACS store (kinds 1–5), include REC in delivery\_products; combine it with COD as REC,COD when needed. For a selected ACS point, provide its branch and kind; SmartPoint kinds 7/8/12 need the recipient mobile, and COD to locker kinds 8/12 also needs email. After creation, print the label and issue the pickup list for the shipment date; ACS does not recognize its barcode until that list is issued.
- `acscourier_delete_voucher`: Delete an ACS shipment voucher. Delete one ACS voucher only before it has been added to a pickup list. This cannot be undone; deleting a multipart shipment's main voucher also deletes its child vouchers. The tool requires the exact confirmation string DELETE.

### Your UsefulAPI plan (4)

- `acscourier_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `acscourier_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the ACS Courier tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `acscourier_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for ACS Courier (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `acscourier_cancel_subscription`: Cancel the paid plan. Cancel every paid ACS Courier subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run acscourier\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with ACS Courier in Claude or ChatGPT?

Check a shipment’s latest status and history. Find a station for a postal code. Estimate a domestic Greece shipping price. Read cash-on-delivery settlement details. Create a shipment voucher. See [what you can do](https://usefulapi.io/acs-courier/#uses) for the details.

### Is this an official ACS Courier product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by ACS Courier. The server calls the ACS Courier API with your own ACS Courier access, so it sees only the data that your account can see.

### How do I connect ACS Courier to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **ACS Courier by UsefulAPI** and the URL `https://acs-courier.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **ACS API key**, **Company ID**, **Company password**, **User ID** and **User password**. Then turn on **ACS Courier by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http acs-courier https://acs-courier.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/acs-courier/#connect).

### How do I connect ACS Courier to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **ACS Courier by UsefulAPI** and the URL `https://acs-courier.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **ACS API key**, **Company ID**, **Company password**, **User ID** and **User password**. Then install **ACS Courier by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted ACS Courier MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **ACS API key**, **Company ID**, **Company password**, **User ID** and **User password**. See [Before you connect](https://usefulapi.io/acs-courier/#setup) for where to find them.

### Do I put my ACS Courier key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **ACS API key**, **Company ID**, **Company password**, **User ID** and **User password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my ACS Courier credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the ACS Courier API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in ACS Courier.

### Can the AI change my ACS Courier data?

Yes, if you approve it. 2 of the 11 ACS Courier tools can create or change data. The other 9 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`acscourier_usage_status` is free). They do not change the limits of the ACS Courier API, which still apply. Each subscription covers this ACS Courier server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `acscourier_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `acscourier_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `acscourier_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a ACS Courier tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `acscourier_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [ACS Courier MCP server page](https://usefulapi.io/acs-courier/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
