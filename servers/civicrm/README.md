# CiviCRM MCP server

> Work with your own CiviCRM: contacts, contributions, memberships, events; log activities. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by CiviCRM).

- Server URL: https://civicrm.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/civicrm/

## Connect CiviCRM to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name CiviCRM by UsefulAPI, URL https://civicrm.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=CiviCRM%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fcivicrm.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http civicrm https://civicrm.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install civicrm@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'CiviCRM by UsefulAPI' https://civicrm.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add civicrm --url https://civicrm.usefulapi.io/mcp`, then `codex mcp login civicrm`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name CiviCRM by UsefulAPI, URL https://civicrm.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name CiviCRM by UsefulAPI, URL https://civicrm.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://civicrm.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **CiviCRM site address** and **CiviCRM API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

**Site address:** the https address you log in at, for example `https://crm.example.org` (a WordPress, Drupal or Joomla site with CiviCRM inside works too; give the site's own address, or your `/wp-admin/` or `/administrator/` address if CiviCRM has no clean URLs there). **API key:** a key attached to one CiviCRM contact (**Contacts → edit the contact → API Key** with the API Key extension, or via the APIv4 Explorer). Use a dedicated contact whose role has only the permissions you want the AI to have, plus authenticate with api key. An administrator must also allow API keys under **Administer → System Settings → Authentication** (CiviCRM 5.47 or newer; AuthX in 5.36–5.46). The key is used only to call your CiviCRM on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Find the contact for jane@example.org and show her donations and memberships.
- Which memberships expire in the next 30 days?
- List the donations over 500 received this month, newest first.
- Log a phone call with contact 1042: she will renew in November.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this CiviCRM server only.

## Tools (28)

### Read only (16)

- `civicrm_whoami`: Get current contact. The CiviCRM contact this API key belongs to (contact id, display name, contact type) and how it authenticated. Everything the other tools do is limited to that contact's permissions. GET /civicrm/authx/id, then APIv4 Contact.get.
- `civicrm_search_contacts`: Search contacts. Find contacts (people, organizations, households) by a word in their name, e-mail address or phone number, optionally of one contact type. Trashed contacts are left out. Returns id, display name, type, primary e-mail and phone. APIv4 Contact.get.
- `civicrm_get_contact`: Get contact. One contact by id: name, type, job title, source, communication preferences (do not e-mail, opted out, ...), dates, plus all their e-mail addresses, phone numbers and postal addresses. APIv4 Contact.get, Email.get, Phone.get, Address.get.
- `civicrm_list_contact_notes`: List contact notes. The notes recorded on one contact (subject, text, who wrote it, when), newest first. APIv4 Note.get.
- `civicrm_list_relationships`: List contact relationships. The relationships of one contact (employee of, spouse of, volunteer for, ...) with the other contact, start and end date and whether it is active. APIv4 Relationship.get.
- `civicrm_list_contributions`: List contributions. Contributions (donations, membership dues, event fees) with contact, amount, currency, financial type, status, payment method, date and source, newest first. Filter by contact, status, financial type, date range and minimum amount. Test contributions are left out. APIv4 Contribution.get.
- `civicrm_list_memberships`: List memberships. Memberships with contact, membership type, status (New, Current, Grace, Expired, ...), join, start and end date. Filter by contact, status, type, or those ending before a date (renewal follow-up). Test memberships are left out. APIv4 Membership.get.
- `civicrm_list_events`: List events. Events with title, type, start and end date, whether active and public, maximum participants and summary. Upcoming events first when upcoming\_only is set. Template events are left out. APIv4 Event.get.
- `civicrm_list_participants`: List event participants. Event registrations with event, contact, status (Registered, Attended, Cancelled, ...), role, registration date and fee. Filter by event, contact or status. Test registrations are left out. APIv4 Participant.get.
- `civicrm_list_activities`: List activities. Activities (meetings, phone calls, e-mails, follow-ups, ...) with type, subject, status, date and details, newest first. With contact\_id: the activities that contact took part in, with their role (source, target or assignee). Otherwise all activities, optionally of one type or status. APIv4 ActivityContact.get / Activity.get.
- `civicrm_list_cases`: List cases. Cases (CiviCase) with subject, case type, status and dates. With contact\_id: the cases that contact is a client of. Needs the CiviCase component to be enabled. APIv4 CaseContact.get / Case.get.
- `civicrm_list_groups`: List groups. Contact groups (mailing lists, static groups, smart groups) with title, description, visibility and type. APIv4 Group.get.
- `civicrm_list_group_contacts`: List group members. The members of one static group (or the groups one contact belongs to): contact, group and membership status (Added, Removed, Pending). Smart groups are computed by CiviCRM and not listed here. APIv4 GroupContact.get.
- `civicrm_get_fields`: Describe an entity's fields. The fields of one CiviCRM entity (Contact, Contribution, Event, ...) including custom fields: name, label, data type, whether required, and the allowed options for a pick-list field. Use it to find the right field names for civicrm\_query and the right option names for the filters and write tools. APIv4 \<Entity\>.getFields.
- `civicrm_list_entities`: List API entities. The APIv4 entities this CiviCRM site offers (Contact, Contribution, Event, plus those of installed extensions), with a short description. Use the names with civicrm\_get\_fields and civicrm\_query. APIv4 Entity.get.
- `civicrm_query`: Query any entity. Read records of ANY CiviCRM entity with APIv4 Entity.get: choose fields, filter, sort and page. Use civicrm\_list\_entities and civicrm\_get\_fields for the names. Field names may be joined (`contact_id.display_name`, `email_primary.email`) or ask for an option's text (`status_id:label`). Examples: entity Tag; entity Campaign with where \[{field:'is\_active',op:'=',value:true}\]; entity Contribution with select \['id','total\_amount'\] and where \[{field:'total\_amount',op:'\>=',value:1000}\]. Read-only; credential fields and system entities (settings, payment processors, mailings, users) are refused.

### Changes data (8)

- `civicrm_create_contact`: Create contact. WRITE: creates ONE new contact (an individual, organization or household) and optionally its first e-mail address and phone number. Does not check for duplicates: search first with civicrm\_search\_contacts. Sends nothing. APIv4 Contact.create, Email.create, Phone.create.
- `civicrm_update_contact`: Update contact. WRITE: changes basic fields of ONE existing contact (name, job title, source, preferred language) and/or its communication preferences (do not e-mail, do not phone, do not mail, do not SMS, opted out of bulk mail). Only the fields you give are changed. Setting a do-not flag to false re-enables contact the person may have declined, so only do that on the person's request. APIv4 Contact.update.
- `civicrm_add_contact_note`: Add contact note. WRITE: adds ONE note to a contact's record, written by the contact this API key belongs to. Sends nothing. APIv4 Note.create.
- `civicrm_log_activity`: Log activity. WRITE: records ONE activity (a meeting, phone call, e-mail, follow-up, ...) with one or more contacts. It only STORES the record: an activity of type Email does not send an e-mail. Added by the contact this API key belongs to unless source\_contact\_id is given. APIv4 Activity.create.
- `civicrm_record_contribution`: Record contribution. WRITE: records ONE contribution (a donation, a payment received elsewhere) for a contact. It only STORES the financial record: no card is charged, no receipt is e-mailed, and the amount shows up in CiviCRM's reports and the contact's giving history. Check civicrm\_list\_contributions first to avoid a duplicate. APIv4 Contribution.create.
- `civicrm_create_membership`: Create membership. WRITE: gives ONE contact a membership of a type. CiviCRM works out the dates and status from the type unless you give dates. It does NOT record a payment (use civicrm\_record\_contribution for that) and sends nothing. APIv4 Membership.create.
- `civicrm_add_contact_to_group`: Add contact to group. WRITE: adds ONE contact to ONE static group. If the group is used as a mailing list, the contact will receive future mailings sent to it, so only add people who agreed. Sends nothing by itself. Adding a contact who is already in the group changes nothing; a contact who was removed from it (or is pending) is set back to Added. APIv4 GroupContact.save matched on group and contact.
- `civicrm_register_participant`: Register participant. WRITE: registers ONE contact for ONE event (a participant record). It does not check the event's capacity or fee, does not take payment and sends no confirmation e-mail. APIv4 Participant.create.

### Your UsefulAPI plan (4)

- `civicrm_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `civicrm_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the CiviCRM tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `civicrm_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for CiviCRM (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `civicrm_cancel_subscription`: Cancel the paid plan. Cancel every paid CiviCRM subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run civicrm\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with CiviCRM in Claude or ChatGPT?

Find a contact with their donations and memberships. Find large donations in a period. Check event participants. Log a call or note on a contact. Add a contact, membership or donation. Add a contact to a group or register for an event. See [what you can do](https://usefulapi.io/civicrm/#uses) for the details.

### Is this an official CiviCRM product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by CiviCRM. The server calls the CiviCRM API with your own CiviCRM access, so it sees only the data that your account can see.

### How do I connect CiviCRM to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **CiviCRM by UsefulAPI** and the URL `https://civicrm.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **CiviCRM site address** and **CiviCRM API key**. Then turn on **CiviCRM by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http civicrm https://civicrm.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/civicrm/#connect).

### How do I connect CiviCRM to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **CiviCRM by UsefulAPI** and the URL `https://civicrm.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **CiviCRM site address** and **CiviCRM API key**. Then install **CiviCRM by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted CiviCRM MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **CiviCRM site address** and **CiviCRM API key**. See [Before you connect](https://usefulapi.io/civicrm/#setup) for where to find them.

### Do I put my CiviCRM key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **CiviCRM site address** and **CiviCRM API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my CiviCRM credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the CiviCRM API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in CiviCRM.

### Can the AI change my CiviCRM data?

Yes, if you approve it. 8 of the 24 CiviCRM tools can create or change data. The other 16 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`civicrm_usage_status` is free). They do not change the limits of the CiviCRM API, which still apply. Each subscription covers this CiviCRM server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `civicrm_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `civicrm_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `civicrm_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a CiviCRM tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `civicrm_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [CiviCRM MCP server page](https://usefulapi.io/civicrm/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
