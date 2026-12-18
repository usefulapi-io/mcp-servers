# Cloudflare MCP server

> Read zones, DNS, Workers, storage and audit logs; change DNS records and purge cache in Cloudflare. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Cloudflare).

- Server URL: https://cloudflare.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/cloudflare/

## Connect Cloudflare to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Cloudflare by UsefulAPI, URL https://cloudflare.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Cloudflare%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fcloudflare.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http cloudflare https://cloudflare.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install cloudflare@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Cloudflare by UsefulAPI' https://cloudflare.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add cloudflare --url https://cloudflare.usefulapi.io/mcp`, then `codex mcp login cloudflare`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Cloudflare by UsefulAPI, URL https://cloudflare.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Cloudflare by UsefulAPI, URL https://cloudflare.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://cloudflare.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Cloudflare API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Cloudflare → **My Profile → API Tokens**. Give it only the permissions you need (for example Zone: Read and DNS: Edit). Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which DNS records point at our old server, and what are their TTLs?
- List all zones in our account and show which ones are not active yet.
- Purge the cache for our product page and its images.
- Which Workers and KV namespaces do we have, and when were the Workers last changed?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Cloudflare server only.

## Tools (24)

### Read only (17)

- `cloudflare_verify_token`: Verify the API token. Check that the configured API token is active and show its id and status. Cheap first call to confirm the connection.
- `cloudflare_list_accounts`: List accounts. List the Cloudflare accounts this token can access, with their ids and names. Use the id as account\_id in the account tools.
- `cloudflare_list_account_members`: List account members. List the members of an account with their status and roles.
- `cloudflare_list_audit_logs`: List audit logs. List account audit log entries (who changed what and when), filterable by time range, action type and actor email.
- `cloudflare_list_zones`: List zones. List DNS zones (domains) in the token's accounts, with status, plan and name servers. Use the id as zone\_id in the zone tools.
- `cloudflare_get_zone`: Get a zone. Get one zone with its status, plan, name servers and activation state.
- `cloudflare_list_dns_records`: List DNS records. List DNS records of a zone, filterable by type and name. Each record has its id, type, name, content, TTL and proxy state.
- `cloudflare_get_dns_record`: Get a DNS record. Get one DNS record by id, with its type, name, content, TTL, proxy state and comment.
- `cloudflare_list_workers`: List Workers. List the Worker scripts deployed in an account, with their names and last-modified times.
- `cloudflare_list_kv_namespaces`: List KV namespaces. List Workers KV namespaces in an account, with their ids and titles.
- `cloudflare_list_kv_keys`: List KV keys. List key names in a Workers KV namespace (names only, not values). Use cursor from the result for the next page.
- `cloudflare_list_d1_databases`: List D1 databases. List D1 SQL databases in an account, with their ids, names and regions.
- `cloudflare_list_r2_buckets`: List R2 buckets. List R2 object storage buckets in an account, with names, locations and creation times.
- `cloudflare_list_pages_projects`: List Pages projects. List Cloudflare Pages projects in an account, with their latest deployment and domains.
- `cloudflare_list_tunnels`: List Tunnels. List Cloudflare Tunnels (cloudflared) in an account, with their status and connection state.
- `cloudflare_list_access_apps`: List Access applications. List Cloudflare Access applications (Zero Trust protected apps) in an account, with their domains and session settings.
- `cloudflare_list_queues`: List Queues. List Cloudflare Queues in an account, with their ids, names and creation times.

### Changes data (3)

- `cloudflare_create_dns_record`: Create a DNS record. Create a DNS record in a zone. This changes live DNS: the new record takes effect for visitors after the TTL.
- `cloudflare_update_dns_record`: Update a DNS record. Change fields of an existing DNS record (for example its content, TTL or proxy state). This changes live DNS. Only the fields you pass change.
- `cloudflare_purge_cache`: Purge the cache. Remove cached files from Cloudflare's edge for a zone: all files, or only the listed URLs. Visitors then fetch fresh content from the origin.

### Your UsefulAPI plan (4)

- `cloudflare_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `cloudflare_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Cloudflare tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `cloudflare_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Cloudflare (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `cloudflare_cancel_subscription`: Cancel the paid plan. Cancel every paid Cloudflare subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run cloudflare\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Cloudflare in Claude or ChatGPT?

Find DNS records and their TTLs. List Workers, KV and R2 resources. Review audit log entries and account members. Add a DNS record to a zone. Purge cached files after a release. See [what you can do](https://usefulapi.io/cloudflare/#uses) for the details.

### Is this an official Cloudflare product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Cloudflare. The server calls the Cloudflare API with your own Cloudflare access, so it sees only the data that your account can see.

### How do I connect Cloudflare to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Cloudflare by UsefulAPI** and the URL `https://cloudflare.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Cloudflare API token**. Then turn on **Cloudflare by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http cloudflare https://cloudflare.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/cloudflare/#connect).

### How do I connect Cloudflare to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Cloudflare by UsefulAPI** and the URL `https://cloudflare.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Cloudflare API token**. Then install **Cloudflare by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Cloudflare MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Cloudflare API token**. See [Before you connect](https://usefulapi.io/cloudflare/#setup) for where to find it.

### Do I put my Cloudflare key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Cloudflare API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Cloudflare credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Cloudflare API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Cloudflare.

### Can the AI change my Cloudflare data?

Yes, if you approve it. 3 of the 20 Cloudflare tools can create or change data. The other 17 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`cloudflare_usage_status` is free). They do not change the limits of the Cloudflare API, which still apply. Each subscription covers this Cloudflare server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `cloudflare_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `cloudflare_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `cloudflare_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Cloudflare tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `cloudflare_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Cloudflare MCP server page](https://usefulapi.io/cloudflare/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
