# Skill: SEO Report

Generates a quarterly SEO performance report for the client. The report is a standalone HTML file, visually polished, designed to be converted to PDF and sent to the client.

## Client Context

The client is **not technical at all**. The report must:
- Use simple, accessible language (no SEO jargon)
- Define each term used (visitor, page view, impression, click)
- Highlight positive trends and growth
- Be visually impactful with simple charts

## Identifiers

Read from `CLAUDE.md`:

| Resource | Variable |
|----------|----------|
| GA4 Property ID | `{{GA4_PROPERTY_ID}}` |
| GSC Property | `{{GSC_PROPERTY}}` |

## Step 1: Collect Data

Launch these queries in parallel:

### Google Analytics 4

1. **Monthly data** (last 12 months):
   - `runReport` with dimensions `[month]`, metrics: `totalUsers`, `newUsers`, `sessions`, `screenPageViews`, `engagementRate`, `averageSessionDuration`, `bounceRate`

2. **Top pages**:
   - `runReport` with dimensions `[pagePath]`, metrics: `screenPageViews`, `totalUsers`

3. **Traffic sources**:
   - `runReport` with dimensions `[sessionDefaultChannelGroup]`, metrics: `sessions`

4. **Devices**:
   - `runReport` with dimensions `[deviceCategory]`, metrics: `sessions`

### Google Search Console

5. **Top keywords** (20):
   - `enhanced_search_analytics` with dimensions `query`, rowLimit 20

6. **Top pages** (10):
   - `enhanced_search_analytics` with dimensions `page`, rowLimit 10

7. **Daily data** (to aggregate by month):
   - `enhanced_search_analytics` with dimensions `date`, rowLimit 500

## Step 2: Generate the HTML Report

Create the file in `rapport/rapport-seo-[MONTH]-[YEAR].html`.

### Report Structure

1. **Cover**: Hero gradient with site colors, client name, period, "Performance Report" badge
2. **Glossary**: Colored box explaining visitor, page view, impression, click in simple language
3. **Headline Number**: Highlight box with the most impressive growth factor (e.g., x10)
4. **4 KPIs**: Visitors, page views, Google clicks, Google impressions (with trends)
5. **SVG Area Chart**: Monthly visitor evolution, X axis = months, Y axis = visitors
6. **Traffic Sources**: CSS donut chart (`conic-gradient`)
7. **Devices**: CSS donut chart
8. **Top 10 Visited Pages**: Simple table with readable names (not URLs)
9. **Top 10 Google Keywords**: Simple table with rounded positions ("1st", "2nd"...)
10. **Top Google Pages**: Table with clicks and impressions
11. **Summary & Next Steps**: Verdict card with checkmarks + upcoming actions

### Color Palette (CUSTOMIZE)

> Adapt these colors to match the client's website branding.

| Color | Code | Usage |
|-------|------|-------|
| **Primary** | `#0397E4` | Dominant: hero, charts, table headers, donut, links |
| **Primary dark** | `#025a8a` | Dark variant for gradients |
| **Primary light** | `#C9E4F6` | Glossary backgrounds, secondary donut segments |
| **Accent** | `#FC8C09` | Headline number, recent chart points |
| **Accent dark** | `#e87d00` | Accent gradient variant |
| **Text** | `#1a1a2e` | Titles and body text |

### Design Rules

- Font: Inter (Google Fonts import)
- **Always use the palette above** — never other colors
- Cards: `border-radius: 16px`, `box-shadow: 0 2px 12px rgba(0,0,0,0.04)`
- **SVG area chart** for monthly visitor evolution
- CSS donut charts (`conic-gradient`)
- Responsive and print-friendly (`@media print` with `page-break-before`)
- Max-width: 900px, centered
- No emoji in text content, only in section icons

### Content Rules

- **Positions**: Round and display as "1st", "2nd", "3rd", etc.
- **Large numbers**: Use non-breaking space as thousands separator
- **Page names**: Translate URLs into readable names (e.g., `/results` → "Results Online")
- **Percentages**: Round to nearest integer
- **Explanatory blocks**: After each section, a colored "Key Takeaway" block in 2-3 lines max
- **Tone**: Positive, factual, reassuring — never alarmist
- **Comparison**: Always show evolution (lowest month → highest month)

## Step 3: Open the Report

Open the HTML file in the browser with `open` for the user to verify before sending.

## Frequency

This report is generated quarterly. Periods:
- Q1: January → March
- Q2: April → June
- Q3: July → September
- Q4: October → December

The report always covers the **last 12 months** to show the overall trend, with a focus on the quarter just ended.
