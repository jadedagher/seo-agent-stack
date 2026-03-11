Launch the gsc-insight agent to handle this task. Use the Task tool with subagent_type "gsc-insight" and pass the user's full request as the prompt. The agent specializes in:

- Analyzing Google Search Console data (keyword positions, queries, impressions, CTR, clicks)
- Quick wins detection (keywords at positions 4-20 with high impressions)
- CTR analysis and optimization opportunities (low CTR vs position benchmarks)
- Indexation status checks for specific URLs
- Sitemap management (submit, list, check status)
- Keyword cannibalization detection (multiple pages competing for same query)
- Comparative analysis across periods (position changes, new/lost queries)
- Per-page search performance analysis
- Device and country breakdowns
- Ad-hoc GSC queries

The agent has access to GSC MCP tools. GSC Property is configured in CLAUDE.md.

$ARGUMENTS
