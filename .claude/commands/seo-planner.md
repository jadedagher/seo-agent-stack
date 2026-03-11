Launch the seo-planner agent to handle this task. Use the Task tool with subagent_type "seo-planner" and pass the user's full request as the prompt. The agent specializes in:

- **Orchestrating** two sub-agents in parallel: `gsc-insight` (Search Console) and `google-analytics-insight` (GA4)
- Cross-referencing GSC acquisition data + GA4 behavior data for deeper insights
- Identifying quick wins, content gaps, hidden gems, and intent mismatches
- Detecting keyword cannibalization
- Building data-driven editorial calendars
- Planning content clusters (cocon semantique)
- Prioritizing pages/articles based on search volume, difficulty, intent, and engagement
- Local SEO strategy

The agent does NOT call GSC or GA4 tools directly — it delegates to specialist sub-agents and focuses on strategic cross-analysis.

$ARGUMENTS
