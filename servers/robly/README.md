# Robly MCP server

> Find Robly contacts and lists; subscribe, update and move contacts between lists. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Robly).

- Server URL: https://robly.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/robly/

## Connect Robly to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Robly by UsefulAPI, URL https://robly.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Robly%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Frobly.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http robly https://robly.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install robly@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Robly by UsefulAPI' https://robly.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add robly --url https://robly.usefulapi.io/mcp`, then `codex mcp login robly`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Robly by UsefulAPI, URL https://robly.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Robly by UsefulAPI, URL https://robly.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://robly.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Robly API ID** and **Robly API Key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Both are shown in Robly under **My Account**. If there is no key yet, or you need a new one, email support@robly.com from your login address. Use the API ID and key, never your Robly password. They are used only to call the Robly API on your behalf and are never shown to anyone.

## Example requests

- Which contacts joined my Robly account this week, and which lists are they on?
- Is jane@example.com subscribed, and which lists is she on?
- Add john@example.com to the Newsletter list with the first name John.
- Create a list called Fall Webinar and put these three contacts on it.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Robly server only.

## Tools (17)

### Read only (6)

- `robly_list_contacts`: List contacts. List contacts (members) of the Robly account, newest first as Robly orders them: id, email, subscribed/deleted flags, subscription date, sign-up source, timestamps. Filter by status, by list, or by last-updated time; optionally include each contact's lists and data fields. Pages with limit (max 100) and offset: pass next\_offset from the previous reply. Robly does not return a total.
- `robly_find_contact`: Find contact. Look up one contact by email address or member id: status, subscription date, sign-up source and, on request, the lists and data fields. Returns found: false when Robly has no such contact.
- `robly_check_list_membership`: Check list membership. Whether one contact (by email or member id) is on one list.
- `robly_list_sub_lists`: List sub lists. List the account's sub lists (the lists contacts belong to): id, name, position, timestamps. Public lists only unless include\_all is true. Use the ids for list filters and for adding contacts.
- `robly_list_fields`: List data fields. List the contact data fields (First Name, Last Name, custom fields): id, label, type, required flag and the user\_tag that robly\_subscribe\_contact and robly\_update\_contact use as the field key.
- `robly_get_signup_form`: Get sign-up form. The data fields and sub lists a new subscriber can be given through the sign-up API (public ones unless include\_all is true).

### Changes data (7)

- `robly_subscribe_contact`: Subscribe contact. WRITE: add a new subscribed contact (or re-submit an existing one through the sign-up form). With double\_opt\_in Robly EMAILS the contact a confirmation link first; with welcome\_email it EMAILS the welcome message right away; with include\_autoresponder it triggers matching autoresponders, which email the contact. Only subscribe people who agreed to receive email. Field values go in `fields`, keyed by the user\_tag from robly\_list\_fields (for example fname, lname).
- `robly_add_contact_to_list`: Add contact to list. WRITE: put an existing contact on a list. With include\_autoresponder Robly triggers autoresponders matching the newly listed contact, which EMAIL the contact.
- `robly_remove_contact_from_list`: Remove contact from list. WRITE: take a contact off one list (the contact itself is kept).
- `robly_update_contact`: Update contact. WRITE: change an existing contact's data fields and/or list memberships in one call. Name the contact by member\_id (look it up with robly\_find\_contact). `fields` are keyed by user\_tag (robly\_list\_fields); the email address cannot be changed here. add\_to\_list\_ids puts the contact on those lists, remove\_from\_list\_ids takes it off them. remove\_from\_all\_other\_lists also removes the contact from every list NOT named in add\_to\_list\_ids (requires add\_to\_list\_ids). include\_autoresponder triggers autoresponders that EMAIL the contact.
- `robly_unsubscribe_contact`: Unsubscribe contact. WRITE: unsubscribe a contact so Robly stops emailing it. Robly's API cannot undo this: an unsubscribed contact can only come back through a sign-up form. Use it for a contact that asked to stop.
- `robly_create_sub_list`: Create sub list. WRITE: create a new, empty sub list. Robly does not say whether a list with the same name already exists, so check robly\_list\_sub\_lists first.
- `robly_rename_sub_list`: Rename sub list. WRITE: rename a sub list.

### Your UsefulAPI plan (4)

- `robly_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `robly_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Robly tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `robly_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Robly (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `robly_cancel_subscription`: Cancel the paid plan. Cancel every paid Robly subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run robly\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Robly in Claude or ChatGPT?

Check if a person is subscribed and on which lists. See who joined recently and on which lists. Subscribe a contact to a list. Update a contact or take it off a list. Create or rename a list. Unsubscribe a contact who asked to stop. See [what you can do](https://usefulapi.io/robly/#uses) for the details.

### Is this an official Robly product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Robly. The server calls the Robly API with your own Robly access, so it sees only the data that your account can see.

### How do I connect Robly to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Robly by UsefulAPI** and the URL `https://robly.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Robly API ID** and **Robly API Key**. Then turn on **Robly by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http robly https://robly.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/robly/#connect).

### How do I connect Robly to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Robly by UsefulAPI** and the URL `https://robly.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Robly API ID** and **Robly API Key**. Then install **Robly by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Robly MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Robly API ID** and **Robly API Key**. See [Before you connect](https://usefulapi.io/robly/#setup) for where to find them.

### Do I put my Robly key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Robly API ID** and **Robly API Key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Robly credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Robly API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Robly.

### Can the AI change my Robly data?

Yes, if you approve it. 7 of the 13 Robly tools can create or change data. The other 6 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`robly_usage_status` is free). They do not change the limits of the Robly API, which still apply. Each subscription covers this Robly server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `robly_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `robly_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `robly_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Robly tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `robly_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Robly MCP server page](https://usefulapi.io/robly/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
