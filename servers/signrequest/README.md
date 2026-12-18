# SignRequest MCP server

> Read documents, signature requests and templates; send, cancel and resend requests in SignRequest. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by SignRequest).

- Server URL: https://signrequest.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/signrequest/

## Connect SignRequest to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name SignRequest by UsefulAPI, URL https://signrequest.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=SignRequest%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsignrequest.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http signrequest https://signrequest.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install signrequest@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'SignRequest by UsefulAPI' https://signrequest.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add signrequest --url https://signrequest.usefulapi.io/mcp`, then `codex mcp login signrequest`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name SignRequest by UsefulAPI, URL https://signrequest.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name SignRequest by UsefulAPI, URL https://signrequest.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://signrequest.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **SignRequest team API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in SignRequest → **Team settings → API** (the team API settings page). The token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which documents are still waiting for a signature?
- Who has not signed the supplier contract yet?
- Send the NDA template to anna@example.com for signature.
- Show all documents that were signed this week.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this SignRequest server only.

## Tools (18)

### Read only (11)

- `signrequest_list_documents`: List documents. List documents of the team with status, signers state and signing log links.
- `signrequest_get_document`: Get a document. Get one document by uuid: status, signrequest with all signers, signing log, attachments, and temporary download links (pdf).
- `signrequest_search_documents`: Search documents. Search documents by free text, name, signer email or status.
- `signrequest_list_signrequests`: List signature requests. List signature requests (the sent requests with their signers).
- `signrequest_get_signrequest`: Get a signature request. Get one signature request by uuid, with each signer's viewed, signed, declined and forwarded state.
- `signrequest_list_templates`: List templates. List document templates (use a template uuid with signrequest\_send\_document).
- `signrequest_get_template`: Get a template. Get one template by uuid, with its signer placeholders.
- `signrequest_list_teams`: List teams. List the teams the token can see (name, subdomain, sandbox flag).
- `signrequest_get_team`: Get a team. Get one team by subdomain.
- `signrequest_list_team_members`: List team members. List team members with admin, owner and active flags.
- `signrequest_list_events`: List events. List document events (sent, viewed, signed, declined, cancelled, bounced) and their callback delivery state.

### Changes data (3)

- `signrequest_send_document`: Send a document for signature. WRITE: creates a document and e-mails a signature request to the signers right away (not undoable except with signrequest\_cancel\_signrequest). Give exactly one source: a template uuid, a public file\_from\_url, or base64 file\_from\_content with file\_from\_content\_name.
- `signrequest_cancel_signrequest`: Cancel a signature request. WRITE: cancels a signature request that is not fully signed or declined. Signers who have not signed can no longer open the document. Not undoable.
- `signrequest_resend_signrequest_email`: Resend signature request e-mail. WRITE: sends the signature request e-mail again as a reminder to every signer who did not sign yet but already got the e-mail.

### Your UsefulAPI plan (4)

- `signrequest_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `signrequest_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the SignRequest tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `signrequest_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for SignRequest (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `signrequest_cancel_subscription`: Cancel the paid plan. Cancel every paid SignRequest subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run signrequest\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with SignRequest in Claude or ChatGPT?

Check who has not signed. Find a document. Send a document for signature. Remind signers who have not signed. Cancel a request that is wrong. See [what you can do](https://usefulapi.io/signrequest/#uses) for the details.

### Is this an official SignRequest product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by SignRequest. The server calls the SignRequest API with your own SignRequest access, so it sees only the data that your account can see.

### How do I connect SignRequest to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **SignRequest by UsefulAPI** and the URL `https://signrequest.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **SignRequest team API token**. Then turn on **SignRequest by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http signrequest https://signrequest.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/signrequest/#connect).

### How do I connect SignRequest to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **SignRequest by UsefulAPI** and the URL `https://signrequest.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **SignRequest team API token**. Then install **SignRequest by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted SignRequest MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **SignRequest team API token**. See [Before you connect](https://usefulapi.io/signrequest/#setup) for where to find it.

### Do I put my SignRequest key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **SignRequest team API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my SignRequest credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the SignRequest API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in SignRequest.

### Can the AI change my SignRequest data?

Yes, if you approve it. 3 of the 14 SignRequest tools can create or change data. The other 11 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`signrequest_usage_status` is free). They do not change the limits of the SignRequest API, which still apply. Each subscription covers this SignRequest server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `signrequest_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `signrequest_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `signrequest_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a SignRequest tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `signrequest_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [SignRequest MCP server page](https://usefulapi.io/signrequest/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
