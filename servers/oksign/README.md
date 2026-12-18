# OKSign MCP server

> Read documents, signatures, contacts and credits; manage contacts and remove documents. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by OKSign).

- Server URL: https://oksign.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/oksign/

## Connect OKSign to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name OKSign by UsefulAPI, URL https://oksign.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=OKSign%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Foksign.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http oksign https://oksign.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install oksign@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'OKSign by UsefulAPI' https://oksign.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add oksign --url https://oksign.usefulapi.io/mcp`, then `codex mcp login oksign`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name OKSign by UsefulAPI, URL https://oksign.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name OKSign by UsefulAPI, URL https://oksign.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://oksign.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **API header value (x-oksign-authorization)**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in your OKsign account under **REST API → API Console**: it is the value of the `x-oksign-authorization` header, three parts joined by semicolons, e.g. `100693;463204-5BC1F362-…;marketing` (add an organizational token there first if you have none). The credentials are used only to call the OKsign API on your behalf; they are never shown to anyone.

## Example requests

- Which documents are still waiting for a signature in my OKsign account?
- List the documents signed yesterday between 00:00 and 23:59 and who signed them.
- Show how many credits and how much storage my OKsign account has left.
- Add Jane Peeters (jane@example.com, +32495123456) to my OKsign contacts.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per connected account, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per connected account, 100,000 tool calls / month
- Max: $95/mo · $950/yr per connected account, 1,000,000 tool calls / month

Each paid plan covers this OKSign server only.

## Tools (18)

### Read only (11)

- `oksign_get_credits`: Get credits and storage. The account's remaining credits (quantity), when they expire (validuntil), the plan (subscription), whether it is paid, and storage used (account\_size) versus the maximum (max\_account\_size) in bytes.
- `oksign_list_users`: List users. The users of the OKsign account: name, email, mobile, role, status, language and the immutable signerid (use it to tell who signed).
- `oksign_list_email_templates`: List email templates. The email templates defined in the account: id, name, subject, HTML body, reminder\_days and repeat.
- `oksign_list_contacts`: List contacts. The account's contact list: name, email, mobile, actingas (capacity) and group.
- `oksign_list_active_documents`: List active documents. Documents in the account's Active Documents tab: docid, filename, creator, createdate, signatures required/valid, orgtoken, status (1 active, 10 briefcase, 11 document in a briefcase, 12 reusable, 14 template), viaapi and signed\_docid when signed. OKsign allows this call only once every 3 minutes (429 otherwise).
- `oksign_list_signed_documents`: List signed documents. Documents uploaded through the API that were signed between two moments: signed\_docid, source\_docid, filename, signerid, signing source, signature counts, completed fields, credits per signer and timestamp. Keep the window short; OKsign allows this call only once every 3 minutes (429 otherwise).
- `oksign_list_notification_errors`: List email and SMS delivery errors. Email and SMS delivery problems (hard\_bounce, soft\_bounce, blocked, spam, invalid\_email, deferred) for signing invitations sent between two moments: recipient, source\_docid, reason, orgtoken and timestamp. Only error events are reported. OKsign allows this call only once every 3 minutes (429 otherwise).
- `oksign_document_exists`: Check a document exists. Whether a (signed) document still exists on the platform; returns its filename and whether it is a template.
- `oksign_get_document_metadata`: Get signed document metadata. Metadata of a signed document (pass the signed\_docid): filename, size, signatures required/valid, who signed, and the values of all completed fields (can contain personal data). Metadata v2.
- `oksign_get_form_descriptor`: Get a document's form descriptor. The form descriptor of an uploaded document: its signature and form fields (type, page, position, signer, required, signing options) and the signing URL of each signer. The URLs let their holders sign, so share them only with the signer.
- `oksign_get_linked_document`: Find the source or signed copy of a document. Given a source\_docid, the signed\_docid of its signed copy (absent if not signed yet) and the timestamp; given a signed\_docid, the source\_docid. An empty result means the document never existed here or was removed.

### Changes data (3)

- `oksign_upsert_contacts`: Add or update contacts. WRITE: add contacts to the account's contact list, or update them when a contact with the same email AND name exists (its other fields are replaced). Existing contacts are never cleared. Contacts OKsign rejects are skipped and reported.
- `oksign_remove_contacts`: Remove contacts. WRITE: permanently remove contacts from the account's contact list. A contact is identified by its email AND name. Cannot be undone (re-add with oksign\_upsert\_contacts).
- `oksign_remove_document`: Remove a document. WRITE: permanently remove a (signed) document from the OKsign platform. This deletes the file and its pending webhook events and cannot be undone. A signed document removed right after its callback may answer 'Too soon': retry later.

### Your UsefulAPI plan (4)

- `oksign_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `oksign_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the OKSign tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `oksign_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for OKSign (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `oksign_cancel_subscription`: Cancel the paid plan. Cancel every paid OKSign subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run oksign\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with OKSign in Claude or ChatGPT?

Review documents awaiting signatures. Review recently signed documents. Add or update signing contacts. Review delivery errors and account credits. See [what you can do](https://usefulapi.io/oksign/#uses) for the details.

### Is this an official OKSign product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by OKSign. The server calls the OKSign API with your own OKSign access, so it sees only the data that your account can see.

### How do I connect OKSign to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **OKSign by UsefulAPI** and the URL `https://oksign.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **API header value (x-oksign-authorization)**. Then turn on **OKSign by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http oksign https://oksign.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/oksign/#connect).

### How do I connect OKSign to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **OKSign by UsefulAPI** and the URL `https://oksign.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **API header value (x-oksign-authorization)**. Then install **OKSign by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted OKSign MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **API header value (x-oksign-authorization)**. See [Before you connect](https://usefulapi.io/oksign/#setup) for where to find it.

### Do I put my OKSign key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **API header value (x-oksign-authorization)**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my OKSign credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the OKSign API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in OKSign.

### Can the AI change my OKSign data?

Yes, if you approve it. 3 of the 14 OKSign tools can create or change data. The other 11 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`oksign_usage_status` is free). They do not change the limits of the OKSign API, which still apply. Each subscription covers this OKSign server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `oksign_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `oksign_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `oksign_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a OKSign tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `oksign_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [OKSign MCP server page](https://usefulapi.io/oksign/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
