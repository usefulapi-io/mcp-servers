# ReciPal MCP server

> Read recipes, nutrition and inventory, manage ingredients and costs, and render ReciPal labels. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by ReciPal).

- Server URL: https://recipal.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/recipal/

## Connect ReciPal to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name ReciPal by UsefulAPI, URL https://recipal.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=ReciPal%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Frecipal.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http recipal https://recipal.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install recipal@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'ReciPal by UsefulAPI' https://recipal.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add recipal --url https://recipal.usefulapi.io/mcp`, then `codex mcp login recipal`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name ReciPal by UsefulAPI, URL https://recipal.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name ReciPal by UsefulAPI, URL https://recipal.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://recipal.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **ReciPal API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in ReciPal under **Account Settings** (API access). API access needs a paid ReciPal subscription, and the key works for that one account. Use a key you authorize for this connection. Recipes, formulations, costs, nutrition, labels and stock records you request pass to your chosen AI client and its LLM provider; the API key is not sent to the LLM. When requested, tools create or change recipes, ingredient lines, ingredients and costs, remove recipe lines, and start label renders. Changes can affect derived labels in other recipes. Review nutrition and allergens before using labels on products. Every request, including login and render-status checks, spends vendor quota and is never retried. Inventory needs the vendor inventory plan. Revoke or reset the key in ReciPal to stop access; a new key starts a new usage/billing identity.

## Example requests

- Which of my recipes contain milk or tree nuts?
- Copy my Granola Bar recipe, scale it 5x and call it Granola Bar Batch.
- Which raw materials will run out within three weeks?
- Raise the cost of butter to $4.20 per lb from next Monday.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per ReciPal API key, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per ReciPal API key, 100,000 tool calls / month
- Max: $95/mo · $950/yr per ReciPal API key, 1,000,000 tool calls / month

Each paid plan covers this ReciPal server only.

## Tools (34)

### Read only (17)

- `recipal_list_recipes`: List recipes. List your recipes (products) with yield, servings, cost per batch/package and the headline per-serving nutrition (calories, fat, sodium, carbohydrate, protein). Sorted by last update by default. Set full=true for the complete object with every nutrient. Pages of up to 20; a page with fewer rows is the last.
- `recipal_get_recipe`: Get recipe. One recipe in full: yield, servings, packages, allergens, costs (ingredient + packaging/labor/overhead), ingredient list, tags, primary label path and the complete per-serving nutrition.
- `recipal_list_recipe_ingredients`: List recipe ingredients. The formula of one recipe: every recipe ingredient line with ingredient id, name, quantity, unit, waste %, total grams and the display name per label language. Use the line ids with recipal\_update\_recipe\_ingredient.
- `recipal_get_recipe_ingredient`: Get recipe ingredient. One ingredient line of a recipe, including units\_and\_grams (the units you can use for it, each with its weight in grams).
- `recipal_list_ingredients`: List ingredients. List your own ingredients (custom and subrecipe ingredients) with allergens, units and headline nutrition per 100 g. Set full=true for every nutrient. Archived ones are hidden unless asked for.
- `recipal_get_ingredient`: Get ingredient. One ingredient in full (yours or a public one): allergens, ingredient-list text, custom units, and every nutrient per 100 grams.
- `recipal_list_ingredient_costs`: List costs of an ingredient. The cost history of one ingredient: effective date, quantity, unit, price and shipping per entry (the entry with the latest effective\_at not in the future is the active one).
- `recipal_list_current_ingredient_costs`: List current ingredient costs. The currently active cost of every ingredient (one entry per ingredient): price, shipping, quantity and unit.
- `recipal_get_ingredient_cost`: Get ingredient cost. One ingredient cost entry by id.
- `recipal_get_label`: Get label. A recipe's saved nutrition-facts label settings (format, which rows show, styling) plus the computed nutrition claims (e.g. Fat Free) and ingredient list per language. The token is the last part of the recipe's primary\_label path (/api/v1/labels/{token}). Optionally compute claims and ingredient list for another format.
- `recipal_get_label_render_status`: Get label render status. Status of a label render started with recipal\_start\_label\_render: waiting, processing, ready or error. When ready, url is a temporary presigned download link. Poll about once a second; each poll counts toward the weekly request limit.
- `recipal_list_inventories`: List raw-material inventory. Raw-material (ingredient) stock rows: quantity on hand, weeks remaining, daily consumption, quantity on order, reorder risk (safe, warning, critical), reorder level and the on-hand value. Needs an inventory plan (otherwise 403 INVENTORY\_PLAN\_REQUIRED). By default sorted by weeks remaining, lowest first.
- `recipal_get_inventory`: Get raw-material inventory row. One raw-material stock row by id (quantity, unit, weeks remaining, reorder guideline, on-hand value). Needs an inventory plan.
- `recipal_list_inventory_tags`: List ingredient tags. Ingredient tags in use with the number of ingredients carrying each, most used first. Use them to filter recipal\_list\_inventories. Needs an inventory plan.
- `recipal_list_finished_goods`: List finished goods inventory. Finished-goods stock rows: recipe, quantity on hand, unit, total packages, lot-code settings, case/pallet sizes and the on-hand value. Needs an inventory plan.
- `recipal_get_finished_good`: Get finished goods row. One finished-goods stock row by id. Needs an inventory plan.
- `recipal_list_finished_good_tags`: List recipe tags. Recipe tags in use with the number of recipes carrying each, most used first. Use them to filter recipal\_list\_finished\_goods. Needs an inventory plan.

### Changes data (13)

- `recipal_start_label_render`: Start label render. WRITE (render job): start rendering a recipe's nutrition label as a PDF or PNG and return the render status with a token. Always asynchronous: poll recipal\_get\_label\_render\_status with the token until status is ready, then give the user the temporary download url. Each account may run 5 renders in parallel.
- `recipal_create_recipe`: Create recipe. WRITE: create a new, empty recipe (add ingredient lines with recipal\_add\_recipe\_ingredient, or use recipal\_create\_recipe\_from\_ingredients to do both at once). All fields are optional. Creates a record in your ReciPal account; it counts against the plan's recipe allowance.
- `recipal_update_recipe`: Update recipe. WRITE: change fields of one recipe; fields you leave out stay unchanged. package\_yield\_quantity "default" sets the package weight to the total weight of the current ingredients (no moisture loss accounted for); ingredient\_list "default" rebuilds the label ingredient list in descending weight order. Changes labels and costs of this recipe. Tags cannot be set here.
- `recipal_scale_recipe`: Copy or scale recipe. WRITE: create a NEW recipe as a copy of an existing one, with every ingredient quantity and the yield multiplied by scale\_amount (1 = plain copy; per-serving nutrition stays the same; scaling down cannot take packages below 1). Costs and tags carry over. The original is not changed. Without a name the copy is called "\<name\> (copy)" or "\<name\> \<n\>x".
- `recipal_create_recipe_from_ingredients`: Create recipe with ingredients. WRITE: create a new recipe and its ingredient lines in one call. ingredients lists ingredient ids with the weight of each in grams. Optional yield, servings and packaging fields as in recipal\_create\_recipe. Creates a record in your ReciPal account.
- `recipal_create_subrecipe`: Turn recipe into subrecipe. WRITE: turn a recipe into an ingredient (a subrecipe) with its nutrition, costing and ingredient list, so it can be used inside other recipes. Later changes to the recipe flow through to the ingredient. Fails if the recipe is empty. Returns the new ingredient.
- `recipal_add_recipe_ingredient`: Add ingredient to recipe. WRITE: add an ingredient line to a recipe, by unit and quantity (the unit must be one the ingredient offers, e.g. "1 cup" or "1 gram"; see units\_and\_grams from recipal\_get\_recipe\_ingredient or valid\_units from recipal\_get\_ingredient) or directly by total\_grams (overrides unit and quantity). Changes the recipe's nutrition, label and cost.
- `recipal_update_recipe_ingredient`: Update recipe ingredient amount. WRITE: change the AMOUNT of one ingredient line in a recipe (unit, quantity, waste or total\_grams; total\_grams overrides unit and quantity). It cannot swap the ingredient: remove the line and add another instead. Changes the recipe's nutrition, label and cost.
- `recipal_remove_recipe_ingredient`: Remove ingredient from recipe. WRITE (destructive): permanently remove one ingredient line from a recipe. It cannot be undone, but the same ingredient can be added back (with recipal\_add\_recipe\_ingredient). Changes the recipe's nutrition, label and cost. The ingredient itself is not deleted.
- `recipal_create_ingredient`: Create ingredient. WRITE: create a custom ingredient (private to your account) with its nutrition facts. For a food ingredient give nutrition\_unit and nutrition\_quantity (the serving the nutrients are entered for, e.g. 1 cup; for units beyond gram/oz/lb/kg add them in measures first) and all required nutrients. food and non\_food cannot be changed later. Non-food items: set food=false and non\_food to labor, packaging, safety, other\_hourly or other\_fixed.
- `recipal_update_ingredient`: Update ingredient. WRITE: change fields of one of YOUR ingredients (public ingredients cannot be edited); fields you leave out stay unchanged. If nutrition\_unit, nutrition\_quantity or their measure change, nutrients you do not pass are rescaled to keep the same amount per serving. measures REPLACES the whole list of custom units, so send them all. Setting archived true hides the ingredient from lists; false restores it. The change flows into every recipe using the ingredient.
- `recipal_create_ingredient_cost`: Add ingredient cost. WRITE: add a price for an ingredient that becomes active on effective\_at (the active cost is the one with the latest effective\_at not after the date; one cost per ingredient per date). price and shipping are per quantity x unit. Changes the cost of every recipe using the ingredient from that date. Not allowed for subrecipe ingredients.
- `recipal_update_ingredient_cost`: Update ingredient cost. WRITE: change an existing ingredient cost entry (date, unit, quantity, price, shipping); fields you leave out stay unchanged. Changes recipe costs that depend on it. Not allowed for subrecipe ingredients.

### Your UsefulAPI plan (4)

- `recipal_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `recipal_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the ReciPal tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `recipal_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for ReciPal (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `recipal_cancel_subscription`: Cancel the paid plan. Cancel every paid ReciPal subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run recipal\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with ReciPal in Claude or ChatGPT?

Review recipe nutrition and allergens. Check raw-material stock. Copy a recipe for a larger batch. Record an ingredient price change. Render a nutrition label. See [what you can do](https://usefulapi.io/recipal/#uses) for the details.

### Is this an official ReciPal product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by ReciPal. The server calls the ReciPal API with your own ReciPal access, so it sees only the data that your account can see.

### How do I connect ReciPal to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **ReciPal by UsefulAPI** and the URL `https://recipal.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **ReciPal API key**. Then turn on **ReciPal by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http recipal https://recipal.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/recipal/#connect).

### How do I connect ReciPal to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **ReciPal by UsefulAPI** and the URL `https://recipal.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **ReciPal API key**. Then install **ReciPal by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted ReciPal MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **ReciPal API key**. See [Before you connect](https://usefulapi.io/recipal/#setup) for where to find it.

### Do I put my ReciPal key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **ReciPal API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my ReciPal credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the ReciPal API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in ReciPal.

### Can the AI change my ReciPal data?

Yes, if you approve it. 13 of the 30 ReciPal tools can create or change data. The other 17 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`recipal_usage_status` is free). They do not change the limits of the ReciPal API, which still apply. Each subscription covers this ReciPal server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `recipal_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `recipal_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `recipal_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a ReciPal tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `recipal_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [ReciPal MCP server page](https://usefulapi.io/recipal/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
