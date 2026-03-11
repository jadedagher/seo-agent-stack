Diagnostic check for the SEO Agent Stack. Tests all connections and verifies configuration.

## Instructions

You are the health checker for the SEO Agent Stack. Run all checks and report the status clearly.

**Respond in the user's language** (detect from CLAUDE.md or their message).

### CHECK 1: CLAUDE.md Configuration

Read `CLAUDE.md` and verify:

1. **No remaining placeholders**: Search for `{{` in the file. Each occurrence is a FAIL.
2. **Required fields filled**:
   - Site URL (not empty, starts with `https://`)
   - Site Name (not empty)
   - GA4 Property ID (numeric)
   - GSC Property (starts with `sc-domain:` or `https://`)
   - Webflow Site ID (not empty)
   - At least 1 collection ID
   - At least 1 keyword listed
   - Tone configured
   - Target audience configured
3. **Content inventory**: Count how many items are listed in "Existing Content" section

### CHECK 2: Google Search Console

```
mcp__gsc__list_sites
```

- Verify the GSC property from CLAUDE.md appears in the list
- If it does → PASS
- If not → FAIL with explanation

### CHECK 3: Google Analytics 4

```
mcp__google-analytics__getActiveUsers
```

- Verify data comes back (any number, even 0)
- If it does → PASS
- If error → FAIL with explanation

### CHECK 4: Webflow CMS

```
mcp__webflow__sites_list
```

Then for each collection ID in CLAUDE.md:
```
mcp__webflow__collections_items_list_items(collection_id)
```

- Verify the site ID matches
- Verify each collection exists and is accessible
- Count items in each collection
- Compare with the count in CLAUDE.md "Existing Content" section
- If counts differ → WARN (content inventory may be stale, suggest `/setup` to refresh)

### CHECK 5: File Structure

Verify these files/directories exist:
- `CLAUDE.md`
- `.mcp.json`
- `.claude/agents/` (5 agent files)
- `.claude/commands/` (should include setup.md, health.md, etc.)
- `.claude/skills/` (5 skill files)
- `articles/`
- `planning/`

### OUTPUT FORMAT

```
=== SEO AGENT STACK — HEALTH CHECK ===

[1] Configuration    : [PASS|FAIL|WARN] — [details]
    - Placeholders   : [X remaining / All filled]
    - Required fields: [X/Y filled]
    - Content listed : [X items]

[2] Search Console   : [PASS|FAIL] — [property] [connected/not found]

[3] Google Analytics : [PASS|FAIL] — Property [id] [returning data/error]

[4] Webflow CMS      : [PASS|FAIL|WARN]
    - Site           : [name] ([id])
    - Collections    : [X accessible / Y configured]
    - Content sync   : [In sync / X items missing from CLAUDE.md]

[5] File Structure   : [PASS|WARN] — [details if files missing]

=== OVERALL: [ALL GOOD | ISSUES FOUND] ===

[If issues found:]
Fix these issues:
1. [issue] → [how to fix]
2. ...

[If all good:]
Everything is connected and configured. You're ready to go!
- /seo-planner → Plan your next content
- /seo-pipeline auto → Write and publish automatically
```

### RULES

- Run all checks **in parallel** where possible (checks 2, 3, 4 are independent)
- Be specific about errors — don't just say "failed", explain WHY and HOW to fix
- If content inventory is stale, suggest running `/setup` to refresh
- If `.mcp.json` is missing, tell the user to run `/setup` or `cp .mcp.json.example .mcp.json`

$ARGUMENTS
