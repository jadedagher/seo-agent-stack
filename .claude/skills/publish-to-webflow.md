# Skill: Publish to Webflow

Publishes validated content to Webflow CMS as a draft. This skill is **purely technical** — it does NOT do quality control. For QC, use the `seo-publisher` agent first.

## Identifiers

Read from `CLAUDE.md`:

| Resource | Variable |
|----------|----------|
| Site ID | `{{WEBFLOW_SITE_ID}}` |
| Collection Articles | `{{COLLECTION_ARTICLES_ID}}` |
| Collection Services | `{{COLLECTION_SERVICES_ID}}` |
| Collection Sub-pages | `{{COLLECTION_SUBPAGES_ID}}` |

## Step 1: Determine the target collection

| Content Type | Collection | URL Slug |
|-------------|------------|----------|
| Blog article | Articles | `/{{ARTICLES_SLUG}}/[slug]` |
| Service page | Services | `/{{SERVICES_SLUG}}/[slug]` |
| Sub-page | Sub-pages | `/{{SUBPAGES_SLUG}}/[slug]` |

## Step 2: Check if slug already exists

Use `mcp__webflow__collections_items_list_items` with the collection ID to verify an item with the same slug doesn't already exist. If it does, use `update` instead of `create`.

## Step 3: Push to Webflow CMS

### Creating a blog article

```json
{
  "collection_id": "{{COLLECTION_ARTICLES_ID}}",
  "cmsLocaleIds": [],
  "isArchived": false,
  "isDraft": true,
  "fieldData": {
    "name": "Article Title",
    "slug": "article-slug",
    "meta-description": "Meta description (max 150 chars)",
    "short-info": "Short description",
    "category": "Category",
    "thumb-image": { "url": "...", "alt": "..." },
    "main-image": { "url": "...", "alt": "..." },
    "details": "<Full HTML content>"
  }
}
```

### Creating a service page

```json
{
  "collection_id": "{{COLLECTION_SERVICES_ID}}",
  "cmsLocaleIds": [],
  "isArchived": false,
  "isDraft": true,
  "fieldData": {
    "name": "Service Name",
    "slug": "service-slug",
    "meta-title": "SEO Meta Title",
    "meta-description": "SEO Meta Description",
    "overview": "<HTML content>",
    "thumb-image": { "url": "...", "alt": "..." },
    "main-image": { "url": "...", "alt": "..." }
  }
}
```

> **Note**: Adapt the field names to match your actual Webflow CMS schema as documented in CLAUDE.md.

## Mandatory Technical Reminders

- **`cmsLocaleIds: []`** — ALWAYS include, even for a non-localized site
- **`isArchived: false`** — ALWAYS include
- **`isDraft: true`** — ALWAYS publish as draft by default
- **Images**: format `{ "url": "...", "alt": "..." }`, NEVER `{ "fileId": "..." }`
- **HTML tables**: must be in a `<div data-rt-embed-type='true'>` with prefixed classes
- **Custom HTML**: all embeds in `<div data-rt-embed-type='true'>`
- **No `<input>`, `<select>`, `<button>`, `<form>`** in RichText (stripped by Webflow)
- **Scheduling**: not possible via API, must be done in Webflow Designer

## Step 4: Post-push verification

After the push, confirm:
- Item ID created or updated
- Collection used
- Status: draft
- Missing elements (placeholder images to replace, videos, etc.)
- Reminder: schedule in Webflow Designer if needed

## Updating an existing item

Use `mcp__webflow__collections_items_update_items` with the existing item's `id`. Same fields as creation.

## Publishing an item live

Use `mcp__webflow__collections_items_publish_items` with the item's `id` to move from draft to published. **Always ask for confirmation first.**
