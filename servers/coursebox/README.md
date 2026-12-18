# Coursebox MCP server

> Create courses, sections and lessons, fill lessons with AI, and publish courses in Coursebox. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Coursebox).

- Server URL: https://coursebox.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/coursebox/

## Connect Coursebox to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Coursebox by UsefulAPI, URL https://coursebox.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Coursebox%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fcoursebox.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http coursebox https://coursebox.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install coursebox@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Coursebox by UsefulAPI' https://coursebox.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add coursebox --url https://coursebox.usefulapi.io/mcp`, then `codex mcp login coursebox`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Coursebox by UsefulAPI, URL https://coursebox.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Coursebox by UsefulAPI, URL https://coursebox.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://coursebox.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Coursebox portal** and **Coursebox Open API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find the key in Coursebox → **Settings → Integrations → Open API** (a Super Admin sees it; the Open API is an add-on on Pro + LMS and included on Enterprise). The portal name is the first part of your address, for example myportal in myportal.coursebox.ai. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Create a draft course called Intro to Bookkeeping with 3 modules and 2 lessons in each.
- Show the sections and lessons of my course.
- Write the first lesson for new small-business owners and add a 5-question quiz.
- Publish my course so that learners can join it.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Coursebox server only.

## Tools (16)

### Read only (1)

- `coursebox_get_course_structure`: Get course structure. Find section and lesson ids in a compact course outline, without lesson content. Each entry contains its section and one lesson, or an empty section. Filter by section\_id or an exact, case-insensitive lesson\_title; duplicate titles return all matches with their sections, so select the intended id before editing. Paging is over matching entries: follow next\_offset with the same filters while has\_more is true. API: GET /api/Blocks; outline filtering and paging are local.

### Changes data (11)

- `coursebox_create_course`: Create course. WRITE. Create an empty draft course and return it with its id. The key's user becomes owner and admin. Counts toward the plan's course limit (over the limit the call fails with 403).
- `coursebox_update_course`: Update course details. WRITE. Change course details. Only the fields you send change. Editing a published course goes live at once.
- `coursebox_create_section`: Create section. WRITE. Add a section (module) to a course and return its id. Create sections in order: position 0, 1, 2.
- `coursebox_rename_section`: Rename section. WRITE. Rename a section (module).
- `coursebox_delete_section`: Delete section. DESTRUCTIVE. Delete a section and all of its lessons. This cannot be undone.
- `coursebox_create_lesson`: Create lesson. WRITE. Add an empty lesson to the end of a section and return its id. Fill it afterwards with coursebox\_edit\_lesson\_with\_ai.
- `coursebox_move_lesson`: Move lesson. WRITE. Move a lesson to a position inside its section (0 = first).
- `coursebox_delete_lesson`: Delete lesson. DESTRUCTIVE. Delete a lesson with its content, quiz and assignment. This cannot be undone.
- `coursebox_edit_lesson_with_ai`: Edit lesson with AI. WRITE (AI, not idempotent). Fill or change ONE lesson from a plain-language instruction. Coursebox's own AI writes text, layouts, images, video, translations, quizzes and assignments. Send one lesson per call and put any exact text or exact quiz questions in the message. Returns compact save/error status and assistantMessage, without raw page content or operations. Check autosaved and save\_status before claiming the edit saved; the AI may ask a question. A failed or unknown save is an error: check the lesson before retrying. A call can take up to 5 minutes. Limit: 30 requests per minute per user.
- `coursebox_publish_course`: Publish course. WRITE. Publish a draft course. join\_status "public" lets anyone on the portal join. "private" lets learners join only when enrolled or invited. Edits after publishing go live at once. Coursebox emails the course owner a confirmation.
- `coursebox_unpublish_course`: Unpublish course. WRITE. Return a published course to draft, so learners cannot see it.

### Your UsefulAPI plan (4)

- `coursebox_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `coursebox_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Coursebox tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `coursebox_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Coursebox (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `coursebox_cancel_subscription`: Cancel the paid plan. Cancel every paid Coursebox subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run coursebox\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Coursebox in Claude or ChatGPT?

Read the outline of a course. Build a course outline. Write a lesson with AI. Rename sections and move lessons. Publish or pull back a course. See [what you can do](https://usefulapi.io/coursebox/#uses) for the details.

### Is this an official Coursebox product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Coursebox. The server calls the Coursebox API with your own Coursebox access, so it sees only the data that your account can see.

### How do I connect Coursebox to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Coursebox by UsefulAPI** and the URL `https://coursebox.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Coursebox portal** and **Coursebox Open API key**. Then turn on **Coursebox by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http coursebox https://coursebox.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/coursebox/#connect).

### How do I connect Coursebox to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Coursebox by UsefulAPI** and the URL `https://coursebox.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Coursebox portal** and **Coursebox Open API key**. Then install **Coursebox by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Coursebox MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Coursebox portal** and **Coursebox Open API key**. See [Before you connect](https://usefulapi.io/coursebox/#setup) for where to find them.

### Do I put my Coursebox key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Coursebox portal** and **Coursebox Open API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Coursebox credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Coursebox API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Coursebox.

### Can the AI change my Coursebox data?

Yes, if you approve it. 11 of the 12 Coursebox tools can create or change data. The other 1 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`coursebox_usage_status` is free). They do not change the limits of the Coursebox API, which still apply. Each subscription covers this Coursebox server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `coursebox_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `coursebox_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `coursebox_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Coursebox tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `coursebox_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Coursebox MCP server page](https://usefulapi.io/coursebox/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
