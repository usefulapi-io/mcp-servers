# reenio MCP server

> Read reservations, customers and payments; change states and blocked times in reenio. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by reenio).

- Server URL: https://reenio.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/reenio/

## Connect reenio to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name reenio by UsefulAPI, URL https://reenio.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=reenio%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Freenio.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http reenio https://reenio.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install reenio@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'reenio by UsefulAPI' https://reenio.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add reenio --url https://reenio.usefulapi.io/mcp`, then `codex mcp login reenio`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name reenio by UsefulAPI, URL https://reenio.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name reenio by UsefulAPI, URL https://reenio.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://reenio.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **reenio API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the key in reenio → **Settings → API**. The API is a PREMIUM plan feature. A read-only key is enough if you only need to read data. Your key is used only to call the reenio API for you; it is never shown to anyone.

## Example requests

- Which reservations do we have tomorrow, and which of them are not paid yet?
- Find the reservation for code ABC123 and check it in.
- Show the payment documents from last week so I can send them to the accountant.
- Block the afternoon of 20 November for employee 5 and note that it is a training day.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this reenio server only.

## Tools (26)

### Read only (15)

- `reenio_check_access`: Check API key access. Check that the reenio API key works. Returns accessible: true when reenio accepts it.
- `reenio_get_user_info`: Get account and key owner. Return the business account and the user the API key was issued for.
- `reenio_list_reservations`: List reservations. List reservations in a period, optionally filtered by place, service, employee or resource. Max 90 days per request. For the next page, pass only nextPage (from the previous response). Dates: yyyy-mm-dd or ISO 8601 UTC.
- `reenio_get_reservation`: Get a reservation. Get one reservation with its customer, tickets, price, paid flag, state and newStateOptions (the states it may move to).
- `reenio_find_reservation_by_code`: Find a reservation by code. Find a reservation by its reservation code, for example from a QR code at check-in.
- `reenio_get_reservations`: Get several reservations. Get the details of up to 100 reservations in one call.
- `reenio_list_customers`: List customers. List customers, one page at a time. For the next page, pass only nextPage.
- `reenio_get_customer`: Get a customer. Get one customer profile: contact details, address, custom fields, labels and note.
- `reenio_get_customer_credit`: Get customer credit. Get a customer's credit balance and its expiration.
- `reenio_list_payment_documents`: List payment documents. List invoices and receipts whose payment was completed in a period. Max 90 days per request. For the next page, pass only nextPage.
- `reenio_get_reservation_payment_documents`: Get payment documents for a reservation. List the payment documents (invoices, receipts) linked to one reservation.
- `reenio_list_resources`: List places, services and employees. List the reference data that reservations use: places, services, employees, resource combinations (place + service + employee) or capacity variants (for example adult and child). Changes rarely.
- `reenio_list_blocking_times`: List blocked times. List the time blocks in a period when reservations are not possible (recurring blocks are expanded into occurrences).
- `reenio_list_reviews`: List customer reviews. List customer reviews, one page at a time. For the next page, pass only nextPage.
- `reenio_search_coupon_code`: Search a coupon code. Find a discount code by its text. Returns the code id, which reenio\_redeem\_coupon\_code needs.

### Changes data (7)

- `reenio_set_reservation_state`: Change reservation state. Move a reservation to another state. Allowed states come from reenio\_get\_reservation (newStateOptions). Standard codes: 0 new, 1 confirmed, 2 cancelled, 3 did not take place, 4 took place, 5 no-show, 6 approved.
- `reenio_set_reservation_paid`: Mark reservation paid or unpaid. Set the paid flag of one reservation.
- `reenio_cancel_reservation`: Cancel a reservation. Cancel one reservation. A paid reservation cannot be cancelled (HTTP 405).
- `reenio_create_blocking_time`: Block a time. Block a time so reservations are not possible, for example to mirror an external calendar. Give the period and at least one of placeId, serviceId, employeeId or resourceId.
- `reenio_delete_blocking_time`: Delete a blocked time. Delete one blocked-time definition, so reservations are possible again.
- `reenio_update_customer`: Update customer details. Update the first name, last name, degree or note of one customer. Pass only the fields to change.
- `reenio_redeem_coupon_code`: Redeem a coupon code. Mark a discount code as used (check in the code). Use the code id from reenio\_search\_coupon\_code.

### Your UsefulAPI plan (4)

- `reenio_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `reenio_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the reenio tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `reenio_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for reenio (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `reenio_cancel_subscription`: Cancel the paid plan. Cancel every paid reenio subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run reenio\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with reenio in Claude or ChatGPT?

Check tomorrow's reservations. Look up a reservation from its check-in code. Review payment documents for the accountant. Change reservation states and paid flags. Block a time for training or an external calendar. See [what you can do](https://usefulapi.io/reenio/#uses) for the details.

### Is this an official reenio product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by reenio. The server calls the reenio API with your own reenio access, so it sees only the data that your account can see.

### How do I connect reenio to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **reenio by UsefulAPI** and the URL `https://reenio.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **reenio API key**. Then turn on **reenio by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http reenio https://reenio.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/reenio/#connect).

### How do I connect reenio to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **reenio by UsefulAPI** and the URL `https://reenio.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **reenio API key**. Then install **reenio by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted reenio MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **reenio API key**. See [Before you connect](https://usefulapi.io/reenio/#setup) for where to find it.

### Do I put my reenio key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **reenio API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my reenio credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the reenio API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in reenio.

### Can the AI change my reenio data?

Yes, if you approve it. 7 of the 22 reenio tools can create or change data. The other 15 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`reenio_usage_status` is free). They do not change the limits of the reenio API, which still apply. Each subscription covers this reenio server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `reenio_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `reenio_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `reenio_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a reenio tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `reenio_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [reenio MCP server page](https://usefulapi.io/reenio/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
