# Skill: Article Components

Library of visual HTML components for articles. These blocks break the text rhythm, highlight key information, and improve engagement.

**All components are Webflow RichText embeds**: they use `<div data-rt-embed-type='true'>` with inline CSS.

## CSS Prefix

All components use the `ss-` prefix (SEO Stack). This is the default convention for this stack.

## Component Labels

Read `CLAUDE.md` for the configured labels in the content language:
- `{{LABEL_TAKEAWAY}}` → title for the Key Takeaways component
- `{{LABEL_INFO}}` → title for the Good to Know component
- `{{LABEL_CTA_BUTTON}}` → button text for the CTA
- `{{CTA_URL}}` → button link for the CTA

If these are not set in CLAUDE.md, use the English defaults shown in the templates below.

---

## Available Components

### 1. Key Takeaways

Summary box with a colored left border. Placed **after the introduction** to give key points at a glance.

```html
<div data-rt-embed-type='true'>
<style>
.ss-takeaway{background:#f5f7fb;border-left:4px solid #1a1a2e;border-radius:0 8px 8px 0;padding:24px 28px;margin:32px 0;font-family:inherit}
.ss-takeaway-title{font-size:1.15em;font-weight:700;color:#1a1a2e;margin:0 0 16px 0}
.ss-takeaway ul{margin:0;padding:0 0 0 20px;list-style:disc}
.ss-takeaway li{margin:0 0 10px 0;line-height:1.6;color:#333}
.ss-takeaway li strong{color:#1a1a2e}
@media(max-width:768px){.ss-takeaway{padding:18px 20px}}
</style>
<div class="ss-takeaway">
  <div class="ss-takeaway-title">Key Takeaways</div>
  <ul>
    <li><strong>Point 1:</strong> concise description</li>
    <li><strong>Point 2:</strong> concise description</li>
    <li><strong>Point 3:</strong> concise description</li>
    <li><strong>Point 4:</strong> concise description</li>
  </ul>
</div>
</div>
```

**Usage rules:**
- 1 per article, always after the introduction
- 3 to 5 bullet points maximum
- Each point starts with a bold label
- Summarize the essential info the reader should remember
- **Replace the title** with the configured `{{LABEL_TAKEAWAY}}` from CLAUDE.md

---

### 2. Good to Know

Contextual information box with a colored border. Placed **1-2 times** in the article body to highlight a tip, clarification, or warning.

```html
<div data-rt-embed-type='true'>
<style>
.ss-info{background:#f5f7fb;border-left:4px solid #3b5998;border-radius:0 8px 8px 0;padding:22px 26px;margin:28px 0;font-family:inherit}
.ss-info-title{font-size:1em;font-weight:600;color:#3b5998;margin:0 0 10px 0}
.ss-info p{margin:0;line-height:1.7;color:#333}
.ss-info strong{color:#1a1a2e}
@media(max-width:768px){.ss-info{padding:16px 18px}}
</style>
<div class="ss-info">
  <div class="ss-info-title">Good to Know</div>
  <p>Informative content with <strong>important keywords in bold</strong> for easy reading.</p>
</div>
</div>
```

**Usage rules:**
- 1-2 per article, spread in the body text
- Place after a section that deserves a clarification or complementary tip
- Short content: 1-3 sentences maximum
- Can contain bold words for key information
- **Replace the title** with the configured `{{LABEL_INFO}}` from CLAUDE.md

**Title variants** (adapt to language):
- `Good to Know` / `Bon a savoir` — useful complementary information
- `Important` — warning or precaution
- `Pro Tip` / `Conseil pratique` — practical advice
- `Did You Know?` / `Le saviez-vous ?` — interesting or lesser-known fact

---

### 3. CTA (Call to Action)

Dark block with title, subtitle, and button. Placed **before the conclusion** or at the end. The button is an `<a>` styled (not a `<button>` — stripped by Webflow).

```html
<div data-rt-embed-type='true'>
<style>
.ss-cta{background:linear-gradient(135deg,#1a1a2e 0%,#2d2b55 50%,#3b3580 100%);border-radius:12px;padding:40px 36px;margin:36px 0;text-align:center;font-family:inherit}
.ss-cta-title{font-size:1.3em;font-weight:700;color:#fff;margin:0 0 12px 0}
.ss-cta-text{font-size:0.95em;color:rgba(255,255,255,0.85);margin:0 0 24px 0;line-height:1.6}
.ss-cta-btn{display:inline-block;background:#fff;color:#1a1a2e;font-weight:600;font-size:1em;padding:14px 32px;border-radius:8px;text-decoration:none;transition:transform 0.2s,box-shadow 0.2s}
.ss-cta-btn:hover{transform:translateY(-2px);box-shadow:0 4px 16px rgba(0,0,0,0.2)}
@media(max-width:768px){.ss-cta{padding:28px 22px}.ss-cta-title{font-size:1.15em}.ss-cta-btn{padding:12px 24px;font-size:0.95em}}
</style>
<div class="ss-cta">
  <div class="ss-cta-title">Your CTA Title Here</div>
  <p class="ss-cta-text">Compelling subtitle that encourages action.</p>
  <a href="/contact" class="ss-cta-btn">Call to Action Button</a>
</div>
</div>
```

**Usage rules:**
- **1 per article**, placed before conclusion or at the very end
- Title should mention the specific topic of the article
- Subtitle should be reassuring and empathetic
- **Replace the button text** with `{{LABEL_CTA_BUTTON}}` and **href** with `{{CTA_URL}}` from CLAUDE.md
- Never use `<button>` (stripped by Webflow) — always styled `<a>`

---

### 4. Inline Image

Illustrative image in the article body. The article-writer places a placeholder `<!-- IMG:inline | ... -->` and the skill `find-article-images` replaces it with this embed.

```html
<div data-rt-embed-type='true'>
<style>
.ss-img{margin:28px 0;text-align:center;font-family:inherit}
.ss-img img{width:100%;max-width:800px;border-radius:8px;height:auto}
.ss-img-caption{font-size:0.85em;color:#666;margin-top:8px;font-style:italic}
@media(max-width:768px){.ss-img img{border-radius:6px}}
</style>
<div class="ss-img">
  <img src="https://[image-url]" alt="Descriptive SEO alt text" loading="lazy">
  <div class="ss-img-caption">Image caption</div>
</div>
</div>
```

**Usage rules:**
- 1-3 per article, spread in the body (not grouped)
- Place between two H2 sections or after a descriptive paragraph
- `loading="lazy"` mandatory (performance)
- Each embed has its own `<style>` (independent scope in Webflow)
- Caption is optional but recommended
- Vary subjects: if 3 images, show different angles

---

## Placement in the Article

```
Introduction (2-3 paragraphs)
    |
+-------------------------------+
|  KEY TAKEAWAYS                |  <-- Summary of key points
|  (1x, always after intro)    |
+-------------------------------+
    |
Section H2 (body text)
    |
Section H2 (body text)
    |
+-------------------------------+
|  GOOD TO KNOW                 |  <-- Tip or clarification
|  (1st occurrence)             |
+-------------------------------+
    |
Section H2 (body text)
    |
Section H2 (body text)
    |
+-------------------------------+
|  GOOD TO KNOW                 |  <-- 2nd occurrence (optional)
|  (if relevant)                |
+-------------------------------+
    |
Section H2 (body text)
    |
+-------------------------------+
|  CTA                          |  <-- Call to action
|  (1x, before conclusion)     |
+-------------------------------+
    |
Conclusion + Sources
```

**Density rule:** Minimum 2 components per article, maximum 4. An article without any visual component is a FAIL in QC.

---

## Webflow RichText Compatibility

All components use exclusively Webflow-preserved elements:
- `<div>` — containers
- `<style>` — inline CSS
- `<a>` — links/buttons
- `<ul>/<li>` — lists
- `<p>` — paragraphs
- `<strong>` — bold

Forbidden elements (stripped by Webflow):
- `<button>` — use styled `<a>` instead
- `<input>`, `<form>`, `<select>`

Each component is wrapped in `<div data-rt-embed-type='true'>` with inline `<style>` CSS using the `ss-` class prefix.
