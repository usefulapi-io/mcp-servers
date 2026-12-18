# Findymail MCP server

> Find work emails and phones, verify addresses, search leads and read credits in Findymail. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Findymail).

- Server URL: https://findymail.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/findymail/

## Connect Findymail to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Findymail by UsefulAPI, URL https://findymail.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Findymail%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ffindymail.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http findymail https://findymail.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install findymail@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Findymail by UsefulAPI' https://findymail.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add findymail --url https://findymail.usefulapi.io/mcp`, then `codex mcp login findymail`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Findymail by UsefulAPI, URL https://findymail.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Findymail by UsefulAPI, URL https://findymail.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://findymail.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Findymail API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Findymail → **API** page (dashboard). The key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Find the work email for Jane Smith at acme.com.
- Verify these three email addresses before I import them.
- How many finder credits do we have left this month?
- Start an Intellimatch search for SaaS companies in the US with 50 to 200 staff, then show the results.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Findymail server only.

## Tools (24)

### Read only (11)

- `findymail_get_credits`: Get remaining credits. Get the remaining credit balance of the team. Use type 'finder' (default) or 'verifier'. On usage-based plans the response has has\_capacity instead of credits.
- `findymail_get_usage`: Get credit usage. Get daily or monthly credit usage (finder and verifier) for the account over a date range. Defaults to the last 30 days.
- `findymail_list_contact_lists`: List contact lists. List the contact lists the account owns or can see (with id, name, and sharing flags). Use the id with findymail\_list\_contacts.
- `findymail_list_contacts`: List saved contacts. List the contacts saved in one contact list (name, email, LinkedIn URL, company, job title). Use list\_id 0 (default) for all saved contacts.
- `findymail_list_exclusion_lists`: List exclusion lists. List the exclusion lists the account owns or shares with its team. An exclusion list holds domains that Intellimatch searches skip.
- `findymail_list_excluded_domains`: List excluded domains. List the excluded domains of the global exclusion list, or of one list when list\_id is set. Supports a text query and pagination.
- `findymail_list_signal_monitors`: List signal monitors. List the signal monitors (keyword, new-hire, job-change, and post-engagement watches) with their match counts.
- `findymail_list_signals`: List intent signals. List detected signals (keyword mentions, new hires, job changes, post engagements) with contact and company data. Filter by type, monitor, date range, or relevance score.
- `findymail_get_signal`: Get an intent signal. Get one signal by id, with its contact, company, and the monitors that matched it.
- `findymail_get_intellimatch_status`: Get Intellimatch search status. Check whether an Intellimatch search (from findymail\_search\_leads) is done. Status is one of success, processing, pending, failed, or not\_found. Free.
- `findymail_get_intellimatch_results`: Get Intellimatch search results. Read one page of companies and contacts from a finished Intellimatch search. Call findymail\_get\_intellimatch\_status first and wait for success. Free.

### Changes data (9)

- `findymail_find_email_by_name`: Find an email from a name. Find a work email for a person from their full name and the company domain. Spends credits when it finds a result.
- `findymail_verify_email`: Verify an email address. Check whether an email address is valid and deliverable. Spends one verifier credit per check, whatever the result.
- `findymail_find_phone`: Find a phone number. Find a phone number for a person from their LinkedIn business profile URL. Costs 10 finder credits when a number is found. EU citizens get no result.
- `findymail_find_employees`: Find employees at a company. Find people with given job titles at a company website. Returns names and LinkedIn URLs, not emails. Costs 1 finder credit per employee returned.
- `findymail_get_company`: Get company information. Look up a company by LinkedIn company URL, domain, or name. Give at least one. Costs 1 finder credit when the company is found.
- `findymail_reverse_email_lookup`: Find a business profile from an email. Find the business profile behind an email address (work or personal). Costs 1 finder credit when a profile is found, and 1 more when with\_profile is true and data is returned.
- `findymail_search_leads`: Start an Intellimatch lead search. Start a plain-language company and contact search. Returns a hash at once. Then poll findymail\_get\_intellimatch\_status and read findymail\_get\_intellimatch\_results. Credits are charged by the search itself.
- `findymail_create_contact_list`: Create a contact list. Create a new, empty contact list to store saved contacts.
- `findymail_add_excluded_domains`: Add excluded domains. Add domains to the global exclusion list, or to one exclusion list when list\_id is set, so Intellimatch searches skip them. Adding the same domain again does no harm.

### Your UsefulAPI plan (4)

- `findymail_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `findymail_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Findymail tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `findymail_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Findymail (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `findymail_cancel_subscription`: Cancel the paid plan. Cancel every paid Findymail subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run findymail\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Findymail in Claude or ChatGPT?

Find a work email from a name. Verify addresses before an import. Run a lead search in plain language. Track credit use for the month. Review intent signals from your monitors. See [what you can do](https://usefulapi.io/findymail/#uses) for the details.

### Is this an official Findymail product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Findymail. The server calls the Findymail API with your own Findymail access, so it sees only the data that your account can see.

### How do I connect Findymail to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Findymail by UsefulAPI** and the URL `https://findymail.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Findymail API key**. Then turn on **Findymail by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http findymail https://findymail.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/findymail/#connect).

### How do I connect Findymail to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Findymail by UsefulAPI** and the URL `https://findymail.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Findymail API key**. Then install **Findymail by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Findymail MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Findymail API key**. See [Before you connect](https://usefulapi.io/findymail/#setup) for where to find it.

### Do I put my Findymail key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Findymail API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Findymail credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Findymail API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Findymail.

### Can the AI change my Findymail data?

Yes, if you approve it. 9 of the 20 Findymail tools can create or change data. The other 11 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`findymail_usage_status` is free). They do not change the limits of the Findymail API, which still apply. Each subscription covers this Findymail server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `findymail_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `findymail_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `findymail_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Findymail tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `findymail_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Findymail MCP server page](https://usefulapi.io/findymail/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
