# Skill: Check Cannibalization

Verifies if a topic/keyword collides with existing content on the site.

**Primary responsibility: `seo-planner`** (Phase 2.5 — mandatory gate before finalizing the editorial calendar). The `seo-article-writer` only does a lightweight CMS check as a safety net.

## Input

- **keyword**: the primary keyword of the planned content
- **slug**: the planned slug for the new content (optional)
- **collection**: the target collection (Articles, Services, Sub-pages)

## Step 1: CMS Check (Webflow)

Check existing content in all collections listed in CLAUDE.md:

```
mcp__webflow__collections_items_list_items
  → Collection Articles ({{COLLECTION_ARTICLES_ID}})
  → Collection Services ({{COLLECTION_SERVICES_ID}})
  → Collection Sub-pages ({{COLLECTION_SUBPAGES_ID}})
```

For each item, compare:
- Does the **name** (title) contain the keyword or a synonym?
- Is the **slug** similar to the planned slug?
- Does the **meta-description** target the same intent?

## Step 2: GSC Check

Check which pages already rank for this keyword:

```
mcp__gsc__search_analytics
  siteUrl: "{{GSC_PROPERTY}}"
  dimensions: ["query", "page"]
  queryFilter: "[keyword]"
  filterOperator: "contains"
  startDate: [28 days ago]
  endDate: [today]
```

Analyze:
- Which pages appear for this keyword?
- At what position?
- How many impressions/clicks?

## Step 3: Verdict

### SAFE (no collision)
- No existing page targets this keyword
- No page ranks for this keyword in GSC
- → Proceed with content creation

### COLLISION (cannibalization risk)
Return:
```
=== CANNIBALIZATION CHECK — [keyword] ===
VERDICT: COLLISION

Conflicting pages:
| Existing Page | Collection | GSC Position | Impressions | Overlap |
|---------------|-----------|-------------|-------------|---------|
| /services/x   | Services  | 4.2         | 1,200       | Title + meta target same keyword |

Recommendation:
- [OPTION A] Enrich the existing page instead of creating new content
- [OPTION B] Differentiate the angle (e.g., service page = overview, article = how-to guide)
- [OPTION C] Create the content but adjust primary keyword to avoid overlap
```

### ATTENTION (partial collision)
- An existing page partially covers the topic but with a different angle
- → Proceed but ensure the new content has a clearly distinct intent

## Intent Matrix by Collection

To determine if two pieces of content are in collision, use this matrix:

| Collection | Primary Intent | Example Keywords |
|-----------|---------------|-----------------|
| **Services** (`/{{SERVICES_SLUG}}/`) | Discover a service: what it is, how it works, pricing | `[service name]`, `[service] pricing` |
| **Sub-pages** (`/{{SUBPAGES_SLUG}}/`) | Understand WHY this specific service is needed for a situation | `[symptom] + [service]`, `when to [service]` |
| **Articles** (`/{{ARTICLES_SLUG}}/`) | Go deeper: comparisons, how-to guides, tips, educational content | `[service A] vs [service B]`, `how to prepare for [service]` |

**Rule**: Two pieces of content in DIFFERENT collections with DIFFERENT intents are NOT in collision, even if they share a keyword.
