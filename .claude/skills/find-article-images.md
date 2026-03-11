# Skill: Find Article Images

Finds relevant, royalty-free images for articles/pages. Handles **3 types of images**: CMS thumbnail, CMS hero image, and inline images in the article body.

---

## Image Types

| Type | Placeholder | Dimensions | Usage |
|------|------------|-----------|-------|
| **thumb** | `<!-- IMG:thumb \| ... -->` | {{THUMB_DIMENSIONS}} px | Thumbnail in listings |
| **main** | `<!-- IMG:main \| ... -->` | {{MAIN_IMAGE_DIMENSIONS}} px | Hero image at top of article |
| **inline** | `<!-- IMG:inline \| ... -->` | 800px max width | Image in the HTML body |

### Placeholder Format (set by seo-article-writer)

```
<!-- IMG:thumb | sujet: [visual description] | keywords: [kw1, kw2] -->
<!-- IMG:main | sujet: [visual description] | keywords: [kw1, kw2] -->
<!-- IMG:inline | sujet: [visual description] | keywords: [kw1, kw2] | alt: [suggested alt] | caption: [caption] -->
```

---

## Step 1: Scan Placeholders

Read the `articles/[slug].md` file and find **all** `<!-- IMG:... -->` placeholders.

For each placeholder, extract:
- **type**: thumb, main, or inline
- **sujet**: description of what the image should show
- **keywords**: keywords for search and alt text
- **alt** (inline only): alt text suggested by the writer
- **caption** (inline only): caption under the image

## Step 2: Build Search Queries

### Principle: placeholder-first

Queries are built **from the placeholder**, not from a static mapping. The `sujet` field is the primary source, `keywords` refine the search.

### Translation Rules

If the subject is in a non-English language, **always translate to English** for Unsplash (predominantly English catalog).

## Step 3: Search Images via MCP Unsplash

### Method: MCP `search_photos` (primary tool)

Use the MCP tool `mcp__unsplash__search_photos` to search for images.

#### 3a. Primary search (placeholder subject)

```
mcp__unsplash__search_photos(query="[subject translated to English]", per_page=5)
```

#### 3b. Secondary search (placeholder keywords)

If primary search yields nothing relevant:
```
mcp__unsplash__search_photos(query="[keywords translated to English]", per_page=5)
```

#### 3c. Fallback search (generic terms)

If still nothing:
```
mcp__unsplash__search_photos(query="[generic fallback query]", per_page=5)
```

#### 3d. Build final URL from MCP results

Add dimension parameters based on type:

- **thumb**: `&w={{THUMB_WIDTH}}&h={{THUMB_HEIGHT}}&fit=crop&q=80`
- **main**: `&w={{MAIN_WIDTH}}&h={{MAIN_HEIGHT}}&fit=crop&q=80`
- **inline**: `&w=800&q=80&fit=crop`

#### 3e. Useful optional MCP parameters

- `orientation`: `landscape` (for main/thumb)
- `color`: filter by dominant color if needed
- `order_by`: `relevant` (default) or `latest`

**Recommendation**: For **main** (hero) images, always use `orientation="landscape"`.

### Fallback Chain (3 levels)

```
Level 1: mcp__unsplash__search_photos(query="[translated subject]", per_page=5)
    | no relevant result
Level 2: mcp__unsplash__search_photos(query="[translated keywords]", per_page=5)
    | no relevant result
Level 3: mcp__unsplash__search_photos(query="[generic fallback]", per_page=5)
    | still nothing
STOP: report to user "Image not found for [placeholder]"
```

**IMPORTANT**: Don't loop indefinitely. 3 attempts max per placeholder.

### Unsplash Attribution (MANDATORY)

The Unsplash API requires photographer attribution. For each image used:
- Get the photographer's name from MCP results
- Include it in the caption (`ss-img-caption`) for inline images: `Photo by [Photographer] on Unsplash`
- For thumb/main: note the attribution in a comment in the markdown file

---

## Step 4: Select Images

### Selection Criteria (by priority)

1. **Relevance**: The image shows what the placeholder describes
2. **Professional quality**: Sharp, well-lit, modern
3. **Positive tone**: NO anxiety-inducing images
4. **Credible context**: Professional, clean environment
5. **Sufficient resolution**: Source image large enough for the requested type
6. **Royalty-free**: Unsplash or Pexels only (permissive licenses)
7. **Variety**: For multiple inline images, choose different angles/subjects

### AVOID

- Generic stock images (unrelated to the topic)
- Overly posed/artificial stock photos
- Low resolution or blurry images
- Images with watermarks
- Images with visible third-party branding
- Same image used twice in the same article
- Made-up or unvalidated URLs

---

## Step 5: Generate SEO Alt Texts

The alt text must be:
- **Descriptive**: describe what the image shows
- **SEO-optimized**: include the primary keyword or a variation
- **Natural**: no keyword stuffing
- **Short**: 60-120 characters
- **In the content language** with correct accents/diacritics

### Construction

1. If the placeholder provides an `alt` → use it as a base, add accents
2. Otherwise → build from `sujet` + `keywords`

---

## Step 6: Replace Placeholders

### For thumb and main (Meta section of markdown)

```markdown
## Images

- **thumb-image** : `{ "url": "https://images.unsplash.com/photo-xxx?w=416&h=258&fit=crop&q=80", "alt": "Descriptive alt text" }`
- **main-image** : `{ "url": "https://images.unsplash.com/photo-xxx?w=1296&h=600&fit=crop&q=80", "alt": "Descriptive alt text" }`
```

### For inline (in the HTML body)

Replace each `<!-- IMG:inline | ... -->` with a **Webflow image embed**:

```html
<div data-rt-embed-type='true'>
<style>
.ss-img{margin:28px 0;text-align:center;font-family:inherit}
.ss-img img{width:100%;max-width:800px;border-radius:8px;height:auto}
.ss-img-caption{font-size:0.85em;color:#666;margin-top:8px;font-style:italic}
@media(max-width:768px){.ss-img img{border-radius:6px}}
</style>
<div class="ss-img">
  <img src="https://images.unsplash.com/photo-xxx?w=800&q=80&fit=crop" alt="Descriptive SEO alt text" loading="lazy">
  <div class="ss-img-caption">Image caption</div>
</div>
</div>
```

**Rules for inline:**
- `loading="lazy"` on all inline images (performance)
- `max-width: 800px` to not overflow the layout
- `border-radius: 8px` for visual coherence with other components
- Each Webflow embed is independent — **include `<style>` in each embed**

---

## Step 7: Final Verification

After replacing all placeholders, verify:
- [ ] No `<!-- IMG:... -->` remaining in the file
- [ ] All URLs come from MCP Unsplash results (no made-up URLs)
- [ ] All URLs have correct dimension parameters (w, h, fit, q)
- [ ] All alt texts are filled and in the correct language with accents
- [ ] Inline images are in `<div data-rt-embed-type='true'>`
- [ ] Inline images have `loading="lazy"`
- [ ] Image variety (no duplicates, no same angle repeated)

---

## Integration with Workflow

### Called by seo-pipeline (Phase 3)
The pipeline reads the markdown file, detects placeholders, and follows this skill to replace them with real images.

### Called by seo-publisher (QC Phase)
If the publisher detects unresolved placeholders at check [F], it follows this skill to resolve them.

### Called standalone
The user directly asks: "Find images for the article [slug]".
