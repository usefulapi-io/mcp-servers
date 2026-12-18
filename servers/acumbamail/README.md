# Acumbamail MCP server

> Read subscriber lists, campaign stats and automations; add or unsubscribe subscribers in Acumbamail. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Acumbamail).

- Server URL: https://acumbamail.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/acumbamail/

## Connect Acumbamail to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Acumbamail by UsefulAPI, URL https://acumbamail.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Acumbamail%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Facumbamail.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http acumbamail https://acumbamail.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install acumbamail@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Acumbamail by UsefulAPI' https://acumbamail.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add acumbamail --url https://acumbamail.usefulapi.io/mcp`, then `codex mcp login acumbamail`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Acumbamail by UsefulAPI, URL https://acumbamail.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Acumbamail by UsefulAPI, URL https://acumbamail.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://acumbamail.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Acumbamail API auth token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Log in to Acumbamail and open the **API documentation** page: your auth token is shown there. It is unique to your account and is used only to call the API on your behalf.

## Example requests

- Which of our subscriber lists has the most subscribers, and how many unsubscribed last month?
- Show me the stats for the campaign we sent last week: how many people opened and clicked it.
- Add jane@example.com to our newsletter list with her first name.
- Which automations are running, and what are their step metrics?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Acumbamail server only.

## Tools (27)

### Read only (20)

- `acumbamail_get_lists`: List subscriber lists. List the subscriber lists in the account, with their ids and names. Good first call to find a list\_id. Vendor function: getLists.
- `acumbamail_get_list_stats`: Get list statistics. General data about one subscriber list (subscriber totals and similar counts). Vendor function: getListStats.
- `acumbamail_get_list_fields`: Get list fields. The fields of one list with their type and visibility. Vendor function: getListFields.
- `acumbamail_get_merge_fields`: Get merge fields. The merge fields of one list and the type of each. Use the field names with acumbamail\_add\_subscriber. Vendor function: getMergeFields.
- `acumbamail_get_list_segments`: Get list segments. The segments defined on one list. Vendor function: getListSegments.
- `acumbamail_get_list_forms`: Get list sign-up forms. The sign-up forms linked to one list. Vendor function: getForms.
- `acumbamail_get_list_webhook`: Get list webhook. The webhook configured on one list. Vendor function: getListWebhook.
- `acumbamail_get_subscribers`: List subscribers in a list. Subscribers of one list, with an optional integer status filter (vendor status codes). Vendor function: getSubscribers.
- `acumbamail_get_subscriber_details`: Get subscriber details. Advanced information about one subscriber in one list. Vendor function: getSubscriberDetails.
- `acumbamail_search_subscriber`: Search a subscriber across lists. The subscriber's data in each list that holds this email address. Vendor function: searchSubscriber.
- `acumbamail_get_inactive_subscribers`: List inactive subscribers. Subscribers who became inactive (unsubscribed, complained or hard bounced) between two dates. Vendor function: getInactiveSubscribers.
- `acumbamail_get_campaigns`: List campaigns. Name and identifiers of campaigns in the account, with optional date range, date field and status filters. Vendor function: getCampaigns.
- `acumbamail_get_campaign`: Get campaign basics. Basic information about one campaign. Vendor function: getCampaignBasicInformation.
- `acumbamail_get_campaign_clicks`: Get campaign clicks. Subscribers who clicked a campaign, with the click dates. Vendor function: getCampaignClicks.
- `acumbamail_get_campaign_openers`: Get campaign openers. Subscribers who opened a campaign, with the open dates. Vendor function: getCampaignOpeners.
- `acumbamail_get_automations`: List automations. Automations in the account with their metadata, optionally filtered by name. Vendor function: getAutomations.
- `acumbamail_get_automation`: Get automation details. One automation with its metadata and step metrics. Vendor function: getAutomation.
- `acumbamail_get_smtp_credits`: Get SMTP credits. The SMTP credits left in the account. Vendor function: getCreditsSMTP.
- `acumbamail_get_sms_credits`: Get SMS credits. The SMS credits left in the account. Vendor function: getCreditsSMS.
- `acumbamail_get_smtp_webhook`: Get SMTP webhook. The SMTP webhook configured on the account. Vendor function: getSMTPWebhook.

### Changes data (3)

- `acumbamail_create_list`: Create subscriber list. WRITE: create a new subscriber list. Only the name and sender\_email are required by this tool. Vendor function: createList.
- `acumbamail_add_subscriber`: Add subscriber to list. WRITE: add one subscriber to a list. merge\_fields keys are the list's field names (see acumbamail\_get\_merge\_fields). double\_optin 1 makes Acumbamail send the subscriber a confirmation email. update\_subscriber 1 asks Acumbamail to update an existing subscriber (the docs give no more detail). Vendor function: addSubscriber.
- `acumbamail_unsubscribe_subscriber`: Unsubscribe subscriber from list. WRITE: unsubscribe one subscriber from one list. The subscriber stops receiving that list's campaigns. Vendor function: unsubscribeSubscriber.

### Your UsefulAPI plan (4)

- `acumbamail_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `acumbamail_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Acumbamail tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `acumbamail_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Acumbamail (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `acumbamail_cancel_subscription`: Cancel the paid plan. Cancel every paid Acumbamail subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run acumbamail\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Acumbamail in Claude or ChatGPT?

Check a list's size and inactive subscribers. Review how a campaign performed. Find one subscriber across all lists. Check automations and sending credits. Add a subscriber with the list fields. See [what you can do](https://usefulapi.io/acumbamail/#uses) for the details.

### Is this an official Acumbamail product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Acumbamail. The server calls the Acumbamail API with your own Acumbamail access, so it sees only the data that your account can see.

### How do I connect Acumbamail to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Acumbamail by UsefulAPI** and the URL `https://acumbamail.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Acumbamail API auth token**. Then turn on **Acumbamail by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http acumbamail https://acumbamail.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/acumbamail/#connect).

### How do I connect Acumbamail to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Acumbamail by UsefulAPI** and the URL `https://acumbamail.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Acumbamail API auth token**. Then install **Acumbamail by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Acumbamail MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Acumbamail API auth token**. See [Before you connect](https://usefulapi.io/acumbamail/#setup) for where to find it.

### Do I put my Acumbamail key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Acumbamail API auth token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Acumbamail credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Acumbamail API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Acumbamail.

### Can the AI change my Acumbamail data?

Yes, if you approve it. 3 of the 23 Acumbamail tools can create or change data. The other 20 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`acumbamail_usage_status` is free). They do not change the limits of the Acumbamail API, which still apply. Each subscription covers this Acumbamail server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `acumbamail_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `acumbamail_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `acumbamail_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Acumbamail tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `acumbamail_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Acumbamail MCP server page](https://usefulapi.io/acumbamail/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
