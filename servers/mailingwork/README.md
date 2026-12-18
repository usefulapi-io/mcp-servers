# Mailingwork MCP server

> Read lists, recipients and e-mail stats; add, update recipients and start opt-outs in Mailingwork. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Mailingwork).

- Server URL: https://mailingwork.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/mailingwork/

## Connect Mailingwork to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Mailingwork by UsefulAPI, URL https://mailingwork.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Mailingwork%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fmailingwork.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http mailingwork https://mailingwork.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install mailingwork@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Mailingwork by UsefulAPI' https://mailingwork.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add mailingwork --url https://mailingwork.usefulapi.io/mcp`, then `codex mcp login mailingwork`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Mailingwork by UsefulAPI, URL https://mailingwork.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Mailingwork by UsefulAPI, URL https://mailingwork.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://mailingwork.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Mailingwork web service host**, **Mailingwork username** and **Mailingwork password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Mailingwork has no API key: its web service takes a user's login and password on every call. Ask Mailingwork support (service@mailingwork.de) to **enable the Webservice module** for your account, then create a **separate user** (Administration → Users) and give its role the Webservice right (Administration → User roles → Module/extras rights). Pick the host: `webservice.mailingwork.de`, or `webservice.sendnode.com` for a white-label account. Your password is stored encrypted and used only to call the Mailingwork web service on your behalf; it is never shown to anyone.

## Example requests

- Which subscriber lists do we have, and how many people are on each?
- Find the recipient with the e-mail max@example.com and show their fields.
- Show the statistics of our last e-mail: opens, clicks and bounces.
- Add jane@example.com to list 12 with her first name Jane.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Mailingwork server only.

## Tools (17)

### Read only (9)

- `mailingwork_list_lists`: List subscriber lists. List the subscriber lists (id, name, description) of the account. Web service method getlists.
- `mailingwork_list_fields`: List subscriber fields. List the subscriber fields of the account with their ids. Field values in the create and update tools are keyed by these ids. Web service method getfields.
- `mailingwork_get_recipients`: List recipients. List subscribers (recipients), optionally filtered by list, target group or creation date. Returns 250 by default; use start and limit to page. Field values come back as field\_\<id\>. Web service method getrecipients.
- `mailingwork_get_recipient`: Get a recipient. Get one recipient by id: its field values (field\_\<id\>), creation and update times. Web service method getrecipientbyid.
- `mailingwork_find_recipient`: Find a recipient by e-mail. Find a recipient by e-mail address. Returns the id and, when the id is found, the recipient's data. Web service methods getrecipientidbyemail and getrecipientbyid.
- `mailingwork_list_mailings`: List e-mails. List the e-mails (mailings) of the account, optionally by status, type or activation date. Web service method getmailings.
- `mailingwork_get_mailing`: Get an e-mail. Get one e-mail (mailing) by id: its data and status. Web service method getemailbyid.
- `mailingwork_get_mailing_statistics`: Get e-mail statistics. Get the statistics (sent, opened, clicked and similar counts) of one e-mail. Web service method getstatisticbyemailid.
- `mailingwork_get_campaign_status`: Get campaign status. Get the status of one campaign: whether it is drafted, active, paused or done. Web service method getcampaignstatus.

### Changes data (4)

- `mailingwork_create_recipient`: Add a recipient. Add a new subscriber to one list. Field values are keyed by field id. Returns the new recipient id. Web service method createrecipient.
- `mailingwork_update_recipient`: Update a recipient. Change field values of one recipient and, optionally, its list membership (lists maps a list id to "1" to add or "0" to remove). Web service method updaterecipientbyid.
- `mailingwork_optout_recipient`: Opt out a recipient. Start the opt-out process for one recipient with an opt-out setup of the account. A success means the process started; it does not confirm the recipient has stopped receiving mail. Web service method optoutrecipientbyid.
- `mailingwork_send_email_to_recipient`: Send an e-mail to one recipient. Send one campaign e-mail to one recipient now. This cannot be undone. It sends to one person only; mass sends are not offered here. Web service method sendemailbyidandrecipientid.

### Your UsefulAPI plan (4)

- `mailingwork_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `mailingwork_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Mailingwork tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `mailingwork_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Mailingwork (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `mailingwork_cancel_subscription`: Cancel the paid plan. Cancel every paid Mailingwork subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run mailingwork\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Mailingwork in Claude or ChatGPT?

Check the results of the last e-mail. Look up a subscriber by e-mail address. Review the lists and the recipients of one list. Add a subscriber to a list. Opt out a subscriber on request. See [what you can do](https://usefulapi.io/mailingwork/#uses) for the details.

### Is this an official Mailingwork product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Mailingwork. The server calls the Mailingwork API with your own Mailingwork access, so it sees only the data that your account can see.

### How do I connect Mailingwork to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Mailingwork by UsefulAPI** and the URL `https://mailingwork.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Mailingwork web service host**, **Mailingwork username** and **Mailingwork password**. Then turn on **Mailingwork by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http mailingwork https://mailingwork.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/mailingwork/#connect).

### How do I connect Mailingwork to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Mailingwork by UsefulAPI** and the URL `https://mailingwork.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Mailingwork web service host**, **Mailingwork username** and **Mailingwork password**. Then install **Mailingwork by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Mailingwork MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Mailingwork web service host**, **Mailingwork username** and **Mailingwork password**. See [Before you connect](https://usefulapi.io/mailingwork/#setup) for where to find them.

### Do I put my Mailingwork key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Mailingwork web service host**, **Mailingwork username** and **Mailingwork password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Mailingwork credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Mailingwork API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Mailingwork.

### Can the AI change my Mailingwork data?

Yes, if you approve it. 4 of the 13 Mailingwork tools can create or change data. The other 9 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`mailingwork_usage_status` is free). They do not change the limits of the Mailingwork API, which still apply. Each subscription covers this Mailingwork server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `mailingwork_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `mailingwork_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `mailingwork_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Mailingwork tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `mailingwork_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Mailingwork MCP server page](https://usefulapi.io/mailingwork/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
