# Kommo MCP by UsefulAPI

> UsefulAPI is an independent service. It is not affiliated with or endorsed by Kommo.

Use your [Kommo](https://kommo.com) account from Claude, Cursor, or any MCP client. Read leads, contacts, companies, tasks and pipelines, and create or update leads. Hosted, no local install: connect with your own credentials.

**Live endpoint:** `https://kommo.usefulapi.io/mcp` · **Homepage:** https://usefulapi.io

## Connect

- **Claude** (claude.ai, Desktop): open **Customize → Connectors**, click **+ Add → Add custom connector**, and paste `https://kommo.usefulapi.io/mcp`.
- **Claude Code:** `claude mcp add --transport http kommo https://kommo.usefulapi.io/mcp`, then run `/mcp` to log in.
- **VS Code:** [Add to VS Code](https://vscode.dev/redirect/mcp/install?name=kommo&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fkommo.usefulapi.io%2Fmcp%22%7D).
- **Cursor and other clients:** add the URL as a remote MCP server:

```json
{
  "mcpServers": {
    "kommo": {
      "url": "https://kommo.usefulapi.io/mcp"
    }
  }
}
```

Add only the URL. Do not add an `Authorization` header or an API key to the client config: the server signs you in with OAuth, and the login page asks for your Kommo credentials.

Step-by-step setup, where to find your credentials, and FAQ: https://usefulapi.io/kommo/

<!-- connect:end (generated above, edit below) -->

On first connect you provide your **account subdomain** (the `yourcompany` part of `yourcompany.kommo.com`) and a **long-lived token** (Settings → Integrations → a private integration → Keys and scopes → Generate long-lived token; only an account administrator can create it). The server validates it and stores it per user. No keys go in config files.

## Tools

| Tool | Type | What it does |
|------|------|--------------|
| `kommo_get_account` | read | Get account |
| `kommo_list_pipelines` | read | List pipelines |
| `kommo_list_users` | read | List users |
| `kommo_list_custom_fields` | read | List custom fields |
| `kommo_list_leads` | read | List leads |
| `kommo_get_lead` | read | Get lead |
| `kommo_list_contacts` | read | List contacts |
| `kommo_get_contact` | read | Get contact |
| `kommo_list_companies` | read | List companies |
| `kommo_get_company` | read | Get company |
| `kommo_list_tasks` | read | List tasks |
| `kommo_list_notes` | read | List notes |
| `kommo_list_conversations` | read | List conversations |
| `kommo_get_conversation` | read | Get conversation |
| `kommo_create_lead` | **write** | Create lead |
| `kommo_update_lead` | **write** | Update lead |
| `kommo_close_conversation` | **write** | Close conversation |
| `kommo_create_contact` | **write** | Create contact |
| `kommo_update_contact` | **write** | Update contact |
| `kommo_create_company` | **write** | Create company |
| `kommo_update_company` | **write** | Update company |
| `kommo_create_task` | **write** | Create task |
| `kommo_update_task` | **write** | Update task |
| `kommo_create_custom_field` | **write** | Create custom field |
| `kommo_update_custom_field` | **write** | Update custom field |
| `kommo_create_pipeline_stage` | **write** | Create pipeline stage |
| `kommo_update_pipeline_stage` | **write** | Update pipeline stage |
| `kommo_get_account_context` | read | Get account context |
| `kommo_get_lead_context` | read | Get lead context |
| `kommo_list_events` | read | List events |
| `kommo_get_lead_timeline` | read | Get lead timeline |
| `kommo_get_pipeline_brief` | read | Get pipeline brief |
| `kommo_list_stagnant_leads` | read | List stagnant leads |
| `kommo_read_messages` | read | Read messages |
| `kommo_list_unanswered_conversations` | read | List unanswered conversations |
| `kommo_send_message` | **write** | Send message |
| `kommo_list_chat_templates` | read | List chat templates |
| `kommo_create_chat_template` | **write** | Create chat template |
| `kommo_submit_template_review` | **write** | Submit template review |
| `kommo_add_notes` | **write** | Add notes |
| `kommo_update_note` | **write** | Update note |
| `kommo_pin_note` | **write** | Pin note |
| `kommo_create_leads` | **write** | Create leads |
| `kommo_update_leads` | **write** | Update leads |
| `kommo_create_contacts` | **write** | Create contacts |
| `kommo_update_contacts` | **write** | Update contacts |
| `kommo_create_companies` | **write** | Create companies |
| `kommo_update_companies` | **write** | Update companies |
| `kommo_create_tasks` | **write** | Create tasks |
| `kommo_update_tasks` | **write** | Update tasks |
| `kommo_link_records` | **write** | Link records |
| `kommo_unlink_records` | **write** | Unlink records |
| `kommo_search_products` | read | Search products |
| `kommo_create_product` | **write** | Create product |
| `kommo_update_product` | **write** | Update product |
| `kommo_set_lead_products` | **write** | Set lead products |
| `kommo_remove_lead_products` | **write** | Remove lead products |
| `kommo_list_tags` | read | List tags |
| `kommo_update_tags` | **write** | Update tags |
| `kommo_list_incoming_leads` | read | List incoming leads |
| `kommo_accept_incoming_lead` | **write** | Accept incoming lead |
| `kommo_decline_incoming_leads` | **write** | Decline incoming leads |
| `kommo_link_incoming_lead` | **write** | Link incoming lead |
| `kommo_log_call` | **write** | Log call |
| `kommo_list_files` | read | List files |
| `kommo_list_record_files` | read | List record files |
| `kommo_attach_files` | **write** | Attach files |
| `kommo_detach_files` | **write** | Detach files |
| `kommo_list_salesbots` | read | List Salesbots |
| `kommo_run_salesbots` | **write** | Run Salesbots |
| `kommo_stop_salesbot` | **write** | Stop Salesbot |
| `kommo_list_webhooks` | read | List webhooks |
| `kommo_subscribe_webhook` | **write** | Subscribe webhook |
| `kommo_unsubscribe_webhook` | **write** | Unsubscribe webhook |
| `kommo_create_pipeline` | **write** | Create pipeline |
| `kommo_update_pipeline` | **write** | Update pipeline |
| `kommo_delete_pipeline` | **write** | Delete pipeline |
| `kommo_delete_pipeline_stage` | **write** | Delete pipeline stage |
| `kommo_delete_custom_field` | **write** | Delete custom field |
| `kommo_list_field_groups` | read | List field groups |
| `kommo_save_field_group` | **write** | Save field group |
| `kommo_delete_field_group` | **write** | Delete field group |
| `kommo_list_loss_reasons` | read | List loss reasons |
| `kommo_save_loss_reason` | **write** | Save loss reason |
| `kommo_delete_loss_reason` | **write** | Delete loss reason |
| `kommo_usage_status` | meta | Usage status (free-tier meter) |
| `kommo_request_feature` | meta | Request a missing feature |
| `kommo_upgrade` | meta | Upgrade to Pro or Pro+ |
| `kommo_cancel_subscription` | meta | Cancel the Pro subscription |

`read` tools are read-only; `write` tools mutate data (clients should confirm them); `meta` tools report usage, manage your subscription or send a feature request.

## Pricing

| Plan | Price | Limit |
|------|-------|-------|
| **Free** | $0 | 50 tool calls / month |
| **Pro** (per user) | **$9/mo** or **$90/yr** (2 months free) | 10,000 tool calls / month |
| **Pro+** (per user) | **$39/mo** or **$390/yr** (2 months free) | 100,000 tool calls / month |

Each paid plan covers this server only. Ask your AI to run `kommo_upgrade` and choose Pro or Pro+, billed monthly or yearly (it returns a Stripe Checkout link). If you already have Pro, ask to change it to Pro+. The change requires your confirmation, keeps your billing interval and charges the price difference for the rest of the period immediately. Cancel any time with `kommo_cancel_subscription`: your paid plan continues to the end of the paid period, with no refund for the current period, and asking to resume the same plan with `kommo_upgrade` before then undoes the cancel. Or write to support@usefulapi.io.

## License

MIT — see [LICENSE](../LICENSE). Documentation only; the server is hosted.
