# Addressfinder MCP server

> Autocomplete and verify NZ and AU addresses, and search NZ and AU locations in Addressfinder. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Addressfinder).

- Server URL: https://addressfinder.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/addressfinder/

## Connect Addressfinder to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Addressfinder by UsefulAPI, URL https://addressfinder.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Addressfinder%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Faddressfinder.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http addressfinder https://addressfinder.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install addressfinder@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Addressfinder by UsefulAPI' https://addressfinder.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add addressfinder --url https://addressfinder.usefulapi.io/mcp`, then `codex mcp login addressfinder`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Addressfinder by UsefulAPI, URL https://addressfinder.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Addressfinder by UsefulAPI, URL https://addressfinder.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://addressfinder.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Addressfinder API key** and **Addressfinder API secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find both in your Addressfinder Portal, under **credentials**. Your plan must include direct API access. Your key and secret are used only to call the API on your behalf and to derive a private account id; they are never shown to anyone.

## Example requests

- Is 184 Willis Street, Wellington a valid NZ address, and what is its postcode?
- Find the NZ addresses nearest to these GPS coordinates: -41.2865, 174.7762.
- Suggest AU addresses for '10 Martin pl Sydney' and show the full details of the best match.
- Which suburbs in NSW match 'Parra'?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Addressfinder server only.

## Tools (15)

### Read only (11)

- `addressfinder_nz_address_autocomplete`: NZ address autocomplete. Search NZ addresses from a partial address. Returns candidates with `a` (the address) and `pxid`. Pair each call with addressfinder\_nz\_address\_metadata: call it with the chosen pxid to load the full address.
- `addressfinder_nz_address_metadata`: NZ address metadata. Load the full metadata for one NZ address, given the pxid from addressfinder\_nz\_address\_autocomplete or addressfinder\_nz\_reverse\_geocode. Returns the parsed address parts, postcode, dpid and coordinates.
- `addressfinder_nz_address_verify`: Verify NZ address. Verify one full NZ address, which may contain typos, against the Addressfinder database. Returns the matched address and its metadata when a match exists. Each verified result is one billed Lookup.
- `addressfinder_nz_reverse_geocode`: NZ reverse geocode. Find the nearest NZ addresses to a GPS point, ordered by distance. Returns `a` and `pxid` for each. Pair with addressfinder\_nz\_address\_metadata for the chosen pxid.
- `addressfinder_nz_location_autocomplete`: NZ location autocomplete. Search NZ streets, suburbs, cities and regions (locations). Returns candidates with `a` and `pxid`. Pair each call with addressfinder\_nz\_location\_metadata for the chosen pxid. To return several location types, set the others to 0.
- `addressfinder_nz_location_metadata`: NZ location metadata. Load the metadata for one NZ location (street, suburb, city or region), given the pxid from addressfinder\_nz\_location\_autocomplete. Returns the canonical name and coordinates.
- `addressfinder_au_address_autocomplete`: AU address autocomplete. Search AU addresses from a partial address. Returns candidates with `full_address` and `id`. Pair each call with addressfinder\_au\_address\_metadata: call it with the chosen id to load the full address.
- `addressfinder_au_address_metadata`: AU address metadata. Load the full metadata for one AU address, given the id from addressfinder\_au\_address\_autocomplete. Returns the parsed address parts, postcode, coordinates and GNAF identifiers.
- `addressfinder_au_address_verify`: Verify AU address. Verify one full AU address, which may contain typos, against Australia Post PAF and Geoscape GNAF data. Returns whether it matched and the matched address. Each verified result is one billed Lookup.
- `addressfinder_au_location_autocomplete`: AU location autocomplete. Search AU streets, localities (suburbs) and states (locations). Returns candidates with `full_location` and `id`. Pair each call with addressfinder\_au\_location\_metadata for the chosen id.
- `addressfinder_au_location_metadata`: AU location metadata. Load the metadata for one AU location (street, locality or state), given the id from addressfinder\_au\_location\_autocomplete. Returns the full location, type, coordinates and state.

### Your UsefulAPI plan (4)

- `addressfinder_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `addressfinder_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Addressfinder tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `addressfinder_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Addressfinder (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `addressfinder_cancel_subscription`: Cancel the paid plan. Cancel every paid Addressfinder subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run addressfinder\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Addressfinder in Claude or ChatGPT?

Verify a customer address before saving it. Complete an address while a user types. Find the nearest NZ addresses to a map pin. Find the correct street or suburb name. See [what you can do](https://usefulapi.io/addressfinder/#uses) for the details.

### Is this an official Addressfinder product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Addressfinder. The server calls the Addressfinder API with your own Addressfinder access, so it sees only the data that your account can see.

### How do I connect Addressfinder to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Addressfinder by UsefulAPI** and the URL `https://addressfinder.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Addressfinder API key** and **Addressfinder API secret**. Then turn on **Addressfinder by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http addressfinder https://addressfinder.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/addressfinder/#connect).

### How do I connect Addressfinder to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Addressfinder by UsefulAPI** and the URL `https://addressfinder.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Addressfinder API key** and **Addressfinder API secret**. Then install **Addressfinder by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Addressfinder MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Addressfinder API key** and **Addressfinder API secret**. See [Before you connect](https://usefulapi.io/addressfinder/#setup) for where to find them.

### Do I put my Addressfinder key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Addressfinder API key** and **Addressfinder API secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Addressfinder credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Addressfinder API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Addressfinder.

### Can the AI change my Addressfinder data?

All 11 Addressfinder tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`addressfinder_usage_status` is free). They do not change the limits of the Addressfinder API, which still apply. Each subscription covers this Addressfinder server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `addressfinder_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `addressfinder_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `addressfinder_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Addressfinder tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `addressfinder_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Addressfinder MCP server page](https://usefulapi.io/addressfinder/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
