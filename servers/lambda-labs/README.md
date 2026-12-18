# Lambda Labs MCP server

> Read GPU instances, types, images, filesystems and firewall rules; launch and terminate instances. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Lambda Labs).

- Server URL: https://lambda-labs.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/lambda-labs/

## Connect Lambda Labs to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Lambda Labs by UsefulAPI, URL https://lambda-labs.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Lambda%20Labs%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Flambda-labs.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http lambda-labs https://lambda-labs.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install lambda-labs@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Lambda Labs by UsefulAPI' https://lambda-labs.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add lambda-labs --url https://lambda-labs.usefulapi.io/mcp`, then `codex mcp login lambda-labs`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Lambda Labs by UsefulAPI, URL https://lambda-labs.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Lambda Labs by UsefulAPI, URL https://lambda-labs.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://lambda-labs.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Lambda Labs API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create one in the Lambda Cloud dashboard → **API keys**. Your API key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which GPU instances are running right now and in which regions?
- Which GPU instance types are available and what do they offer?
- What actions happened on my account in the last 3 days?
- Which persistent filesystems do I have and where are they?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr, 100,000 tool calls / month
- Max: $95/mo · $950/yr, 1,000,000 tool calls / month

Each paid plan covers this Lambda Labs server only.

## Tools (19)

### Read only (9)

- `lambda_list_instances`: List instances. List your running GPU cloud instances (id, name, ip, status, region, instance\_type, ssh\_key\_names, filesystems, jupyter\_url).
- `lambda_get_instance`: Get instance. Get full details of a single instance by id (status, ip, region, instance\_type, ssh/filesystem attachments, jupyter url, available actions).
- `lambda_list_instance_types`: List instance types. List all GPU instance types with their specs (vcpus, memory, storage, gpus), hourly price (price\_cents\_per\_hour), and which regions currently have capacity available. Use this to pick region\_name + instance\_type\_name before launching.
- `lambda_list_images`: List images. List available machine images (id, name, family, version, region availability) that can be selected when launching an instance.
- `lambda_list_filesystems`: List filesystems. List your persistent filesystems (id, name, region, status, created\_at) that can be attached to instances at launch.
- `lambda_list_firewall_rules`: List firewall rules. List the account's inbound firewall rules (protocol, port range, source CIDR, description).
- `lambda_list_firewall_rulesets`: List firewall rulesets. List firewall rulesets (id, name, region, rules) that can be applied to instances.
- `lambda_get_firewall_ruleset`: Get firewall ruleset. Get a single firewall ruleset by id.
- `lambda_list_audit_events`: List audit events. List account audit-log events, optionally filtered by time window and resource type, with page\_token pagination.

### Changes data (6)

- `lambda_launch_instance`: Launch instance. Launch one or more GPU cloud instances. COSTS MONEY: billing starts as soon as the instance boots (hourly rate per instance\_type). Pick region\_name + instance\_type\_name from lambda\_list\_instance\_types (only regions with capacity available), and pass exactly one existing SSH key name in ssh\_key\_names (create keys in the Lambda dashboard).
- `lambda_restart_instances`: Restart instances. Restart one or more running instances by id (a reboot — the instances are NOT destroyed and billing continues).
- `lambda_terminate_instances`: Terminate instances. Terminate (permanently destroy) one or more instances by id. This STOPS billing for them but DESTROYS the instances and any non-persistent data — persistent filesystems survive. Irreversible.
- `lambda_update_instance`: Update instance. Update a live instance's name and/or tags. Only provided fields are changed.
- `lambda_create_filesystem`: Create filesystem. Create a new persistent filesystem in a region (can then be attached to instances at launch).
- `lambda_delete_filesystem`: Delete filesystem. Delete a persistent filesystem by id. Irreversible — DESTROYS all data on it. The filesystem must not be attached to any instance.

### Your UsefulAPI plan (4)

- `lambda_labs_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `lambda_labs_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Lambda Labs tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `lambda_labs_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Lambda Labs (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `lambda_labs_cancel_subscription`: Cancel the paid plan. Cancel every paid Lambda Labs subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run lambda\_labs\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Lambda Labs in Claude or ChatGPT?

See running instances with region and status. Find a GPU type that is available now. Launch GPU instances. Restart, rename, tag or terminate instances. Review firewall rules and recent account actions. See [what you can do](https://usefulapi.io/lambda-labs/#uses) for the details.

### Is this an official Lambda Labs product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Lambda Labs. The server calls the Lambda Labs API with your own Lambda Labs access, so it sees only the data that your account can see.

### How do I connect Lambda Labs to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Lambda Labs by UsefulAPI** and the URL `https://lambda-labs.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Lambda Labs API key**. Then turn on **Lambda Labs by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http lambda-labs https://lambda-labs.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/lambda-labs/#connect).

### How do I connect Lambda Labs to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Lambda Labs by UsefulAPI** and the URL `https://lambda-labs.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Lambda Labs API key**. Then install **Lambda Labs by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Lambda Labs MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Lambda Labs API key**. See [Before you connect](https://usefulapi.io/lambda-labs/#setup) for where to find it.

### Do I put my Lambda Labs key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Lambda Labs API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Lambda Labs credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Lambda Labs API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Lambda Labs.

### Can the AI change my Lambda Labs data?

Yes, if you approve it. 6 of the 15 Lambda Labs tools can create or change data. The other 9 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`lambda_labs_usage_status` is free). They do not change the limits of the Lambda Labs API, which still apply. Each subscription covers this Lambda Labs server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `lambda_labs_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `lambda_labs_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `lambda_labs_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Lambda Labs tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `lambda_labs_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Lambda Labs MCP server page](https://usefulapi.io/lambda-labs/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
