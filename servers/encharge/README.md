# Encharge MCP server

> Manage Encharge people, tags, segments and fields, and track events for email automation. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Encharge).

- Server URL: https://encharge.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/encharge/

## Connect Encharge to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Encharge by UsefulAPI, URL https://encharge.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Encharge%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fencharge.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http encharge https://encharge.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install encharge@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Encharge by UsefulAPI' https://encharge.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add encharge --url https://encharge.usefulapi.io/mcp`, then `codex mcp login encharge`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Encharge by UsefulAPI, URL https://encharge.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Encharge by UsefulAPI, URL https://encharge.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://encharge.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Encharge API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find the API key and the write key in Encharge → **Account → Account info**. The API key needs a plan with API access. The write key is optional: only the event tracking tool uses it. Your keys are used only to call the Encharge API on your behalf; they are never shown to anyone.

## Example requests

- Look up jane@acme.com and tell me which tags she has.
- Which segments do we have set up and what are their conditions?
- List all the custom fields we collect about our contacts.
- Add the tag webinar-attendee to john@acme.com.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Encharge server only.

## Tools (14)

### Read only (5)

- `encharge_get_account`: Get account. The Encharge account behind the API key: account id, name, site, status, timezone, people count and active services.
- `encharge_get_people`: Get people. Look up people (contacts) by email, userId or Encharge id. Pass up to 20 people, each with at least one identifier. Returns each person with all fields, tags and segment data; a person that does not exist is left out.
- `encharge_list_segment_people`: List people in a segment. People in one dynamic segment, with paging (limit/offset), optional sort and a choice of person fields (attributes). Use encharge\_list\_segments for segment ids and encharge\_list\_fields for field names.
- `encharge_list_segments`: List segments. List the dynamic segments of the account with id, name and conditions. Use the ids with encharge\_list\_segment\_people.
- `encharge_list_fields`: List person fields. List all person fields (built-in and custom) with name, title, type and whether the field is read-only. Use the names in encharge\_upsert\_person.

### Changes data (5)

- `encharge_upsert_person`: Create or update a person. WRITE: create a person, or update the one that already has this email, userId or Encharge id. Only the fields you pass are set. Use encharge\_add\_tags for tags.
- `encharge_unsubscribe_person`: Unsubscribe a person. WRITE: unsubscribe one person so Encharge sends them no more email. The person stays in Encharge. Identify them by email, userId or Encharge id.
- `encharge_add_tags`: Add tags to a person. WRITE: add one or more tags to an existing person. Tags that do not exist yet are created.
- `encharge_remove_tags`: Remove tags from a person. WRITE: remove one or more tags from an existing person. The tags themselves are not deleted.
- `encharge_track_event`: Track an event. WRITE: record an event for a person through the Ingest API, for example "Registered user" or "Created Page". The person is created or updated from `user`. Use the event name "identify" to only create or update a person. Needs the account write key. POST https://ingest.encharge.io/v1/.

### Your UsefulAPI plan (4)

- `encharge_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `encharge_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Encharge tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `encharge_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Encharge (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `encharge_cancel_subscription`: Cancel the paid plan. Cancel every paid Encharge subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run encharge\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Encharge in Claude or ChatGPT?

Look up a person and see their tags and segments. List the people in a segment. Check the custom fields you collect about people. Add or remove tags, or unsubscribe a person. Create or update a person, or track an event. See [what you can do](https://usefulapi.io/encharge/#uses) for the details.

### Is this an official Encharge product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Encharge. The server calls the Encharge API with your own Encharge access, so it sees only the data that your account can see.

### How do I connect Encharge to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Encharge by UsefulAPI** and the URL `https://encharge.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Encharge API key**. Then turn on **Encharge by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http encharge https://encharge.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/encharge/#connect).

### How do I connect Encharge to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Encharge by UsefulAPI** and the URL `https://encharge.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Encharge API key**. Then install **Encharge by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Encharge MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Encharge API key**. See [Before you connect](https://usefulapi.io/encharge/#setup) for where to find it.

### Do I put my Encharge key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Encharge API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Encharge credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Encharge API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Encharge.

### Can the AI change my Encharge data?

Yes, if you approve it. 5 of the 10 Encharge tools can create or change data. The other 5 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`encharge_usage_status` is free). They do not change the limits of the Encharge API, which still apply. Each subscription covers this Encharge server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `encharge_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `encharge_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `encharge_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Encharge tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `encharge_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Encharge MCP server page](https://usefulapi.io/encharge/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
