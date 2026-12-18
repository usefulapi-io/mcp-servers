# Buttondown MCP server

> Read Buttondown subscribers, emails, analytics and automations; add subscribers; write email drafts. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Buttondown).

- Server URL: https://buttondown.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/buttondown/

## Connect Buttondown to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Buttondown by UsefulAPI, URL https://buttondown.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Buttondown%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fbuttondown.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http buttondown https://buttondown.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install buttondown@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Buttondown by UsefulAPI' https://buttondown.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add buttondown --url https://buttondown.usefulapi.io/mcp`, then `codex mcp login buttondown`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Buttondown by UsefulAPI, URL https://buttondown.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Buttondown by UsefulAPI, URL https://buttondown.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://buttondown.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Buttondown API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find your key at [buttondown.com/keys](https://buttondown.com/keys). A key with write access to subscribers, emails, tags and surveys makes every tool work (segment writes have no permission area of their own); a read-only key works for the read tools. Your key is used only to call the Buttondown API on your behalf; it is never shown to anyone.

## Example requests

- How many subscribers do I have and who joined this week?
- How did my last newsletter perform on opens and clicks?
- Which drafts and scheduled emails do I have right now?
- Write a draft email called June Update with a short intro.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Buttondown server only.

## Tools (33)

### Read only (20)

- `buttondown_get_account`: Get account. The Buttondown account this API key belongs to: username and e-mail address.
- `buttondown_list_newsletters`: List newsletters. List the newsletters on the account with name, username, domains, sender, locale and timezone. The newsletter's API key, custom CSS and e-mail templates are never returned.
- `buttondown_get_newsletter`: Get newsletter. One newsletter by id (settings and identity only; no API key, CSS or templates).
- `buttondown_list_subscribers`: List subscribers. List or search subscribers (newest first by default) with e-mail, type (regular, unactivated, unsubscribed, premium, ...), tags, notes, metadata, source, open/click rates and dates. Filter by e-mail text, type, tag, signup date or domain.
- `buttondown_get_subscriber`: Get subscriber. One subscriber by id or by e-mail address: type, tags, notes, metadata, source, engagement and lifecycle dates.
- `buttondown_list_emails`: List emails. List emails (drafts, scheduled and sent), newest first by default, with subject, status, publish date, slug, archive URL and analytics summary. The body is left out unless include\_body is set. Filter by status, subject text or date.
- `buttondown_get_email`: Get email. One email by id with its full body, subject, status, publish date, slug, archive settings and analytics summary.
- `buttondown_get_email_analytics`: Get email analytics. Delivery and engagement numbers for one sent email: recipients, deliveries, opens, clicks, failures, unsubscriptions, complaints, replies, page views.
- `buttondown_list_tags`: List tags. List subscriber tags with name, color, descriptions and whether subscribers can edit them.
- `buttondown_get_tag_analytics`: Get tag analytics. Subscribers created, open rate and click rate for one tag.
- `buttondown_list_automations`: List automations. List automations (welcome sequences and other triggered e-mails) with name, status, trigger, actions and filters (webhook URLs in actions are shown by host only). Read-only: automations are not started or changed.
- `buttondown_get_automation`: Get automation. One automation by id with its trigger, actions and filters.
- `buttondown_get_automation_analytics`: Get automation analytics. Performance numbers for one automation.
- `buttondown_list_surveys`: List surveys. List surveys with question, answers, status and response count.
- `buttondown_list_survey_responses`: List survey responses. List survey responses (who answered what), optionally for one survey, email or subscriber.
- `buttondown_list_segments`: List segments. List saved subscriber segments with name, description and filters.
- `buttondown_list_forms`: List forms. List sign-up forms with title, slug, status, tags and subscriber counts.
- `buttondown_list_snippets`: List snippets. List reusable content snippets with identifier, name, mode and how often each is referenced.
- `buttondown_list_webhooks`: List webhooks. List configured webhooks with status and subscribed event types. The signing key is never returned and the URL is shown by host only.
- `buttondown_list_events`: List email events. List delivery events (delivered, opened, clicked, bounced, unsubscribed, ...), newest first, optionally for one email or subscriber.

### Changes data (9)

- `buttondown_add_subscriber`: Add a subscriber. WRITE: add ONE subscriber by e-mail address. No subscriber type is set, so Buttondown applies the newsletter's normal sign-up rules (double opt-in: the subscriber is typically created as unactivated and Buttondown e-mails THAT ONE address a confirmation message; opt-in is never bypassed, nor is the firewall). Only add people who asked to subscribe. Creating a subscriber (and its tags) can also start the newsletter's own automations, which may e-mail that one subscriber. An existing e-mail is left untouched (error, no overwrite). Optional tags (a tag that does not exist is created, which needs a plan with tags), a private note and metadata. Buttondown limits creation to 100 subscribers per day.
- `buttondown_update_subscriber`: Update a subscriber's tags, notes or metadata. WRITE: change ONE subscriber's tags, private note or metadata. Tags are merged (add\_tags / remove\_tags change only those names; the others stay). A given note or metadata replaces the existing value (destructive for that field). The subscriber's type (unsubscribe, block, ...) and e-mail address cannot be changed here, and this tool sends nothing itself; but a tag, note or metadata change can start the newsletter's own automations (for example a tag-triggered welcome sequence), which may e-mail that one subscriber.
- `buttondown_create_email_draft`: Create an email draft. WRITE: create a DRAFT email (status always "draft"). Nothing is sent or scheduled and no subscriber is e-mailed; to send it, the user must open the draft in Buttondown and send it there. This server has no tool that sends or schedules email. Body is Markdown or HTML.
- `buttondown_update_email_draft`: Edit an email draft. WRITE: edit the subject, body, description, slug or preview image of an email that is still a DRAFT (replaces those fields; the previous text is lost unless Buttondown's email history is used). Refuses any email that is not a draft, and never changes status or publish date, so nothing is sent or scheduled.
- `buttondown_create_tag`: Create a tag. WRITE: create a subscriber tag (needs a Buttondown plan with tags). An existing tag with the same name is returned as an error and not changed.
- `buttondown_create_survey`: Create a survey. WRITE: create a survey (one question with answer choices that emails can ask subscribers). This tool sends no email itself. An identifier already in use is refused (identifier\_already\_exists) and nothing is created.
- `buttondown_update_survey`: Edit a survey. WRITE: edit a survey's answers, notes, status, response cadence, input type or freeform/shuffle settings. The question and identifier cannot be changed. Answers given replace the whole old list. Reads the survey first and returns the previous values. This tool sends no email itself.
- `buttondown_create_segment`: Create a segment. WRITE: create a saved subscriber segment (a named audience rule for later emails). This tool sends no email itself. A name already in use is refused by Buttondown and nothing is created.
- `buttondown_update_segment`: Edit a segment. WRITE: edit a saved segment's name, description or audience rule. A rule given replaces the whole old rule. Reads the segment first and returns the previous values. This tool sends no email itself.

### Your UsefulAPI plan (4)

- `buttondown_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `buttondown_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Buttondown tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `buttondown_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Buttondown (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `buttondown_cancel_subscription`: Cancel the paid plan. Cancel every paid Buttondown subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run buttondown\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Buttondown in Claude or ChatGPT?

See how a newsletter email performed. Find and review subscribers. Add a subscriber or change tags and notes. Write or edit an email draft. Review automations and surveys. Compare tags by engagement. See [what you can do](https://usefulapi.io/buttondown/#uses) for the details.

### Is this an official Buttondown product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Buttondown. The server calls the Buttondown API with your own Buttondown access, so it sees only the data that your account can see.

### How do I connect Buttondown to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Buttondown by UsefulAPI** and the URL `https://buttondown.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Buttondown API key**. Then turn on **Buttondown by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http buttondown https://buttondown.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/buttondown/#connect).

### How do I connect Buttondown to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Buttondown by UsefulAPI** and the URL `https://buttondown.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Buttondown API key**. Then install **Buttondown by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Buttondown MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Buttondown API key**. See [Before you connect](https://usefulapi.io/buttondown/#setup) for where to find it.

### Do I put my Buttondown key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Buttondown API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Buttondown credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Buttondown API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Buttondown.

### Can the AI change my Buttondown data?

Yes, if you approve it. 9 of the 29 Buttondown tools can create or change data. The other 20 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`buttondown_usage_status` is free). They do not change the limits of the Buttondown API, which still apply. Each subscription covers this Buttondown server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `buttondown_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `buttondown_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `buttondown_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Buttondown tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `buttondown_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Buttondown MCP server page](https://usefulapi.io/buttondown/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
