# Referral Rock MCP server

> Read Referral Rock programs, members, referrals, rewards and payouts; add members and referrals. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Referral Rock).

- Server URL: https://referral-rock.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/referral-rock/

## Connect Referral Rock to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Referral Rock by UsefulAPI, URL https://referral-rock.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Referral%20Rock%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Freferral-rock.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http referral-rock https://referral-rock.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install referral-rock@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Referral Rock by UsefulAPI' https://referral-rock.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add referral-rock --url https://referral-rock.usefulapi.io/mcp`, then `codex mcp login referral-rock`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Referral Rock by UsefulAPI, URL https://referral-rock.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Referral Rock by UsefulAPI, URL https://referral-rock.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://referral-rock.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Public API key** and **Private API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create them in Referral Rock → **Integrations → API Keys** (`app.referralrock.com/clientadmin/integrations/apikeys`). The private key is shown only once, right after you generate it. The keys act as an admin of your account; use a dedicated key pair so you can revoke it later. They are used only to call the Referral Rock API on your behalf and are never shown to anyone.

## Example requests

- Who are my top referrers by approved referrals this quarter?
- Which referrals are still pending, and how long have they been waiting?
- How much do I owe in pending reward payouts?
- Add Jane Doe (jane@example.com) as a member of my customer referral program.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Referral Rock server only.

## Tools (19)

### Read only (10)

- `referralrock_list_programs`: List referral programs. List the referral programs in the account: id, name, type (Web or Form), active flag, title, the member and referral offers and the share/widget URLs. Use the ids (or names) to filter members, referrals and rewards.
- `referralrock_get_program`: Get referral program by name. One referral program by its exact name: id, active flag, offers and URLs.
- `referralrock_list_reward_rules`: List program reward rules. The reward rules of one program: what triggers a reward (referral status, referral count or sales limits), how the amount is worked out (fixed or percent), the payout type and delivery delay.
- `referralrock_list_members`: List members (advocates). List members (the people who refer others), newest first by default, with their referral code and share URL, referral counts, rewards earned and activity dates. Filter by program, by an email / id / external id / referral code, by created date, or active vs disabled.
- `referralrock_get_member_stats`: Get member statistics. Sharing, referral and reward statistics of one member over a time period: views, shares, referrals (pending / qualified / approved), reward amounts pending and issued, last share and activity dates.
- `referralrock_list_referrals`: List referrals (leads). List referrals (the people members referred), newest first by default, with status (pending, qualified, approved, denied), amount, the referring member, notes and dates. Filter by program, status, referring member, free-text query or created date.
- `referralrock_get_referral`: Get referral. One referral by id, email address or external id (at least one is required): status, amount, referring member, notes, custom fields and dates.
- `referralrock_list_rewards`: List rewards. List rewards, newest first by default: recipient, amount, status (Pending, Processing, Issued), payout type, eligibility and issue dates, the member and referral behind it. Filter by program, member, status, recipient query or created date.
- `referralrock_list_pending_payouts`: List pending payouts. Payouts that are owed but not yet transferred: recipient, program, number of rewards and total amount. Optionally for one recipient, and optionally including rewards whose eligibility date is still in the future.
- `referralrock_list_payout_transactions`: List payout transactions. Payout transactions already transferred to program participants (type, amount, date, status, destination, vendor errors) and the balance left in the account to cover pending payouts. Optionally for one recipient or one transaction.

### Changes data (5)

- `referralrock_create_member`: Add a member to a program. WRITE: creates a new member (advocate) in a referral program and returns the member with their referral code and share URL. Not idempotent: a repeat call may create a duplicate or fail. When send\_confirmation\_email is true Referral Rock emails the member the program's confirmation email, which is a message to a real person; the default is false.
- `referralrock_update_member`: Update a member. WRITE: changes contact details of an existing member, or disables / re-enables the member (a disabled member can no longer take part in the programs). Only the fields you pass are changed. The member is found by id, referral code, or email / external id plus program\_id or program\_name; Referral Rock updates it only when it is uniquely identified.
- `referralrock_create_referral`: Add a referral. WRITE: adds a referral (a lead) to the program of the member who owns the given referral code, as if the lead had used that member's link. A status of qualified or approved can trigger the program's configured rewards for the member, which is a financial commitment, so leave status out (new referrals start as pending) unless you mean it. Not idempotent.
- `referralrock_update_referral`: Update a referral (status, amount, notes). WRITE: changes the status, amount or notes of an existing referral. Moving a referral to qualified or approved can trigger the program's configured rewards for the referring member (a financial commitment that may be paid out automatically), and denied stops them: confirm with the user first. Only the fields you pass are changed. The referral is found by id, or by external id / email plus program\_id or program\_name.
- `referralrock_record_customer`: Record a customer purchase. WRITE: reports a paying customer to Referral Rock. A customer whose email matches a pending referral turns that referral to approved, which triggers the program's configured rewards for the referring member (a financial commitment that may be paid out automatically). A customer with no matching referral is added as a pre-loaded member to every program that has Preload New Customers on. Returns the outcome per customer (ReferralApproved, MemberPreloaded, Skipped…). Not idempotent.

### Your UsefulAPI plan (4)

- `referralrock_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `referralrock_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Referral Rock tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `referralrock_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Referral Rock (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `referralrock_cancel_subscription`: Cancel the paid plan. Cancel every paid Referral Rock subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run referralrock\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Referral Rock in Claude or ChatGPT?

Find your top referrers. Check which referrals are pending. See how much you owe in reward payouts. Review programs and their reward rules. Add a member, or add or update a referral. See [what you can do](https://usefulapi.io/referral-rock/#uses) for the details.

### Is this an official Referral Rock product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Referral Rock. The server calls the Referral Rock API with your own Referral Rock access, so it sees only the data that your account can see.

### How do I connect Referral Rock to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Referral Rock by UsefulAPI** and the URL `https://referral-rock.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Public API key** and **Private API key**. Then turn on **Referral Rock by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http referral-rock https://referral-rock.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/referral-rock/#connect).

### How do I connect Referral Rock to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Referral Rock by UsefulAPI** and the URL `https://referral-rock.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Public API key** and **Private API key**. Then install **Referral Rock by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Referral Rock MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Public API key** and **Private API key**. See [Before you connect](https://usefulapi.io/referral-rock/#setup) for where to find them.

### Do I put my Referral Rock key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Public API key** and **Private API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Referral Rock credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Referral Rock API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Referral Rock.

### Can the AI change my Referral Rock data?

Yes, if you approve it. 5 of the 15 Referral Rock tools can create or change data. The other 10 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`referralrock_usage_status` is free). They do not change the limits of the Referral Rock API, which still apply. Each subscription covers this Referral Rock server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `referralrock_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `referralrock_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `referralrock_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Referral Rock tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `referralrock_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Referral Rock MCP server page](https://usefulapi.io/referral-rock/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
