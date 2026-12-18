# Emailchef MCP server

> Read lists, contacts, campaign stats; add contacts; draft, schedule and send campaigns and SMS. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Emailchef).

- Server URL: https://emailchef.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/emailchef/

## Connect Emailchef to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Emailchef by UsefulAPI, URL https://emailchef.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Emailchef%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Femailchef.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http emailchef https://emailchef.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install emailchef@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Emailchef by UsefulAPI' https://emailchef.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add emailchef --url https://emailchef.usefulapi.io/mcp`, then `codex mcp login emailchef`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Emailchef by UsefulAPI, URL https://emailchef.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Emailchef by UsefulAPI, URL https://emailchef.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://emailchef.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Consumer Key** and **Consumer Secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create them in Emailchef → **Settings → API Keys → Create API Key** (only the account Owner can). The secret is shown once; if you lost it, delete the key and create a new one. Your keys are used only to call the Emailchef API on your behalf; they are never shown to anyone. Your Emailchef password is not needed.

## Example requests

- How many active contacts are in each of my Emailchef lists?
- Which campaigns did I send last month and how many people opened each?
- Add anna@example.com to my Newsletter list.
- Create a draft campaign from my last one and schedule it for Friday 10:00.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Emailchef server only.

## Tools (47)

### Read only (24)

- `emailchef_get_account`: Get account. The Emailchef account this API key belongs to: id, email, language, status, subscriber total, bounces and complaints.
- `emailchef_get_subscription`: Get subscription. The account's current Emailchef plan: plan name, plan expiry, contact and send limits, credits left, active/expired flags. Check this before a big send.
- `emailchef_list_senders`: List senders. List the sender identities (name, email, verification status, postal address). Campaigns and emails need a verified sender id.
- `emailchef_list_timezones`: List timezones. List Emailchef's timezones (id, name, fixed UTC offset). The id is required to schedule a campaign.
- `emailchef_list_lists`: List contact lists. List the contact lists with id, name, and counts of active, unsubscribed and bounced contacts and segments. Newest first by default.
- `emailchef_get_list`: Get list. One contact list: name, description, default sender, creation date.
- `emailchef_get_list_stats`: Get list growth stats. Daily growth of a list over a date range: total contacts per day and the daily delta. Omit the dates for the whole history.
- `emailchef_get_list_contact_counts`: Get list contact counts. How many contacts a list has by state: active, unsubscribed, bounced, reported.
- `emailchef_list_contacts`: List contacts. List the contacts of one list (id, email, name, added by, subscription date), optionally by state.
- `emailchef_get_contact`: Get contact. One contact in one list: status, email, name, IP, how it was added, when, and its custom field values.
- `emailchef_list_import_tasks`: List import tasks. List contact import tasks: list, status (DISPATCHED, COMPLETE, FAILED), progress, imported/updated/failed counts.
- `emailchef_get_import_task`: Get import task. One import task: status, progress, imported/updated/failed counts and any error message.
- `emailchef_list_predefined_fields`: List predefined fields. The built-in contact fields (email, first name, ...) with their placeholders.
- `emailchef_list_custom_fields`: List custom fields. The custom contact fields of a list: name, data type, placeholder (the key used when writing contacts), options.
- `emailchef_list_segments`: List segments. List the saved segments of a list with how many contacts match each.
- `emailchef_get_segment`: Get segment. One segment with its logic and condition groups.
- `emailchef_list_blocked`: List blocked emails. List the account's blocklist (emails that never receive email): address and reason (MANUAL, UNSUBSCRIBED, COMPLAINT).
- `emailchef_get_campaign_counts`: Get campaign counts. How many campaigns the account has by state: drafts, sent, scheduled, archived, failed.
- `emailchef_list_campaigns`: List campaigns. List email campaigns with state, recipients, delivered, unique opens and unique clicks. Without a status filter Emailchef returns only SENT and ARCHIVED campaigns; pass a status to see DRAFT, SCHEDULED, SENDING or FAILED ones.
- `emailchef_get_campaign`: Get campaign. One campaign: name, subject, HTML and text body, sender, reply-to, state, schedule, recipient lists/segments and cached sent/open/click counts.
- `emailchef_get_campaign_links`: Get campaign links. The links contained in a campaign (id, name, URL).
- `emailchef_list_campaign_engagement`: List campaign engagement. Per-contact engagement for a sent campaign: who opened, clicked, was delivered, did not open, unsubscribed, complained, or was sent to, with counts and first/last event time. Pick exactly one event.
- `emailchef_get_sms_balance`: Get SMS balance. The account's SMS credit balance and currency.
- `emailchef_get_sms_status`: Get SMS status. Delivery status of one sent SMS by message id: recipient, text, sent/done time, parts, price, state and error.

### Changes data (19)

- `emailchef_create_list`: Create list. WRITE: create a new, empty contact list. Returns the new list id.
- `emailchef_update_list`: Update list. WRITE: rename a contact list and/or change its description. Only the fields you pass change.
- `emailchef_create_contact`: Add contact to a list. WRITE: add a contact (email, name, custom fields) to a list. Only add people who agreed to receive email: an ACTIVE contact will receive the account's campaigns and automations. Returns the contact id and status.
- `emailchef_update_contact`: Update contact. WRITE: change a contact's name, state or custom fields in one list. Only the fields you pass change. Setting the status to ACTIVE re-subscribes someone: only do so with their consent.
- `emailchef_unsubscribe_contact`: Unsubscribe contact. WRITE: unsubscribe one contact from one list (it stops receiving that list's email).
- `emailchef_import_contacts`: Import contacts. WRITE: bulk-add or update up to 500 contacts in a list in one call (an existing email is updated). Each contact is an object keyed by field placeholder, e.g. {"email":"a@b.com","firstname":"Ada"}: get the placeholders from emailchef\_list\_predefined\_fields and emailchef\_list\_custom\_fields. Import only people who agreed to receive email. Runs in the background: poll emailchef\_get\_import\_task with the returned id.
- `emailchef_block_emails`: Block emails. WRITE: add up to 100 addresses to the account blocklist so they never receive email from any list. Reversible with emailchef\_unblock\_email.
- `emailchef_unblock_email`: Unblock email. WRITE: remove one address from the account blocklist so it can receive email again. Only do this for an address whose owner asked for it.
- `emailchef_create_campaign`: Create campaign (draft). WRITE: create a new campaign as a DRAFT (nothing is sent). Needs a verified sender (emailchef\_list\_senders) and at least one list. To be sendable the HTML body must contain the CAN-SPAM placeholders \[\[account:business\]\], \[\[account:address\_1\]\], \[\[account:city\]\], \[\[account:postal\_code\]\], \[\[account:country\]\] and an unsubscribe link \<a href="\[\[unsubscribe\_link\]\]"\>, otherwise the send ends FAILED. Schedule or send it afterwards.
- `emailchef_clone_campaign`: Clone campaign. WRITE: copy an existing campaign into a new DRAFT (nothing is sent). A SENT campaign cannot be cloned (Emailchef answers HTTP 500). Returns the new campaign id.
- `emailchef_update_campaign`: Update draft campaign. WRITE: change a DRAFT campaign's name, subject, body, sender, reply-to or recipient lists. Only the fields you pass change: the tool reads the campaign first and sends the complete record back, because Emailchef blanks any omitted field. Refuses a campaign that is not a DRAFT.
- `emailchef_send_test_campaign`: Send campaign test email. WRITE: email ONE test copy of a campaign to a single address. The campaign state does not change. The sender must be verified.
- `emailchef_schedule_campaign`: Schedule campaign. WRITE, SENDS EMAIL TO CUSTOMERS LATER: schedule a DRAFT campaign to go out to all its recipients at a date and time. Emailchef timezones are fixed offsets without daylight saving: pick the id (emailchef\_list\_timezones) whose offset matches the send date. Undo before it starts with emailchef\_unschedule\_campaign.
- `emailchef_unschedule_campaign`: Unschedule campaign. WRITE: cancel the schedule of a SCHEDULED campaign and bring it back to DRAFT.
- `emailchef_send_campaign`: Send campaign now. WRITE, SENDS EMAIL TO CUSTOMERS NOW AND CANNOT BE UNDONE: start sending a DRAFT (or FAILED) campaign immediately to ALL its recipients and use up plan sends. Check the recipients (emailchef\_get\_campaign), the sender and the subscription first, ideally after emailchef\_send\_test\_campaign, and send only with the user's explicit go-ahead (confirm must be true). Queued asynchronously: poll emailchef\_get\_campaign for the final state.
- `emailchef_archive_campaign`: Archive campaign. WRITE: archive a campaign (hidden from the default list; statistics are kept). Reversible with emailchef\_unarchive\_campaign.
- `emailchef_unarchive_campaign`: Restore archived campaign. WRITE: restore an archived campaign.
- `emailchef_send_email`: Send one email. WRITE, SENDS AN EMAIL NOW AND CANNOT BE UNDONE: send a single email to one recipient from a verified sender and use up plan sends. Pass text\_body and/or html\_body. The recipient does not need to be a contact. Send only with the user's explicit go-ahead (confirm must be true).
- `emailchef_send_sms`: Send SMS. WRITE, SENDS TEXT MESSAGES NOW, COSTS SMS CREDIT AND CANNOT BE UNDONE: send an SMS to 1-50 phone numbers in international format (e.g. +393331234567). Check emailchef\_get\_sms\_balance first and send only with the user's explicit go-ahead (confirm must be true). Returns a message id per recipient and the remaining balance.

### Your UsefulAPI plan (4)

- `emailchef_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `emailchef_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Emailchef tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `emailchef_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Emailchef (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `emailchef_cancel_subscription`: Cancel the paid plan. Cancel every paid Emailchef subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run emailchef\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Emailchef in Claude or ChatGPT?

Count the active contacts in each list. Review how last month's campaigns performed. Add a new subscriber to a list. Copy a draft campaign and schedule it. Check sending limits before a big send. See [what you can do](https://usefulapi.io/emailchef/#uses) for the details.

### Is this an official Emailchef product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Emailchef. The server calls the Emailchef API with your own Emailchef access, so it sees only the data that your account can see.

### How do I connect Emailchef to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Emailchef by UsefulAPI** and the URL `https://emailchef.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Consumer Key** and **Consumer Secret**. Then turn on **Emailchef by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http emailchef https://emailchef.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/emailchef/#connect).

### How do I connect Emailchef to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Emailchef by UsefulAPI** and the URL `https://emailchef.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Consumer Key** and **Consumer Secret**. Then install **Emailchef by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Emailchef MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Consumer Key** and **Consumer Secret**. See [Before you connect](https://usefulapi.io/emailchef/#setup) for where to find them.

### Do I put my Emailchef key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Consumer Key** and **Consumer Secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Emailchef credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Emailchef API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Emailchef.

### Can the AI change my Emailchef data?

Yes, if you approve it. 19 of the 43 Emailchef tools can create or change data. The other 24 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`emailchef_usage_status` is free). They do not change the limits of the Emailchef API, which still apply. Each subscription covers this Emailchef server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `emailchef_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `emailchef_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `emailchef_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Emailchef tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `emailchef_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Emailchef MCP server page](https://usefulapi.io/emailchef/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
