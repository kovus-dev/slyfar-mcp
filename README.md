# Slyfar · Google Search Console MCP server

Ask Claude Code, Codex or Cursor to check all your sites, explain what needs attention first and show how to verify a fix.

[Slyfar](https://slyfar.com/from/github) is a desktop SEO app for Linux, macOS and Windows. Its Model Context Protocol (MCP) server runs on your computer. This repository contains connection examples, the [tool reference](TOOLS.md) and [machine-readable schemas](tools.json) for **Slyfar 1.16.0**. The server ships with the [desktop app](https://slyfar.com/download/).

[Try the browser demo](https://slyfar.com/demo/) · [Connect an agent](SETUP.md) · [Read the examples](EXAMPLES.md) · [Licence terms](https://slyfar.com/licence/)

## Start with a question

> Check Slyfar. What needs my attention first? Show the evidence, anything we should leave alone and when to check again. Make no edits and spend nothing.

Give the agent [read-only access](SETUP.md). Start with [`portfolio_priorities({})`](EXAMPLES.md#check-all-tracked-sites). It ranks all tracked sites from saved data, including sites beyond the first page of results. If a check is incomplete, ask what's missing.

| Question | Tools to use |
| --- | --- |
| Which site needs attention first? | [`portfolio_priorities`](EXAMPLES.md#check-all-tracked-sites) |
| What should I know before editing this site? | [`site_context`](EXAMPLES.md#pick-up-a-previous-session) for a trusted profile |
| Did more organic visits lead to a business result? | [`site_context` with `outcomes`](EXAMPLES.md#check-business-results) for explicitly shared goals |
| What happened on these sites this morning? | `sites_find`, `daily_brief`, `portfolio_brief` |
| What changed this week across my sites? | [`weekly_intelligence`](EXAMPLES.md#review-the-week) |
| What happened to a saved watch or experiment? | [`site_learning`](EXAMPLES.md#review-the-week) |
| Which rivals changed? | [`rival_monitor`](EXAMPLES.md#review-the-week) |
| What did search and AI visibility look like on a particular date? | [`site_history`](EXAMPLES.md#compare-two-dates) |
| What changed on one page, and is a deliberate redirect still working? | [`page_intelligence`](EXAMPLES.md#check-a-page-move) with a trusted profile |
| Should this page be indexed, and what did Google last see? | [`indexing_review`](EXAMPLES.md#check-indexing-intent) with a trusted profile |
| What evidence might explain the drop? | [`diagnose_drop`](EXAMPLES.md#check-a-recovery) |
| Has the improvement lasted? | [`recovery_status`](EXAMPLES.md#check-a-recovery) |
| What changed after a release? | [`release_impact`](EXAMPLES.md#check-a-recovery) |
| When did traffic change? | [`change_points`](EXAMPLES.md#check-an-earlier-investigation) |
| What did we learn last time? | [`investigation_memory`](EXAMPLES.md#check-an-earlier-investigation) |
| Which queries and pages moved together? | [`investigate_period`](EXAMPLES.md#follow-a-decline) |
| Did AI answers recommend this site? | [`answer_trends`](EXAMPLES.md#follow-a-decline) |
| Did a later crawl confirm a fix? | [`fix_history`](EXAMPLES.md#follow-a-decline) |
| Where should I spend my next hour? | [`next_best_action`](EXAMPLES.md#where-should-i-spend-my-next-hour) |
| Has this page earned another look? | [`opportunity_watch`](EXAMPLES.md#has-this-page-earned-another-look) |
| What could explain this change? | [`explain_change`](EXAMPLES.md#what-could-explain-this-change) |
| What could we gain? | [`impact_forecast`](EXAMPLES.md#what-could-we-gain) |
| How should I explain this to a client? | [`client_brief`](EXAMPLES.md#how-should-i-explain-this-to-a-client) |
| Which page should we investigate this week? | [`weekly_review`](EXAMPLES.md#choose-one-investigation) |
| Has a competing page changed since the last check? | `competitor_history` |
| Which AI answers cited the site? | `citation_history` |
| What happened to the change we asked an agent to make? | [`verification_trail`](EXAMPLES.md#follow-a-work-order) |
| Which pages and queries moved? | `search_changes`, `investigate_search` |
| Which titles, headings, canonical URLs, links or page text changed between saved checks? | `page_changes` |
| Did organic visits move too? | `organic_traffic` for a linked Google Analytics 4 property |
| How much history have I saved? | `query` over the local Search Console views |

## A worked example

In the [sample café investigation](https://slyfar.com/search-console-mcp/#ask), Australian clicks fell from 614 to 464. The drop had already started when the team changed the menu on 4 December. The timeline gives the team a reason to look at earlier changes.

The menu page lost 59 clicks worldwide. That figure covers more countries than the Australian total, so subtracting 59 from the Australian loss would be misleading. The [example calls](EXAMPLES.md) show how to check both scopes.

## Access and cost

- **65 tools** are listed by the server. 47 are read-only. A read token covers general reports across the workspace. Indexing details and repair previews also require trust on the selected site. Give each agent a separate token.
- **Share extra context per site.** Under **Site history › Agent context › Agent access**, trust a profile to share goals, priority pages, watch values, release details, decisions and handovers. Only a trusted profile with both read and write access can append a `save_handover` report. Keep customer details and credentials out of shared text.
- **The desktop licence includes the server.** Creating an agent token needs an active licence. See [pricing](https://slyfar.com/pricing/) or explore [the sample workspace](https://slyfar.com/demo/) without an account.
- **Paid data is optional.** The examples read stored data. Running paid checks requires a write grant, provider credentials and available spend budget.
- **Choose what to share.** Slyfar keeps the workspace on your computer. An agent can send the results it reads to its model provider. Review that provider’s data settings before sharing client information.

[Desktop setup](https://slyfar.com/guide/) · [Deploy verification guide](https://slyfar.com/guide/verify-seo-changes/) · [Privacy](https://slyfar.com/privacy/) · [Support](https://slyfar.com/support/)

Slyfar is made by [Kovus](https://kovus.dev/). The documentation, configuration examples and tool schemas in this repository are MIT licensed ([LICENSE](LICENSE)); the Slyfar app is not ([terms](https://slyfar.com/terms/)).
