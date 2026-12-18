# ImageKit MCP server

> Search and read media files; add or remove tags, move, rename and upload files in ImageKit. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by ImageKit).

- Server URL: https://imagekit.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/imagekit/

## Connect ImageKit to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name ImageKit by UsefulAPI, URL https://imagekit.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=ImageKit%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fimagekit.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http imagekit https://imagekit.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install imagekit@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'ImageKit by UsefulAPI' https://imagekit.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add imagekit --url https://imagekit.usefulapi.io/mcp`, then `codex mcp login imagekit`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name ImageKit by UsefulAPI, URL https://imagekit.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name ImageKit by UsefulAPI, URL https://imagekit.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://imagekit.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **ImageKit private API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in ImageKit → **Developer options → API keys**. Use a standard key, or a restricted key with media read and write access. The key is sent to ImageKit as HTTP Basic on each call; it is never shown to anyone.

## Example requests

- Find all product images in the /products folder that have the tag sale.
- Add the tag summer-2026 to these three file ids.
- Upload this image from its public URL into /banners and tag it homepage.
- Show our ImageKit usage for last month.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this ImageKit server only.

## Tools (19)

### Read only (9)

- `imagekit_list_files`: List or search media files. List or search files and folders in the media library, with name, path, tags, size, dimensions and URLs. Use searchQuery for filters such as name, tags or path (for example: 'tags IN \["sale"\] AND createdAt \> "2026-01-01T00:00:00Z"').
- `imagekit_get_file`: Get file details. Get one file or folder: name, path, tags, custom metadata, dimensions, size, URL and publication status.
- `imagekit_get_file_metadata`: Get file metadata. Get the EXIF, IPTC, XMP and technical metadata of one uploaded file.
- `imagekit_get_metadata_from_url`: Get metadata from a remote image URL. Read the image metadata of a publicly reachable image URL without uploading it to the media library.
- `imagekit_list_file_versions`: List file versions. List the earlier versions of one file.
- `imagekit_list_custom_metadata_fields`: List custom metadata fields. List the custom metadata fields defined for the account, with their types. Use the field names in imagekit\_list\_files searches.
- `imagekit_get_usage`: Get account usage. Get bandwidth, storage, transformation and request usage for a date range. Needs a restricted key with account read access (standard keys do not include account management).
- `imagekit_get_bulk_job_status`: Get bulk job status. Check a bulk job, such as a folder copy or move, by its jobId.
- `imagekit_get_purge_status`: Get CDN purge status. Check a CDN cache purge request by its requestId.

### Changes data (6)

- `imagekit_upload_file`: Upload a file. Upload an image or file to the media library. Give exactly one of file (a public URL or a base64 string) or attachment (a file the user attached in the chat). Creates a new file each call (it does not overwrite by default). Upload host: POST https://upload.imagekit.io/api/v1/files/upload.
- `imagekit_update_file_details`: Update file tags or publication. Replace the tags of one file, or publish or unpublish it. Tags sent here replace the existing tags.
- `imagekit_add_tags`: Add tags to files. Add tags to several files at once. Existing tags stay. Adding a tag twice has no extra effect.
- `imagekit_remove_tags`: Remove tags from files. Remove tags from several files at once. Tags that are not present have no effect.
- `imagekit_move_file`: Move a file to another folder. Move one file to another folder. The file path changes, so existing links to the old path stop working.
- `imagekit_rename_file`: Rename a file. Rename one file. The file path changes, so existing links to the old name stop working.

### Your UsefulAPI plan (4)

- `imagekit_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `imagekit_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the ImageKit tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `imagekit_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for ImageKit (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `imagekit_cancel_subscription`: Cancel the paid plan. Cancel every paid ImageKit subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run imagekit\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with ImageKit in Claude or ChatGPT?

Find media files by filter or path. Add or remove tags on many files. Upload an image from a public URL. Publish, move or rename a file. Read metadata of a remote image. See [what you can do](https://usefulapi.io/imagekit/#uses) for the details.

### Is this an official ImageKit product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by ImageKit. The server calls the ImageKit API with your own ImageKit access, so it sees only the data that your account can see.

### How do I connect ImageKit to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **ImageKit by UsefulAPI** and the URL `https://imagekit.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **ImageKit private API key**. Then turn on **ImageKit by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http imagekit https://imagekit.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/imagekit/#connect).

### How do I connect ImageKit to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **ImageKit by UsefulAPI** and the URL `https://imagekit.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **ImageKit private API key**. Then install **ImageKit by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted ImageKit MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **ImageKit private API key**. See [Before you connect](https://usefulapi.io/imagekit/#setup) for where to find it.

### Do I put my ImageKit key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **ImageKit private API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my ImageKit credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the ImageKit API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in ImageKit.

### Can the AI change my ImageKit data?

Yes, if you approve it. 6 of the 15 ImageKit tools can create or change data. The other 9 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`imagekit_usage_status` is free). They do not change the limits of the ImageKit API, which still apply. Each subscription covers this ImageKit server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `imagekit_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `imagekit_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `imagekit_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a ImageKit tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `imagekit_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [ImageKit MCP server page](https://usefulapi.io/imagekit/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
