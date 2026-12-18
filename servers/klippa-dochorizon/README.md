# Doxis AI.dp (Klippa DocHorizon) MCP server

> Capture invoices, receipts, IDs and bank statements with Doxis AI.dp; split, render, convert files. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Doxis AI.dp (Klippa DocHorizon)).

- Server URL: https://klippa-dochorizon.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/klippa-dochorizon/

## Connect Doxis AI.dp (Klippa DocHorizon) to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Doxis AI.dp (Klippa DocHorizon) by UsefulAPI, URL https://klippa-dochorizon.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Doxis%20AI.dp%20(Klippa%20DocHorizon)%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fklippa-dochorizon.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http klippa-dochorizon https://klippa-dochorizon.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install klippa-dochorizon@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Doxis AI.dp (Klippa DocHorizon) by UsefulAPI' https://klippa-dochorizon.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add klippa-dochorizon --url https://klippa-dochorizon.usefulapi.io/mcp`, then `codex mcp login klippa-dochorizon`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Doxis AI.dp (Klippa DocHorizon) by UsefulAPI, URL https://klippa-dochorizon.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Doxis AI.dp (Klippa DocHorizon) by UsefulAPI, URL https://klippa-dochorizon.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://klippa-dochorizon.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Doxis AI.dp API key** and **Hosting region**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find the key in the Doxis AI.dp platform (dochorizon.klippa.com) under **Settings → Project → API → Credentials**. A new account gets EUR 25 of free credit. Keys belong to one project; if you restricted the credential to certain IP addresses, remove that restriction (this server calls from shared Cloudflare addresses). Choose **Germany** only if your project was created in the Germany region. Identity, bank statement and salary slip captures return personal data to your AI client; documents are processed by Doxis AI.dp under your project's data-retention settings. Your key is used only to call the Doxis AI.dp API on your behalf; it is never shown to anyone.

## Example requests

- Which capture models are enabled in my account?
- Which of my document jobs have finished and which are still processing?
- Does my invoice capture model also return the VAT number?
- Pull the supplier, date and total from the invoice at this link.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per project, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per project, 100,000 tool calls / month
- Max: $95/mo · $950/yr per project, 1,000,000 tool calls / month

Each paid plan covers this Doxis AI.dp (Klippa DocHorizon) server only.

## Tools (34)

### Read only (14)

- `dochorizon_get_key_info`: Get API key info. Check the connected Doxis AI.dp (Klippa DocHorizon) API key: organization, project, credential id, and the services enabled for it. Does not process a document and costs nothing.
- `dochorizon_list_models`: List enabled capturing models. List the document capturing models enabled for this project (financial, identity, bank statement, salary slip, generic, e-invoice, ...). Does not process a document; normally not billed.
- `dochorizon_list_configurations`: List capturing configurations. List the capturing configurations of a model (name, slug and the enabled components). Pass a slug as configuration\_slug to a capture tool to choose which fields are extracted. Does not process a document; normally not billed.
- `dochorizon_get_model_schema`: Get a model's JSON schema. The JSON schema of what a capturing model returns (every field it can extract), optionally for one configuration. Does not process a document; normally not billed.
- `dochorizon_list_prompt_configurations`: List Prompt Builder configurations. List the Prompt Builder (LLM extraction) configurations of the project: name and slug. Does not process a document; normally not billed.
- `dochorizon_get_prompt_schema`: Get a Prompt Builder JSON schema. The JSON schema of the output of one Prompt Builder configuration. Does not process a document; normally not billed.
- `dochorizon_list_async_jobs`: List asynchronous capture jobs. List the project's async capture jobs (newest first as returned): job\_id, status, created time, with paging. Does not process a document; normally not billed.
- `dochorizon_get_async_job`: Get asynchronous job status. The status of one async capture job (in\_queue, processing, hitl, done, error, closed, rejected). Does not process a document; normally not billed.
- `dochorizon_get_async_job_result`: Get asynchronous job result. The captured data of a finished async job (status done). The result may contain personal data (identity, salary slip, bank statement). Does not process a document; normally not billed.
- `dochorizon_get_async_job_logs`: Get asynchronous job logs. Status changes and error messages of an async job, to debug a failed one. Does not process a document; normally not billed.
- `dochorizon_download_file`: Read a stored file. Fetch a stored file by file\_id so you can read it: a PDF as its text, an image as an image, a text file (XML, JSON, CSV) as text, up to 10 MB. Other types return a note; use the file\_id in other tools instead. Does not process a document; normally not billed.
- `dochorizon_list_einvoice_types`: List e-invoice types. The e-invoice types Doxis AI.dp understands (ids to pass as einvoice\_type). Does not process a document; normally not billed.
- `dochorizon_search_peppol_directory`: Search the Peppol directory. Search the public Peppol business directory by company name, identifier or other text: participant identifiers, countries, contacts, websites and the document types each can receive. Public business data; costs nothing.
- `dochorizon_lookup_peppol_participant`: Look up a Peppol participant. Look up one Peppol participant by identifier (for example iso6523-actorid-upis::0106:64111512) in the Peppol network (SML): the document types it can receive. Does not process a document; normally not billed.

### Changes data (16)

- `dochorizon_capture_financial`: Capture an invoice or receipt. SPENDS CREDITS: extract structured data from an invoice, receipt or other financial document with the Financial model: merchant and customer, dates, totals, VAT, line items, payment details, currency, and more (as the chosen configuration enables). Uses your own Doxis AI.dp (Klippa) credits: billed per request or per page depending on the service (extra components in a configuration can add cost), at your project's price (Billing → Pricing in the platform); a new account starts with EUR 25 of free credit. Give the document as exactly one of file (a file the user attached in the chat), url (public https), data\_base64 (small files) or file\_id (a stored file). Synchronous; for long documents use dochorizon\_submit\_async\_capture.
- `dochorizon_capture_identity`: Capture an identity document. SPENDS CREDITS: read an identity document (passport, ID card, driver's licence, visa) with the Identity model: name, date of birth, nationality, document number, expiry, MRZ, validity and fraud checks. WARNING: the result contains personal data of the people on the document; handle it accordingly. It is returned to you only; this server never stores or logs it. Uses your own Doxis AI.dp (Klippa) credits: billed per request or per page depending on the service (extra components in a configuration can add cost), at your project's price (Billing → Pricing in the platform); a new account starts with EUR 25 of free credit. Give the document as exactly one of file (a file the user attached in the chat), url (public https), data\_base64 (small files) or file\_id (a stored file). Images up to 4096 px per side.
- `dochorizon_capture_bank_statement`: Capture a bank statement. SPENDS CREDITS: extract a bank statement: bank, account holder, period, opening and closing balance and every transaction. WARNING: the result contains personal data of the people on the document; handle it accordingly. It is returned to you only; this server never stores or logs it. Uses your own Doxis AI.dp (Klippa) credits: billed per request or per page depending on the service (extra components in a configuration can add cost), at your project's price (Billing → Pricing in the platform); a new account starts with EUR 25 of free credit. Give the document as exactly one of file (a file the user attached in the chat), url (public https), data\_base64 (small files) or file\_id (a stored file).
- `dochorizon_capture_salary_slip`: Capture a salary slip. SPENDS CREDITS: extract a salary slip (payslip): employer, employee, period, gross and net pay, deductions. WARNING: the result contains personal data of the people on the document; handle it accordingly. It is returned to you only; this server never stores or logs it. Uses your own Doxis AI.dp (Klippa) credits: billed per request or per page depending on the service (extra components in a configuration can add cost), at your project's price (Billing → Pricing in the platform); a new account starts with EUR 25 of free credit. Give the document as exactly one of file (a file the user attached in the chat), url (public https), data\_base64 (small files) or file\_id (a stored file).
- `dochorizon_capture_generic`: Capture any document as key-values and tables. SPENDS CREDITS: turn any document into generic structured data: key-value pairs and tables, as JSON. Uses your own Doxis AI.dp (Klippa) credits: billed per request or per page depending on the service (extra components in a configuration can add cost), at your project's price (Billing → Pricing in the platform); a new account starts with EUR 25 of free credit. Give the document as exactly one of file (a file the user attached in the chat), url (public https), data\_base64 (small files) or file\_id (a stored file).
- `dochorizon_capture_einvoice`: Capture a document as an e-invoice. SPENDS CREDITS: read an invoice with the financial model and return it in the Universal Invoice structure used for e-invoicing (parties, lines, tax subtotals, totals, payment means). Does not send anything to a network. Uses your own Doxis AI.dp (Klippa) credits: billed per request or per page depending on the service (extra components in a configuration can add cost), at your project's price (Billing → Pricing in the platform); a new account starts with EUR 25 of free credit. Give the document as exactly one of file (a file the user attached in the chat), url (public https), data\_base64 (small files) or file\_id (a stored file).
- `dochorizon_capture_with_prompt`: Capture with a Prompt Builder configuration. SPENDS CREDITS: extract data from a document with a Prompt Builder configuration (an LLM extraction prompt you defined in the platform). Output follows that configuration's schema (see dochorizon\_get\_prompt\_schema). The result may contain whatever personal data the document holds. Uses your own Doxis AI.dp (Klippa) credits: billed per request or per page depending on the service (extra components in a configuration can add cost), at your project's price (Billing → Pricing in the platform); a new account starts with EUR 25 of free credit. Give the document as exactly one of file (a file the user attached in the chat), url (public https), data\_base64 (small files) or file\_id (a stored file).
- `dochorizon_submit_async_capture`: Submit a document for asynchronous capture. SPENDS CREDITS: queue one document for capturing and return a job\_id right away; poll dochorizon\_get\_async\_job, then read dochorizon\_get\_async\_job\_result. Use it for long documents and bursts (async jobs are not subject to the concurrent-request limit). No webhook or human review is configured. For identity, salary\_slip and bank\_statement the result holds personal data. Uses your own Doxis AI.dp (Klippa) credits: billed per request or per page depending on the service (extra components in a configuration can add cost), at your project's price (Billing → Pricing in the platform); a new account starts with EUR 25 of free credit. Give the document as exactly one of file (a file the user attached in the chat), url (public https), data\_base64 (small files) or file\_id (a stored file).
- `dochorizon_delete_async_job`: Delete an asynchronous job. WRITE: permanently delete an async job, its result and the stored documents from Doxis AI.dp's servers; a job still waiting in the queue is cancelled. Use it to remove personal data you no longer need. Cannot be undone.
- `dochorizon_document_info`: Get document info. SPENDS CREDITS: page count, page sizes, content type, metadata and permissions of a PDF or TIFF. Useful to check the page count before capturing. Uses your own Doxis AI.dp (Klippa) credits: billed per request or per page depending on the service (extra components in a configuration can add cost), at your project's price (Billing → Pricing in the platform); a new account starts with EUR 25 of free credit. Give the document as exactly one of file (a file the user attached in the chat), url (public https), data\_base64 (small files) or file\_id (a stored file).
- `dochorizon_document_split`: Split a PDF. SPENDS CREDITS: split a PDF into several PDFs by page ranges (one output file per range, for example \['1-3','4-6'\]). Output files are stored in Doxis AI.dp storage and returned as file ids you can pass to any other tool as file\_id. Uses your own Doxis AI.dp (Klippa) credits: billed per request or per page depending on the service (extra components in a configuration can add cost), at your project's price (Billing → Pricing in the platform); a new account starts with EUR 25 of free credit. Give the document as exactly one of file (a file the user attached in the chat), url (public https), data\_base64 (small files) or file\_id (a stored file).
- `dochorizon_document_render`: Render PDF pages as images. SPENDS CREDITS: render pages of a PDF as images, optionally limited in width/height. Each render config gives page\_ranges and optional width and height in pixels. Images are stored in Doxis AI.dp storage and returned as file ids (use dochorizon\_download\_file for small ones). Uses your own Doxis AI.dp (Klippa) credits: billed per request or per page depending on the service (extra components in a configuration can add cost), at your project's price (Billing → Pricing in the platform); a new account starts with EUR 25 of free credit. Give the document as exactly one of file (a file the user attached in the chat), url (public https), data\_base64 (small files) or file\_id (a stored file).
- `dochorizon_document_merge`: Merge PDFs. SPENDS CREDITS: merge two or more PDFs into one, in the order given, optionally taking only some pages of each. The merged file is stored in Doxis AI.dp storage and returned as a file id. Uses your own Doxis AI.dp (Klippa) credits: billed per request or per page depending on the service (extra components in a configuration can add cost), at your project's price (Billing → Pricing in the platform); a new account starts with EUR 25 of free credit. Each document is one of url (public https), data\_base64 or file\_id.
- `dochorizon_upload_file`: Upload a file to Doxis AI.dp storage. WRITE: store a file in your Doxis AI.dp storage and get a file\_id to reuse in other tools (capture the same file several times without sending it again). Give a public https url or small base64 data. The file stays in your project's storage until it expires per your data-retention setting. May use credits per your pricing.
- `dochorizon_validate_einvoice`: Validate an e-invoice. Validate an e-invoice (XML or hybrid PDF) against its standard (EN 16931, XRechnung, Peppol BIS, ...): returns the detected type, valid yes/no, a summary and each broken rule with its XPath location. Nothing is sent to anyone. May use credits per your pricing.
- `dochorizon_convert_einvoice`: Convert an e-invoice to Universal Invoice JSON. Convert an e-invoice (XML or hybrid PDF) to the Universal Invoice JSON structure (parties, lines, taxes, totals). Nothing is sent to anyone. May use credits per your pricing.

### Your UsefulAPI plan (4)

- `dochorizon_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `dochorizon_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Doxis AI.dp (Klippa DocHorizon) tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `dochorizon_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Doxis AI.dp (Klippa DocHorizon) (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `dochorizon_cancel_subscription`: Cancel the paid plan. Cancel every paid Doxis AI.dp (Klippa DocHorizon) subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run dochorizon\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Doxis AI.dp (Klippa DocHorizon) in Claude or ChatGPT?

Pull supplier, date and totals from an invoice or receipt. Read a bank statement or payslip into data. Check which fields a capture model returns. Validate an e-invoice or convert it to JSON. Look up a company in the Peppol directory. Queue a document, check its job or delete it. See [what you can do](https://usefulapi.io/klippa-dochorizon/#uses) for the details.

### Is this an official Doxis AI.dp (Klippa DocHorizon) product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Doxis AI.dp (Klippa DocHorizon). The server calls the Doxis AI.dp (Klippa DocHorizon) API with your own Doxis AI.dp (Klippa DocHorizon) access, so it sees only the data that your account can see.

### How do I connect Doxis AI.dp (Klippa DocHorizon) to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Doxis AI.dp (Klippa DocHorizon) by UsefulAPI** and the URL `https://klippa-dochorizon.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Doxis AI.dp API key** and **Hosting region**. Then turn on **Doxis AI.dp (Klippa DocHorizon) by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http klippa-dochorizon https://klippa-dochorizon.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/klippa-dochorizon/#connect).

### How do I connect Doxis AI.dp (Klippa DocHorizon) to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Doxis AI.dp (Klippa DocHorizon) by UsefulAPI** and the URL `https://klippa-dochorizon.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Doxis AI.dp API key** and **Hosting region**. Then install **Doxis AI.dp (Klippa DocHorizon) by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Doxis AI.dp (Klippa DocHorizon) MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Doxis AI.dp API key** and **Hosting region**. See [Before you connect](https://usefulapi.io/klippa-dochorizon/#setup) for where to find them.

### Do I put my Doxis AI.dp (Klippa DocHorizon) key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Doxis AI.dp API key** and **Hosting region**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Doxis AI.dp (Klippa DocHorizon) credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Doxis AI.dp (Klippa DocHorizon) API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Doxis AI.dp (Klippa DocHorizon).

### Can the AI change my Doxis AI.dp (Klippa DocHorizon) data?

Yes, if you approve it. 16 of the 30 Doxis AI.dp (Klippa DocHorizon) tools can create or change data. The other 14 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`dochorizon_usage_status` is free). They do not change the limits of the Doxis AI.dp (Klippa DocHorizon) API, which still apply. Each subscription covers this Doxis AI.dp (Klippa DocHorizon) server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `dochorizon_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `dochorizon_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `dochorizon_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Doxis AI.dp (Klippa DocHorizon) tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `dochorizon_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Doxis AI.dp (Klippa DocHorizon) MCP server page](https://usefulapi.io/klippa-dochorizon/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
