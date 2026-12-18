# Kinde MCP server

> Users, organizations, roles, permissions, applications and feature flags. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Kinde).

- Server URL: https://kinde.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/kinde/

## Connect Kinde to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Kinde by UsefulAPI, URL https://kinde.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Kinde%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fkinde.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http kinde https://kinde.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install kinde@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Kinde by UsefulAPI' https://kinde.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add kinde --url https://kinde.usefulapi.io/mcp`, then `codex mcp login kinde`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Kinde by UsefulAPI, URL https://kinde.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Kinde by UsefulAPI, URL https://kinde.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://kinde.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Kinde client secret**, **Kinde client id** and **Kinde domain (subdomain)**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Use an **M2M application** with the Management API enabled and its scopes granted. The domain is your Kinde subdomain.

## Example requests

- List the users in our account with their names and email addresses.
- Which organizations do we have in our business account?
- Show the roles in our account and the permissions attached to each role.
- Which feature flags are set for our environment right now?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr, 100,000 tool calls / month
- Max: $95/mo · $950/yr, 1,000,000 tool calls / month

Each paid plan covers this Kinde server only.

## Tools (27)

### Read only (17)

- `kinde_get_business`: Get the business. Fetch the Kinde business this token belongs to — its name, industry and timezone. A cheap way to confirm the credentials and audience are right.
- `kinde_list_users`: List users. List users in the business, optionally narrowed by email or user id.
- `kinde_get_user`: Get one user. Fetch a single user by id, optionally expanded with their organizations and identities.
- `kinde_list_organizations`: List organizations. List the organizations (tenants) in the business.
- `kinde_get_organization`: Get one organization. Fetch a single organization by its org code.
- `kinde_list_organization_users`: List an organization's users. List the users belonging to one organization, optionally filtered by the permissions or roles they hold.
- `kinde_get_user_roles_in_organization`: Get a user's roles in an organization. List the roles one user holds in one organization — the direct answer to 'what can this person do here?'.
- `kinde_get_user_permissions_in_organization`: Get a user's permissions in an organization. List the permissions one user holds in one organization.
- `kinde_list_roles`: List roles. List the roles defined in the business.
- `kinde_list_role_permissions`: List a role's permissions. List the permissions attached to one role.
- `kinde_list_permissions`: List permissions. List the permissions defined in the business.
- `kinde_list_applications`: List applications. List the applications registered in the business, with their types.
- `kinde_get_application`: Get one application. Fetch a single application by id, including its client id and login URLs.
- `kinde_list_apis`: List APIs. List the APIs registered as token audiences.
- `kinde_list_environment_feature_flags`: List environment feature flags. List the feature flags set at the environment level, with their values.
- `kinde_list_organization_feature_flags`: List an organization's feature flags. List the feature-flag overrides set for one organization.
- `kinde_list_subscribers`: List subscribers. List marketing subscribers.

### Changes data (6)

- `kinde_create_organization`: Create an organization. Create a new organization (tenant) in the business.
- `kinde_add_users_to_organization`: Add users to an organization. Add existing users to an organization, optionally with roles and permissions. Reversible by removing them.
- `kinde_grant_user_role_in_organization`: Grant a user a role in an organization. Give one user a role within one organization. Reversible with kinde\_revoke\_user\_role\_in\_organization.
- `kinde_grant_user_permission_in_organization`: Grant a user a permission in an organization. Give one user a permission within one organization. Reversible.
- `kinde_create_role`: Create a role. Create a role that can then be granted to users.
- `kinde_create_permission`: Create a permission. Create a permission that roles and users can hold.

### Your UsefulAPI plan (4)

- `kinde_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `kinde_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Kinde tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `kinde_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Kinde (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `kinde_cancel_subscription`: Cancel the paid plan. Cancel every paid Kinde subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run kinde\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Kinde in Claude or ChatGPT?

Find a user and their organizations. Check what a person can do in an organization. Review roles and their permissions. Check which feature flags are set. Create an organization and add users. Create a role or permission and grant it to a user. See [what you can do](https://usefulapi.io/kinde/#uses) for the details.

### Is this an official Kinde product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Kinde. The server calls the Kinde API with your own Kinde access, so it sees only the data that your account can see.

### How do I connect Kinde to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Kinde by UsefulAPI** and the URL `https://kinde.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Kinde client secret**, **Kinde client id** and **Kinde domain (subdomain)**. Then turn on **Kinde by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http kinde https://kinde.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/kinde/#connect).

### How do I connect Kinde to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Kinde by UsefulAPI** and the URL `https://kinde.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Kinde client secret**, **Kinde client id** and **Kinde domain (subdomain)**. Then install **Kinde by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Kinde MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Kinde client secret**, **Kinde client id** and **Kinde domain (subdomain)**. See [Before you connect](https://usefulapi.io/kinde/#setup) for where to find them.

### Do I put my Kinde key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Kinde client secret**, **Kinde client id** and **Kinde domain (subdomain)**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Kinde credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Kinde API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Kinde.

### Can the AI change my Kinde data?

Yes, if you approve it. 6 of the 23 Kinde tools can create or change data. The other 17 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`kinde_usage_status` is free). They do not change the limits of the Kinde API, which still apply. Each subscription covers this Kinde server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `kinde_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `kinde_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `kinde_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Kinde tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `kinde_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Kinde MCP server page](https://usefulapi.io/kinde/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
