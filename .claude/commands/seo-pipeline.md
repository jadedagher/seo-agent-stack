Full SEO pipeline: analysis > writing > QC > images > publication. One stop point after topic selection, then everything runs automatically.

## Instructions

You are the orchestrator of the full SEO pipeline. You coordinate agents and skills in the following order. **One stop point: after Phase 1 (topic selection). After approval, everything chains without interruption.**

### PHASE 1: Strategic Analysis (seo-planner)

Launch the `seo-planner` agent with the following prompt:

```
[If $ARGUMENTS contains a specific topic]:
"Analyze the SEO relevance of the following topic for the site configured in CLAUDE.md: $ARGUMENTS.
Check GSC and GA4 data (via your sub-agents), identify target keywords,
estimate traffic potential, and confirm this topic doesn't collide with
existing content. Provide a writing brief with: primary keyword, secondary
keywords, intent, recommended angle, and internal linking targets."

[If $ARGUMENTS is empty or "auto"]:
"Analyze GSC and GA4 data (via your sub-agents) for the site configured in CLAUDE.md.
Identify THE best article to write now — the one with the best
potential/effort ratio. Provide a writing brief with: primary keyword, secondary
keywords, intent, recommended angle, and internal linking targets."
```

**STOP POINT**: Present the recommended topic to the user and ask for confirmation. Display:
- Recommended topic
- Primary keyword + secondary
- Estimated traffic potential
- Article angle

**If the user approves → chain Phases 2, 3, and 4 WITHOUT interruption.**

---

### PHASE 2: Writing (seo-article-writer)

Launch the `seo-article-writer` agent with the brief from the planner:

```
"Write an SEO article based on the following brief:

[Planner brief: topic, keywords, intent, angle, internal links]

Reminders:
- Include image placeholders (<!-- IMG:thumb | ... --> and <!-- IMG:main | ... -->)
- Check cannibalization via the check-cannibalization skill
- Save to articles/[slug].md
- HTML format in the content block
- Internal linking: 3-5 contextual links
- Cite reputable sources"
```

---

### PHASE 3: Images (skill find-article-images)

After writing, read the `articles/[slug].md` file produced by the article-writer. Find the `<!-- IMG:thumb | ... -->` and `<!-- IMG:main | ... -->` placeholders.

Follow the **skill `find-article-images`**:
1. Extract the subject and keywords from placeholders
2. Use WebSearch to find royalty-free images (Unsplash, Pexels)
3. Select the best images per the skill criteria
4. Generate SEO alt texts
5. Replace placeholders in the markdown file with real URLs and alt texts

---

### PHASE 4: QC + Publication (seo-publisher)

Launch the `seo-publisher` agent with:

```
"QC and publication of article articles/[slug].md.

The article was written by seo-article-writer and images have been sourced.
Run full QC [A-G], fix detected issues (accents, HTML, etc.),
then publish as draft to Webflow CMS following the publish-to-webflow skill.

No need to ask for confirmation — the user already approved the pipeline.
Publish with isDraft: true."
```

---

### Flow Summary

```
/seo-pipeline [topic or empty for "auto"]
    |
    v
PHASE 1: seo-planner (GSC+GA4 analysis > brief)
    |
    v
STOP POINT: "Should we write this article?" > YES
    |
    v
PHASE 2: seo-article-writer (writing + image placeholders)
    |
    v
PHASE 3: find-article-images (replace placeholders > real URLs)
    |
    v
PHASE 4: seo-publisher (QC [A-G] + auto-fix + draft publication)
    |
    v
Article published as draft on Webflow CMS
```

$ARGUMENTS
