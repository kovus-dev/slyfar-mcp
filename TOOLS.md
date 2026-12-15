# Slyfar 1.14.0 · 53 MCP tools

The [full catalogue](tools.json) contains the names, descriptions, JSON input schemas and annotations returned by MCP `tools/list`. Search it for a tool name to see the accepted arguments. The table lists fields marked as required by each schema. Some actions also need a site, job or other identifier at runtime.

## Read the workspace

| Tool | Purpose | Required fields |
| --- | --- | --- |
| `sites_find` | Find tracked sites | See schema |
| `daily_brief` | Read the daily briefing | `sites` |
| `organic_traffic` | Inspect organic traffic sources and landing pages | `site` |
| `portfolio_brief` | Review selected sites | `sites` |
| `search_changes` | Investigate changes in search traffic | `site` |
| `investigate_search` | Trace a search decline | `site` |
| `weekly_intelligence` | Compare weekly site performance | `sites` |
| `site_learning` | Review watches and release experiments | `site` |
| `rival_monitor` | Review competitor changes | `site` |
| `diagnose_drop` | Inspect evidence for a decline | `site` |
| `recovery_status` | Measure recovery after a decline | `site` |
| `page_intelligence` | Inspect page history and verified moves | `site`, `path` |
| `indexing_review` | Review saved indexing evidence | `site` |
| `release_impact` | Review a release and its checkpoints | `site` |
| `portfolio_priorities` | Rank the next check for each site | See schema |
| `site_context` | Read trusted site context | See schema |
| `change_points` | Locate sustained changes in traffic | `site` |
| `investigation_memory` | Revisit saved investigation decisions | `site` |
| `investigate_period` | Investigate two selected periods | `site` |
| `fix_history` | Review verified and outstanding fixes | `site` |
| `answer_trends` | Compare mentions, citations and recommendations | `site` |
| `site_history` | Compare site history by date | `site` |
| `next_best_action` | Choose the next investigation | See schema |
| `opportunity_watch` | Recheck a page or site | `site` |
| `impact_forecast` | Model potential search clicks | `site` |
| `explain_change` | Explain a search change | `site` |
| `client_brief` | Draft a client update | `site` |
| `weekly_review` | Prioritise saved weekly evidence | See schema |
| `competitor_history` | Compare competitor pages and rankings | `site` |
| `citation_history` | Compare saved AI citations | `site` |
| `verification_trail` | Trace a fix through deployment and review | `site` |
| `page_changes` | Compare saved page observations | `site` |
| `query` | Query views (read-only SQL) | `sql` |
| `evidence_read` | Read stored evidence | `handle` |
| `status` | Daemon status | See schema |
| `wait` | Wait for a job | See schema |
| `enquiries` | Enquiries for a site | See schema |
| `work_order_get` | Get a Work Order | `id` |
| `work_order_submission` | Read a Work Order submission | `id` |

## Estimate costs before running a job

| Tool | Purpose | Required fields |
| --- | --- | --- |
| `dfs_run` | Run DataForSEO (spends US$ unless dryRun) | `action` |
| `prospect_audit` | Audit a prospect site (spends US$ unless dryRun) | `url` |

Both tools default to `dryRun: true`. Review the estimate and remaining budget before authorising a paid request.

## Change records, export or collect data

| Tool | Purpose | Required fields |
| --- | --- | --- |
| `save_handover` | Save an agent handover | `site`, `checked`, `conclusion`, `next`, `evidence`, `reviewOn`, `clientKey` |
| `snapshot_run` | Run a free data snapshot | See schema |
| `release_manage` | Log releases, freezes and verdicts | `action` |
| `report_export` | Export a client report | See schema |
| `work_order_create` | Create a Work Order | `kind`, `title`, `targetUrls` |
| `work_order_claim` | Claim, renew or release a Work Order | `id` |
| `work_order_submit` | Submit a Work Order for checks | `id` |
| `canary_verify` | Check a live page | `url` |
| `work_order_ask` | Ask the owner a question | `id`, `question` |
| `work_order_attach_pr` | Attach a pull request to a Work Order | `id`, `prUrl` |
| `work_order_cancel` | Cancel a Work Order you hold | `id` |
| `facts_and_proof_save` | Save verified facts, local proof or decisions | `mode` |

A write grant still leaves some decisions with the owner. For example, an agent cannot lift a freeze, sign off a verdict or raise a spend limit. Use the desktop app for those actions.

[Read-only examples](EXAMPLES.md) · [Connect a client](SETUP.md)
