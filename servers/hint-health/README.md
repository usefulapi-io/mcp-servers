# Hint Health MCP server

> Read Hint Health patients, memberships, plans, invoices and payments for direct primary care. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Hint Health).

- Server URL: https://hint-health.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/hint-health/

## Connect Hint Health to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Hint Health by UsefulAPI, URL https://hint-health.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Hint%20Health%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fhint-health.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http hint-health https://hint-health.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install hint-health@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Hint Health by UsefulAPI' https://hint-health.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add hint-health --url https://hint-health.usefulapi.io/mcp`, then `codex mcp login hint-health`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Hint Health by UsefulAPI, URL https://hint-health.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Hint Health by UsefulAPI, URL https://hint-health.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://hint-health.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Hint practice API key** and **Environment**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In Hint go to **Admin → Developers → API Keys** and create a key (live keys stay locked until your practice signs Hint's API Access Agreement; the sandbox panel on the same page creates sandbox keys). A key works only in the environment where it was created: pick **Production** for your live practice and **Sandbox** for a key from the sandbox panel. Your key is used only to call the Hint API on your behalf; it is never shown to anyone.

## Example requests

- How many active memberships do we have and on which plans?
- Which invoices are still unpaid this month?
- Find patient Jane Smith and show her current membership.
- List all our membership plans and any active coupons.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per practice, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per practice, 100,000 tool calls / month
- Max: $95/mo · $950/yr per practice, 1,000,000 tool calls / month

Each paid plan covers this Hint Health server only.

## Tools (21)

### Read only (17)

- `hinthealth_get_practice`: Get practice. The practice this API key belongs to: id, name, address, email, phones, website and logo.
- `hinthealth_list_locations`: List locations. List the practice's locations with address, phone, virtual flag and location group. Optionally search near a postal code.
- `hinthealth_get_location`: Get location. One location by id (for example loc-ab12C345DeF6).
- `hinthealth_list_practitioners`: List practitioners. List the practice's practitioners with bio, NPI, specialties, panel size and limit, enrollment settings and locations. Optionally search near a postal code.
- `hinthealth_get_practitioner`: Get practitioner. One practitioner by id.
- `hinthealth_list_patients`: List patients. List patients (protected health information) one page at a time: name, date of birth, contact, address, membership status, autopay, past-due balance, practitioner and location. Archived patients are left out unless archived is true. The Social Security number is never returned. There is no bulk export: page with limit and offset.
- `hinthealth_get_patient`: Get patient. One patient by id (for example pat-ab12C345DeF6), protected health information: identity, contact, address, insurance, consents, memberships, sponsorships, emergency contact. The Social Security number is never returned.
- `hinthealth_match_patients`: Find patients by name. Find existing patients that match a first and last name, optionally narrowed by email, date of birth or middle name. Reads only: nothing is created. Use it to look a patient up by name.
- `hinthealth_list_patient_credits`: List patient credits. List a patient's account credits: amount, remaining balance, category and reason.
- `hinthealth_list_memberships`: List memberships. List memberships: status, enrollment status, dates, rates in cents, plan, coupon, owner, member patients and upcoming bills. Filter by created or updated time (ISO 8601).
- `hinthealth_get_membership`: Get membership. One membership by id: plan, rates, dates, owner, member patients, cancellation and upcoming bills.
- `hinthealth_list_plans`: List plans. List the practice's membership plans (id, name, type: company, retail or sponsor\_fixed\_fee).
- `hinthealth_list_coupons`: List coupons. List membership coupons: code, discount (cents or percent), duration, redeemable window and archive state.
- `hinthealth_list_charge_items`: List charge items. List the practice's charge item catalog (the services and products a charge is made of): code, name, price in cents, category, stock.
- `hinthealth_list_invoices`: List invoices. List customer invoices (what patients are billed) with number, date, status, amounts in cents (total, due, paid), charges, location and owner. Filter by owner patient, location, status or created/updated time.
- `hinthealth_get_invoice`: Get invoice. One customer invoice by id with its charges, location, owner, amounts in cents and payment status.
- `hinthealth_list_invoice_payments`: List invoice payments. List the payments made on one customer invoice: amount in cents, date, status, error message, memo, source and whether it was recorded outside Hint.

### Your UsefulAPI plan (4)

- `hinthealth_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `hinthealth_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Hint Health tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `hinthealth_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Hint Health (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `hinthealth_cancel_subscription`: Cancel the paid plan. Cancel every paid Hint Health subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run hinthealth\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Hint Health in Claude or ChatGPT?

Find the practice's locations near a postal code. Review practitioners, specialties and panel sizes. List membership plans and coupons. Review the services and products you charge for. See [what you can do](https://usefulapi.io/hint-health/#uses) for the details.

### Is this an official Hint Health product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Hint Health. The server calls the Hint Health API with your own Hint Health access, so it sees only the data that your account can see.

### Can I use this server with patient data (PHI)?

No. Do not use this server with protected health information (PHI). We do not sign HIPAA Business Associate Agreements (BAAs). See [Terms, Health data](https://usefulapi.io/terms/#5-acceptable-use).

### How do I connect Hint Health to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Hint Health by UsefulAPI** and the URL `https://hint-health.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Hint practice API key** and **Environment**. Then turn on **Hint Health by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http hint-health https://hint-health.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/hint-health/#connect).

### How do I connect Hint Health to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Hint Health by UsefulAPI** and the URL `https://hint-health.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Hint practice API key** and **Environment**. Then install **Hint Health by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Hint Health MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Hint practice API key** and **Environment**. See [Before you connect](https://usefulapi.io/hint-health/#setup) for where to find them.

### Do I put my Hint Health key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Hint practice API key** and **Environment**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Hint Health credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Hint Health API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Hint Health.

### Can the AI change my Hint Health data?

All 17 Hint Health tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`hinthealth_usage_status` is free). They do not change the limits of the Hint Health API, which still apply. Each subscription covers this Hint Health server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `hinthealth_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `hinthealth_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `hinthealth_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Hint Health tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `hinthealth_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Hint Health MCP server page](https://usefulapi.io/hint-health/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
