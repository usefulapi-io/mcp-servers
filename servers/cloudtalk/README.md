# CloudTalk MCP server

> Read calls, contacts and agent groups; create or update contacts and add tags in CloudTalk. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by CloudTalk).

- Server URL: https://cloudtalk.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/cloudtalk/

## Connect CloudTalk to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name CloudTalk by UsefulAPI, URL https://cloudtalk.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=CloudTalk%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fcloudtalk.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http cloudtalk https://cloudtalk.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install cloudtalk@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'CloudTalk by UsefulAPI' https://cloudtalk.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add cloudtalk --url https://cloudtalk.usefulapi.io/mcp`, then `codex mcp login cloudtalk`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name CloudTalk by UsefulAPI, URL https://cloudtalk.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name CloudTalk by UsefulAPI, URL https://cloudtalk.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://cloudtalk.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **CloudTalk API Access Key ID** and **CloudTalk API Access Key Secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the pair in CloudTalk → **Account → Settings → API Keys**. Only an Administrator can create it; CloudTalk shows the secret once. The pair is used only to call the CloudTalk API on your behalf and is never shown to anyone.

## Example requests

- Which calls were missed yesterday, and who called back?
- Show the contact Jane Doe and her open tags.
- Which agents are on a call right now, and which groups are waiting?
- Create a contact for Acme s.r.o. with the phone +420777123456 and tag it as VIP.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this CloudTalk server only.

## Tools (25)

### Read only (17)

- `cloudtalk_list_calls`: List calls. List call history, newest first, with filters by date range, agent extension, contact, call type or status.
- `cloudtalk_get_call`: Get call details. Get the details of one call: parties, times, duration, agent and outcome.
- `cloudtalk_list_call_tags`: List call tags. List the call tags an agent can add to calls, optionally for one direction or one user or group.
- `cloudtalk_list_call_tags_for_call`: List a call's tags. List the call tags assigned to one call.
- `cloudtalk_get_group_statistics`: Get real-time group statistics. Read live call statistics per agent group right now (waiting, answered, missed, agents online).
- `cloudtalk_list_contacts`: List and search contacts. List or search contacts and leads, with their numbers, emails, tags and custom fields. Use customField and customFieldValue for an exact match on your own key.
- `cloudtalk_get_contact`: Get a contact. Get one contact or lead by id, with every number, email, tag and custom field.
- `cloudtalk_list_contact_tags`: List contact tags. List the contact tags in the account, optionally filtered by name.
- `cloudtalk_list_contact_fields`: List contact fields. List the custom contact fields defined in the account, with their names for contact writes and searches.
- `cloudtalk_list_agents`: List agents. List the agents (users) in the account with extension, group and assigned number.
- `cloudtalk_list_groups`: List groups. List the agent groups (queues) in the account.
- `cloudtalk_list_numbers`: List numbers. List the phone numbers on the account, with their routing (group, agent, conference room or fax) and whether they are free.
- `cloudtalk_list_blacklist`: List blacklist. List the numbers on the inbound or outbound call blacklist.
- `cloudtalk_list_user_statuses`: List user statuses. List what each user is doing right now (online, idle, offline, on a call, or after-call work).
- `cloudtalk_get_user_status`: Get a user's status. Get what one user is doing right now.
- `cloudtalk_list_dialer_campaigns`: List dialer campaigns. List AI Sales Dialer campaigns, filtered by lifecycle status or dialing mode.
- `cloudtalk_get_dialer_campaign_statistics`: Get campaign statistics. Get the statistics of one dialer campaign, all time or for a date window (give both dateFrom and dateTo).

### Changes data (4)

- `cloudtalk_add_call_tags`: Add tags to a call. Add call tags to one call. Tags already on the call are ignored, so a repeat call changes nothing.
- `cloudtalk_create_contact`: Create a contact. Create a contact or lead. Invalid phones or emails are rejected, not dropped. matchBy phone/email/emailOrPhone updates an existing match instead of creating a duplicate.
- `cloudtalk_update_contact`: Update a contact. Change fields of one contact. phones and emails replace the whole list. customFields merge by key; a key set to null is removed.
- `cloudtalk_add_contact_tags`: Add tags to a contact. Add existing contact tags to one contact. Tags already on the contact are kept.

### Your UsefulAPI plan (4)

- `cloudtalk_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `cloudtalk_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the CloudTalk tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `cloudtalk_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for CloudTalk (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `cloudtalk_cancel_subscription`: Cancel the paid plan. Cancel every paid CloudTalk subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run cloudtalk\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with CloudTalk in Claude or ChatGPT?

Review missed and recent calls. See which agents are busy now. Find a contact and read its tags. Create a contact and tag it. Tag a call after it ends. Check AI Sales Dialer results. See [what you can do](https://usefulapi.io/cloudtalk/#uses) for the details.

### Is this an official CloudTalk product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by CloudTalk. The server calls the CloudTalk API with your own CloudTalk access, so it sees only the data that your account can see.

### How do I connect CloudTalk to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **CloudTalk by UsefulAPI** and the URL `https://cloudtalk.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **CloudTalk API Access Key ID** and **CloudTalk API Access Key Secret**. Then turn on **CloudTalk by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http cloudtalk https://cloudtalk.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/cloudtalk/#connect).

### How do I connect CloudTalk to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **CloudTalk by UsefulAPI** and the URL `https://cloudtalk.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **CloudTalk API Access Key ID** and **CloudTalk API Access Key Secret**. Then install **CloudTalk by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted CloudTalk MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **CloudTalk API Access Key ID** and **CloudTalk API Access Key Secret**. See [Before you connect](https://usefulapi.io/cloudtalk/#setup) for where to find them.

### Do I put my CloudTalk key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **CloudTalk API Access Key ID** and **CloudTalk API Access Key Secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my CloudTalk credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the CloudTalk API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in CloudTalk.

### Can the AI change my CloudTalk data?

Yes, if you approve it. 4 of the 21 CloudTalk tools can create or change data. The other 17 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`cloudtalk_usage_status` is free). They do not change the limits of the CloudTalk API, which still apply. Each subscription covers this CloudTalk server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `cloudtalk_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `cloudtalk_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `cloudtalk_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a CloudTalk tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `cloudtalk_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [CloudTalk MCP server page](https://usefulapi.io/cloudtalk/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
