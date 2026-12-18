# PartnerStack MCP server

> Read partnerships, leads, deals and rewards; create leads and customers in PartnerStack. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by PartnerStack).

- Server URL: https://partnerstack.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/partnerstack/

## Connect PartnerStack to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name PartnerStack by UsefulAPI, URL https://partnerstack.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=PartnerStack%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fpartnerstack.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http partnerstack https://partnerstack.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install partnerstack@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'PartnerStack by UsefulAPI' https://partnerstack.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add partnerstack --url https://partnerstack.usefulapi.io/mcp`, then `codex mcp login partnerstack`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name PartnerStack by UsefulAPI, URL https://partnerstack.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name PartnerStack by UsefulAPI, URL https://partnerstack.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://partnerstack.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **PartnerStack public key** and **PartnerStack secret key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find both keys in PartnerStack under **Settings → Integrations → PartnerStack API Keys**. Use a test pair to try the connection with test customers, or a production pair for your live program. Keys are sent to PartnerStack on each call, as its Basic authentication requires. Revoke the pair in PartnerStack to stop access.

## Example requests

- Which partners joined this month, and how many leads did each one submit?
- Show the leads that are still open and waiting for a decision.
- Which rewards are pending, and for which partners?
- Create a lead for partner pk\_123 from the introduction in the Acme thread.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this PartnerStack server only.

## Tools (20)

### Read only (14)

- `partnerstack_list_partnerships`: List partnerships. List the partnerships of your program: the partners who joined it, with their keys, status and groups. Use it first to find a partnership\_key. Returns data.items and data.has\_more.
- `partnerstack_get_partnership`: Get a partnership. Get one partnership by its key or unique identifier: partner, status, group and tags.
- `partnerstack_list_customers`: List customers. List the customers your program has recorded, with their partner and creation time. Returns data.items and data.has\_more.
- `partnerstack_get_customer`: Get a customer. Get one customer by its customer key: partner, email, name and metadata.
- `partnerstack_list_leads`: List leads. List leads: introductions that partners submitted to your sales team. Returns data.items and data.has\_more.
- `partnerstack_get_lead`: Get a lead. Get one lead by its key: partner, status, amount, stage and fields.
- `partnerstack_list_deals`: List deals. List deals: sales opportunities that resellers and partners share with you. Returns data.items and data.has\_more.
- `partnerstack_get_deal`: Get a deal. Get one deal by its key: partner, status, amount and stage.
- `partnerstack_list_transactions`: List transactions. List transactions: payments PartnerStack recorded for your customers. Read only. Returns data.items and data.has\_more.
- `partnerstack_list_rewards`: List rewards. List rewards: commissions owed to partners, with amount, status and the transaction they came from. Read only. Returns data.items and data.has\_more.
- `partnerstack_list_actions`: List actions. List actions: events that partners or customers took and that PartnerStack recorded (for example a sign-up). Read only. Returns data.items and data.has\_more.
- `partnerstack_list_groups`: List groups. List the partner groups of your program (for example tiers or regions). Read only. Returns data.items and data.has\_more.
- `partnerstack_list_partnership_links`: List partnership links. List the referral links of one partnership. Read only. Returns data.items and data.has\_more.
- `partnerstack_list_products`: List products. List the products of your customers, with the partner and click that brought them. Read only. Returns data.items and data.has\_more.

### Changes data (2)

- `partnerstack_create_customer`: Create a customer. Create one customer under a partner in your program. The customer is not linked to a referral click. Use partnerstack\_get\_customer to check it afterwards.
- `partnerstack_create_lead`: Create a lead. Create one lead for a partner: a new introduction to your sales team. external\_key must be unique for the lead in your system. Use partnerstack\_get\_lead to check it.

### Your UsefulAPI plan (4)

- `partnerstack_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `partnerstack_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the PartnerStack tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `partnerstack_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for PartnerStack (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `partnerstack_cancel_subscription`: Cancel the paid plan. Cancel every paid PartnerStack subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run partnerstack\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with PartnerStack in Claude or ChatGPT?

Check which partners joined and what they submitted. Review open leads and the deals shared with you. Check rewards that are owed to partners. Create a lead from a new introduction. Add a customer and check the details. See [what you can do](https://usefulapi.io/partnerstack/#uses) for the details.

### Is this an official PartnerStack product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by PartnerStack. The server calls the PartnerStack API with your own PartnerStack access, so it sees only the data that your account can see.

### How do I connect PartnerStack to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **PartnerStack by UsefulAPI** and the URL `https://partnerstack.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **PartnerStack public key** and **PartnerStack secret key**. Then turn on **PartnerStack by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http partnerstack https://partnerstack.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/partnerstack/#connect).

### How do I connect PartnerStack to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **PartnerStack by UsefulAPI** and the URL `https://partnerstack.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **PartnerStack public key** and **PartnerStack secret key**. Then install **PartnerStack by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted PartnerStack MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **PartnerStack public key** and **PartnerStack secret key**. See [Before you connect](https://usefulapi.io/partnerstack/#setup) for where to find them.

### Do I put my PartnerStack key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **PartnerStack public key** and **PartnerStack secret key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my PartnerStack credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the PartnerStack API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in PartnerStack.

### Can the AI change my PartnerStack data?

Yes, if you approve it. 2 of the 16 PartnerStack tools can create or change data. The other 14 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`partnerstack_usage_status` is free). They do not change the limits of the PartnerStack API, which still apply. Each subscription covers this PartnerStack server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `partnerstack_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `partnerstack_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `partnerstack_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a PartnerStack tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `partnerstack_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [PartnerStack MCP server page](https://usefulapi.io/partnerstack/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
