# bunny.net MCP server

> Inspect pull zones, storage, DNS and video libraries on bunny.net, and purge caches. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by bunny.net).

- Server URL: https://bunny-net.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/bunny-net/

## Connect bunny.net to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name bunny.net by UsefulAPI, URL https://bunny-net.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=bunny.net%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fbunny-net.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http bunny-net https://bunny-net.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install bunny-net@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'bunny.net by UsefulAPI' https://bunny-net.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add bunny-net --url https://bunny-net.usefulapi.io/mcp`, then `codex mcp login bunny-net`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name bunny.net by UsefulAPI, URL https://bunny-net.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name bunny.net by UsefulAPI, URL https://bunny-net.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://bunny-net.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Bunny.net account API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it at [dash.bunny.net](https://dash.bunny.net) → **Account settings → API key**. Use the account-level key — not a storage zone password or a Stream library API key. Your key is used only to call the bunny.net API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- How much CDN bandwidth did we use this month, and what are the charges so far?
- What DNS records exist for my main domain?
- Show who changed what in my account yesterday.
- Purge the cache for my main website pull zone.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this bunny.net server only.

## Tools (35)

### Read only (16)

- `bunny_list_pull_zones`: List pull zones. List the CDN pull zones on the account. By default returns a compact view per zone (id, name, origin URL, enabled/suspended, hostnames, linked storage zone, bandwidth and charges this month); set full=true for every setting.
- `bunny_get_pull_zone`: Get a pull zone. Fetch one pull zone with all its settings: origin, hostnames, caching, security, edge rules (with their GUIDs, needed by bunny\_set\_edge\_rule\_enabled), blocked IPs, limits and usage. Secrets (token-auth key, AWS signing secret, certificate private keys) are redacted.
- `bunny_list_storage_zones`: List storage zones. List the edge storage zones on the account: region, replication regions, storage used, file count, tier and connected pull zones. Storage passwords are redacted.
- `bunny_get_storage_zone`: Get a storage zone. Fetch one edge storage zone: hostname, region, replication, storage used, files stored, 404 handling and connected pull zones. Storage passwords are redacted.
- `bunny_get_storage_zone_statistics`: Get storage zone statistics. Daily charts of storage used and file count for one storage zone.
- `bunny_list_storage_files`: List files in a storage zone. List the files and folders in one folder of an Edge Storage zone: name, folder or file, size, SHA-256 and dates. Omit folder for the zone root. The zone's read-only password is read from the account for this call and never shown.
- `bunny_list_dns_zones`: List DNS zones. List the DNS zones hosted on bunny.net, with nameserver detection, DNSSEC and logging status.
- `bunny_get_dns_zone`: Get a DNS zone. Fetch one DNS zone with its settings and records.
- `bunny_list_dns_records`: List DNS records. List the records in one DNS zone, optionally filtered by type or search term. Record Type comes back as bunny.net's integer code (0=A, 1=AAAA, 2=CNAME, 3=TXT, 4=MX, 5=Redirect, 6=Flatten, 7=PullZone, 8=SRV, 9=CAA, 10=PTR, 11=Script, 12=NS, 13=SVCB, 14=HTTPS, 15=TLSA).
- `bunny_export_dns_zone`: Export a DNS zone. Export one DNS zone as a BIND zone file (plain text) — handy for review, diffing or backup before a change.
- `bunny_list_video_libraries`: List video libraries. List the Stream video libraries: video count, storage and traffic usage, linked pull/storage zones and player/encoding settings. Library API keys are redacted.
- `bunny_get_video_library`: Get a video library. Fetch one Stream video library with its full configuration (resolutions, DRM, referrer rules, transcribing, watermark). Library API keys are redacted.
- `bunny_get_statistics`: Get CDN statistics. CDN traffic statistics for the account or one pull zone: total bandwidth, origin traffic, requests served, cache hit rate and average origin response time, plus optional charts (bandwidth, requests, origin traffic, response times, 3xx/4xx/5xx errors, geographic distribution).
- `bunny_list_regions`: List edge regions. List bunny.net's edge regions with their IDs, codes, location and per-GB traffic price. A cheap way to confirm the API key works.
- `bunny_get_billing`: Get billing details. The account balance, this month's charges broken down by product (traffic per continent, storage, DNS, Stream, scripting, Shield, ...) and recent billing records. Payment-method tokens are redacted.
- `bunny_get_audit_log`: Get the audit log. Who changed what on one day: the account audit log (timestamp, product, resource, action, actor and a diff). Paginate with continuation\_token.

### Changes data (15)

- `bunny_purge_pull_zone_cache`: Purge a pull zone's cache. WRITE. Purge the cached content of one pull zone — everything, or only files carrying a cache tag. Nothing is lost (the CDN refetches from the origin) but the origin takes the refill load.
- `bunny_purge_url`: Purge a URL from cache. WRITE. Purge one URL from the CDN cache. A URL ending in '/' purges everything under it unless exact\_path is true; a '\*' wildcard is also accepted. The CDN refetches from the origin.
- `bunny_add_dns_record`: Add a DNS record. WRITE. Add a record to a DNS zone. Takes effect on live DNS.
- `bunny_update_dns_record`: Update a DNS record. WRITE. Update an existing DNS record. Takes effect on live DNS. Read the record first with bunny\_list\_dns\_records and pass its type, name and value along with any other fields you want to keep or change.
- `bunny_set_edge_rule_enabled`: Enable or disable an edge rule. WRITE. Turn one edge rule on a pull zone on or off (reversible — the rule is kept). Get the rule's GUID from bunny\_get\_pull\_zone (EdgeRules\[\].Guid).
- `bunny_add_blocked_ip`: Block an IP on a pull zone. WRITE. Block an IP address from a pull zone (undo with bunny\_remove\_blocked\_ip).
- `bunny_remove_blocked_ip`: Unblock an IP on a pull zone. WRITE. Remove an IP address from a pull zone's block list.
- `bunny_create_pull_zone`: Create a pull zone. WRITE. Create a CDN pull zone that serves content from one origin URL. Ask the user before calling this. The zone gets the default hostname \<name\>.b-cdn.net. Custom hostnames are not added by this tool: add them in the bunny.net dashboard.
- `bunny_create_stream_video`: Create a Stream video. WRITE. Create an empty video object in a Stream library, with a title and an optional collection. This tool does not upload the video file. Ask the user before calling this.
- `bunny_set_stream_thumbnail`: Set a Stream video thumbnail. WRITE. Replace the thumbnail of one Stream video with one of its auto-generated frames, or with an image from an https URL that bunny.net fetches. Ask the user before calling this.
- `bunny_create_stream_collection`: Create a Stream collection. WRITE. Create a collection in a Stream library to group videos. Ask the user before calling this.
- `bunny_add_stream_caption`: Add a caption track to a Stream video. WRITE. Add a caption (subtitle) track in one language to a Stream video, from WebVTT or SRT text. A track that already exists for that language code is replaced. Ask the user before calling this.
- `bunny_add_pull_zone_hostname`: Add a custom hostname to a pull zone. WRITE. Add a custom hostname (for example cdn.example.com) to a pull zone, so the CDN answers for it. Point the hostname's DNS (a CNAME to \<zone\>.b-cdn.net) at the zone; SSL for it is set up in the bunny.net dashboard. Existing hostnames are not changed. Ask the user before calling this.
- `bunny_upload_storage_file`: Upload a new file to a storage zone. WRITE. Upload a NEW file to an Edge Storage zone, from text (up to 1,000,000 characters) or base64 (up to 2 MiB decoded). Missing folders are created. An existing file is not overwritten: the folder is checked first and the call is refused (bunny.net has no atomic create, so two uploads of one name at the same moment can still collide), and replacing a file means bunny\_delete\_storage\_file first. bunny.net checks the upload against its SHA-256. Ask the user before calling this.
- `bunny_delete_storage_file`: Delete a file from a storage zone. WRITE. CANNOT BE UNDONE: delete ONE file from an Edge Storage zone. Folders are refused (bunny.net deletes everything under a folder). The file must exist in the listing of its folder. Any page or app that links to the file breaks, so show the user the file (bunny\_list\_storage\_files) and ask before calling this.

### Your UsefulAPI plan (4)

- `bunny_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `bunny_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the bunny.net tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `bunny_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for bunny.net (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `bunny_cancel_subscription`: Cancel the paid plan. Cancel every paid bunny.net subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run bunny\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with bunny.net in Claude or ChatGPT?

Check CDN traffic and this month's charges. Review pull zones, storage zones and video libraries. Read DNS records or export a zone for backup. See who changed what in your account. Purge cache, add DNS records or block IPs. See [what you can do](https://usefulapi.io/bunny-net/#uses) for the details.

### Is this an official bunny.net product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by bunny.net. The server calls the bunny.net API with your own bunny.net access, so it sees only the data that your account can see.

### How do I connect bunny.net to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **bunny.net by UsefulAPI** and the URL `https://bunny-net.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Bunny.net account API key**. Then turn on **bunny.net by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http bunny-net https://bunny-net.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/bunny-net/#connect).

### How do I connect bunny.net to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **bunny.net by UsefulAPI** and the URL `https://bunny-net.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Bunny.net account API key**. Then install **bunny.net by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted bunny.net MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Bunny.net account API key**. See [Before you connect](https://usefulapi.io/bunny-net/#setup) for where to find it.

### Do I put my bunny.net key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Bunny.net account API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my bunny.net credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the bunny.net API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in bunny.net.

### Can the AI change my bunny.net data?

Yes, if you approve it. 15 of the 31 bunny.net tools can create or change data. The other 16 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`bunny_usage_status` is free). They do not change the limits of the bunny.net API, which still apply. Each subscription covers this bunny.net server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `bunny_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `bunny_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `bunny_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a bunny.net tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `bunny_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [bunny.net MCP server page](https://usefulapi.io/bunny-net/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
