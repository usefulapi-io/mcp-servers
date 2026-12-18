# Unstructured MCP server

> Parse documents to Markdown, extract JSON fields and manage uploads and jobs in Unstructured. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Unstructured).

- Server URL: https://unstructured.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/unstructured/

## Connect Unstructured to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Unstructured by UsefulAPI, URL https://unstructured.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Unstructured%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Funstructured.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http unstructured https://unstructured.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install unstructured@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Unstructured by UsefulAPI' https://unstructured.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add unstructured --url https://unstructured.usefulapi.io/mcp`, then `codex mcp login unstructured`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Unstructured by UsefulAPI, URL https://unstructured.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Unstructured by UsefulAPI, URL https://unstructured.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://unstructured.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Unstructured Transform API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create or copy a key in Unstructured Transform → **API keys**. Your key is used only to call the Transform API on your behalf and to derive a private account id; it is never shown to anyone. Documents you send are handled under Unstructured's terms, which let it use submitted documents for its own AI training.

## Example requests

- Parse this PDF contract into Markdown and tell me the termination clauses.
- Extract invoice\_number, total and due\_date from this invoice as JSON.
- List my last failed Unstructured jobs and show their errors.
- Upload this slide deck and parse it into elements with coordinates.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Unstructured server only.

## Tools (13)

### Read only (3)

- `unstructured_list_jobs`: List jobs. List Parse and Extract jobs visible to this API key, newest first, with status, operation, page count and expiry. Use cursor from a previous response for the next page.
- `unstructured_get_job`: Get a job. Get one Parse or Extract job's status and, when it is completed, its result. Parse returns Markdown or elements; Extract returns data and field\_metadata. Use it to poll a job that returned 202.
- `unstructured_get_upload`: Get an upload. Read back a stored upload: returns its media type and size, then the content (PDF as text, an image as an image, text files as text). A missing or expired upload returns an error.

### Changes data (6)

- `unstructured_upload_file`: Upload a file. Store one document on Unstructured for reuse in later Parse or Extract calls, and return its file\_id and expiry time. Uploads expire, so read expires\_at. Send exactly one of file or content\_base64. file: a file the user attached in the chat, or a public https link to the file. Never invent file contents, hashes or links.
- `unstructured_parse_document`: Parse a document. Parse one document into Markdown (or elements) with Unstructured Transform. Give file\_id from an upload, or file (a chat attachment or a public https link), or content\_base64 with file\_name. Creates a billable job. Waits up to wait\_seconds; if still running it returns 202 with the job: poll with unstructured\_get\_job.
- `unstructured_extract_fields`: Extract fields. Extract structured fields from a document with a JSON Schema. Give parse\_id of a completed parse (cheapest, reuses the parse), or file\_id, or file (a chat attachment or a public https link), or content\_base64 with file\_name. Creates a billable job. AI-based extraction: the vendor AI acceptable use policy applies.
- `unstructured_cancel_job`: Cancel a job. Ask Unstructured to cancel a queued or processing job, and return the job snapshot. Keep polling until it reaches a final status.
- `unstructured_delete_job`: Delete a job. Remove a finished job from this key's job listings. Deletion runs asynchronously. Source and output retention differ: read the vendor retention rules first.
- `unstructured_delete_upload`: Delete an upload. Delete an uploaded file before it expires. Later Parse or Extract calls that use its file\_id will fail.

### Your UsefulAPI plan (4)

- `unstructured_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `unstructured_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Unstructured tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `unstructured_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Unstructured (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `unstructured_cancel_subscription`: Cancel the paid plan. Cancel every paid Unstructured subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run unstructured\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Unstructured in Claude or ChatGPT?

Parse a contract into Markdown. Extract invoice fields as JSON. Find recent jobs and read their status. Upload a file once and read it back. Cancel a job or delete old jobs and uploads. See [what you can do](https://usefulapi.io/unstructured/#uses) for the details.

### Is this an official Unstructured product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Unstructured. The server calls the Unstructured API with your own Unstructured access, so it sees only the data that your account can see.

### How do I connect Unstructured to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Unstructured by UsefulAPI** and the URL `https://unstructured.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Unstructured Transform API key**. Then turn on **Unstructured by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http unstructured https://unstructured.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/unstructured/#connect).

### How do I connect Unstructured to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Unstructured by UsefulAPI** and the URL `https://unstructured.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Unstructured Transform API key**. Then install **Unstructured by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Unstructured MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Unstructured Transform API key**. See [Before you connect](https://usefulapi.io/unstructured/#setup) for where to find it.

### Do I put my Unstructured key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Unstructured Transform API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Unstructured credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Unstructured API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Unstructured.

### Can the AI change my Unstructured data?

Yes, if you approve it. 6 of the 9 Unstructured tools can create or change data. The other 3 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`unstructured_usage_status` is free). They do not change the limits of the Unstructured API, which still apply. Each subscription covers this Unstructured server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `unstructured_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `unstructured_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `unstructured_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Unstructured tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `unstructured_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Unstructured MCP server page](https://usefulapi.io/unstructured/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
