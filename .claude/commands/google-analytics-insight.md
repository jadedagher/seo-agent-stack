Launch the google-analytics-insight agent to handle this task. Use the Task tool with subagent_type "google-analytics-insight" and pass the user's full request as the prompt. The agent specializes in:

- Analyzing Google Analytics 4 traffic data (sources, channels, landing pages, trends)
- User behavior analysis (engagement, bounce rate, session duration, pages per session)
- Audience insights (geography, devices, browsers, new vs returning)
- Performance KPIs and key metrics overview
- Temporal analysis (peak hours, best days, activity patterns)
- Event analysis (form submissions, clicks, custom events)
- Comparative analysis (period vs period with deltas)
- Anomaly detection and investigation (spikes, drops, unusual patterns)
- Custom ad-hoc GA4 queries

The agent has access to GA4 MCP tools. GA4 Property ID is configured in CLAUDE.md.

$ARGUMENTS
