# Slyfar · Google Search Console MCP server

Ask Claude Code, Codex or Cursor which pages lost Google clicks, what changed around the same time and which pages to leave alone until a release has had time to settle.

[Slyfar](https://slyfar.com/from/github) is a desktop SEO app for Linux, macOS and Windows. Its Model Context Protocol (MCP) server runs on your computer. This repository contains connection examples, the [tool reference](TOOLS.md) and [machine-readable schemas](tools.json) for **Slyfar 1.10.0**. The server ships with the [desktop app](https://slyfar.com/download/).

[Try the browser demo](https://slyfar.com/demo/) · [Connect an agent](SETUP.md) · [Read the examples](EXAMPLES.md) · [Licence terms](https://slyfar.com/licence/)

## Start with a question

> Use Slyfar to look at example.com. Compare the last 28 complete days of Google clicks with the previous 28. Show the dates, country filter and any gaps. Which pages lost clicks? Did the drop begin before or after a release? Check for frozen pages, make no edits and spend nothing.

Replace `example.com` with a site you track. Give the agent [read-only access](SETUP.md) and wait for the initial collection to finish.

| Question | Tools to use |
| --- | --- |
| Which sites need attention this morning? | `sites_find`, `daily_brief`, `portfolio_brief` |
| What changed this week across my sites? | [`weekly_intelligence`](EXAMPLES.md#review-the-week) |
| What happened to a saved watch or experiment? | [`site_learning`](EXAMPLES.md#review-the-week) |
| Which rivals changed? | [`rival_monitor`](EXAMPLES.md#review-the-week) |
| What did search and AI visibility look like on a particular date? | [`site_history`](EXAMPLES.md#compare-two-dates) |
| Which site needs attention first? | [`portfolio_priorities`](EXAMPLES.md#check-a-recovery) |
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
| What happened to the change we asked an agent to make? | `verification_trail` |
| Which pages and queries moved? | `search_changes`, `investigate_search` |
| Which titles, headings, canonical URLs, links or page text changed between saved checks? | `page_changes` |
| Did organic visits move too? | `organic_traffic` for a linked Google Analytics 4 property |
| How much history have I saved? | `query` over the local Search Console views |

## A worked example

In the [sample café investigation](https://slyfar.com/search-console-mcp/#ask), Australian clicks fell from 614 to 464. The drop had already started when the team changed the menu on 4 December. The timeline gives the team a reason to look at earlier changes.

The menu page lost 59 clicks worldwide. That figure covers more countries than the Australian total, so subtracting 59 from the Australian loss would be misleading. The [example calls](EXAMPLES.md) show how to check both scopes.

## Access and cost

- **49 tools** are listed by the server. 36 are read-only. A read token can access every site in the workspace. Give each trusted agent a separate token.
- **The desktop licence includes the server.** Creating an agent token needs an active licence. See [pricing](https://slyfar.com/pricing/) or explore [the sample workspace](https://slyfar.com/demo/) without an account.
- **Paid data is optional.** The examples read stored data. Running paid checks requires a write grant, provider credentials and available spend budget.
- **Choose what to share.** Slyfar keeps the workspace on your computer. An agent can send the results it reads to its model provider. Review that provider’s data settings before sharing client information.

[Desktop setup](https://slyfar.com/guide/) · [Deploy verification guide](https://slyfar.com/guide/verify-seo-changes/) · [Privacy](https://slyfar.com/privacy/) · [Support](https://slyfar.com/support/)
