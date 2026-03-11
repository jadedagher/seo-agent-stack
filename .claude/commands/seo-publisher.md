Launch the seo-publisher agent to handle this task. Use the Task tool with subagent_type "seo-publisher" and pass the user's full request as the prompt. The agent specializes in:

- Quality control (QC) of draft articles/pages in the `articles/` folder
- Accent/diacritics verification (pattern-based detection)
- HTML validation (embeds, tables, links)
- SEO checks (meta title, meta description, keyword density, placement)
- Internal linking audit (maillage interne)
- Content quality (paragraph length, E-E-A-T signals)
- Publishing to Webflow CMS after user approval

Pass the article name or any specific instructions to the agent.

$ARGUMENTS
