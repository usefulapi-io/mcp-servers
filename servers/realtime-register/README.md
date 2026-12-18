# Realtime Register MCP server

> Check domains, read domains and DNS zones, and update DNS zone records in Realtime Register. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Realtime Register).

- Server URL: https://realtime-register.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/realtime-register/

## Connect Realtime Register to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Realtime Register by UsefulAPI, URL https://realtime-register.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Realtime%20Register%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Frealtime-register.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http realtime-register https://realtime-register.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install realtime-register@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Realtime Register by UsefulAPI' https://realtime-register.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add realtime-register --url https://realtime-register.usefulapi.io/mcp`, then `codex mcp login realtime-register`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Realtime Register by UsefulAPI, URL https://realtime-register.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Realtime Register by UsefulAPI, URL https://realtime-register.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://realtime-register.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Realtime Register API key** and **Customer handle**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the key on your Realtime Register profile page (an administrator can also create it under **Account details → Users**). The key is shown only once. The customer handle is the account name the API uses in its paths. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Is example.com still available to register, and what does it cost?
- List the domains in our account that expire in the next 60 days.
- Show the DNS records of our main domain.
- How much prepaid credit is left on our account?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Realtime Register server only.

## Tools (18)

### Read only (13)

- `realtimeregister_check_domain`: Check a domain. Check whether a domain name is available to register, with its price if it is premium. Check one name per call and wait at least one second before the next call (vendor acceptable use policy).
- `realtimeregister_list_domains`: List domains. List the domains in the customer account, with expiry dates, name servers and status. Use limit and offset to page through them.
- `realtimeregister_get_domain`: Get a domain. Get one domain in the customer account: registrant, contacts, name servers, status, expiry and auto-renew settings.
- `realtimeregister_get_domain_zone`: Get a domain's DNS zone. Get the DNS zone that belongs to a domain, with its records and SOA settings.
- `realtimeregister_list_dns_zones`: List DNS zones. List the DNS zones in the customer account. Use limit and offset to page through them.
- `realtimeregister_get_dns_zone`: Get a DNS zone. Get one DNS zone by id, with its records and SOA settings. Read the zone before any update.
- `realtimeregister_list_contacts`: List contacts. List the contacts (registrant and admin records) of the customer account.
- `realtimeregister_get_contact`: Get a contact. Get one contact by handle.
- `realtimeregister_list_hosts`: List hosts. List the host objects (name servers with glue addresses) in the customer account.
- `realtimeregister_get_host`: Get a host. Get one host object by its name, such as ns1.example.com.
- `realtimeregister_get_credit`: Get the account credit. Get the prepaid credit balance of the customer account. Domain orders are paid from this balance.
- `realtimeregister_get_process`: Get a process. Get the status of an asynchronous process, such as a domain update or a DNS zone change. Use the id from a write call's response.
- `realtimeregister_get_tld_info`: Get TLD information. Get the registry metadata for a TLD, such as its rules and the fields it requires.

### Changes data (1)

- `realtimeregister_update_dns_zone`: Update a DNS zone. Change the SOA settings, name servers or records of a DNS zone. Read the zone first with realtimeregister\_get\_dns\_zone and send only the fields you change. Changes reach the public internet after DNS caches expire. Send writes one at a time, at least one second apart (vendor acceptable use policy). Returns the process id to poll with realtimeregister\_get\_process.

### Your UsefulAPI plan (4)

- `realtimeregister_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `realtimeregister_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Realtime Register tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `realtimeregister_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Realtime Register (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `realtimeregister_cancel_subscription`: Cancel the paid plan. Cancel every paid Realtime Register subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run realtimeregister\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Realtime Register in Claude or ChatGPT?

Check whether a domain name is available. Review domains and their expiry dates. Read the DNS zone of a domain. Check the prepaid credit and name servers. Change the records of a DNS zone. See [what you can do](https://usefulapi.io/realtime-register/#uses) for the details.

### Is this an official Realtime Register product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Realtime Register. The server calls the Realtime Register API with your own Realtime Register access, so it sees only the data that your account can see.

### How do I connect Realtime Register to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Realtime Register by UsefulAPI** and the URL `https://realtime-register.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Realtime Register API key** and **Customer handle**. Then turn on **Realtime Register by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http realtime-register https://realtime-register.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/realtime-register/#connect).

### How do I connect Realtime Register to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Realtime Register by UsefulAPI** and the URL `https://realtime-register.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Realtime Register API key** and **Customer handle**. Then install **Realtime Register by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Realtime Register MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Realtime Register API key** and **Customer handle**. See [Before you connect](https://usefulapi.io/realtime-register/#setup) for where to find them.

### Do I put my Realtime Register key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Realtime Register API key** and **Customer handle**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Realtime Register credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Realtime Register API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Realtime Register.

### Can the AI change my Realtime Register data?

Yes, if you approve it. 1 of the 14 Realtime Register tools can create or change data. The other 13 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`realtimeregister_usage_status` is free). They do not change the limits of the Realtime Register API, which still apply. Each subscription covers this Realtime Register server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `realtimeregister_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `realtimeregister_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `realtimeregister_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Realtime Register tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `realtimeregister_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Realtime Register MCP server page](https://usefulapi.io/realtime-register/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
