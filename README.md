# SEO Agent Stack

A complete, open-source system of AI agents for SEO — built for [Claude Code](https://claude.ai/claude-code).

Analyze your search performance, plan content strategy, write SEO-optimized articles, quality-check them, and publish to Webflow CMS — all from your terminal.

---

## How It Works

```
 YOU
  |
  |  /setup                          "Set up my site"
  |  /seo-pipeline auto              "Write the best article for me"
  |  /gsc-insight                    "What are my rankings?"
  |  /google-analytics-insight       "How much traffic this week?"
  v

 ┌─────────────────────────────────────────────────────────────────────┐
 │                        CLAUDE CODE                                  │
 │                                                                     │
 │  ┌─────────────────────────────────────────────────────────────┐   │
 │  │                    /seo-pipeline                             │   │
 │  │                         |                                    │   │
 │  │              ┌──────────┴──────────┐                        │   │
 │  │              v                     v                        │   │
 │  │     ┌────────────────┐   ┌─────────────────┐               │   │
 │  │     │  seo-planner   │   │ seo-article-    │               │   │
 │  │     │  (strategist)  │   │ writer          │               │   │
 │  │     │                │   │ (content)       │               │   │
 │  │     │  Orchestrates: │   └────────┬────────┘               │   │
 │  │     │  ┌──────────┐  │            |                        │   │
 │  │     │  │gsc-      │  │            v                        │   │
 │  │     │  │insight   │  │   ┌─────────────────┐               │   │
 │  │     │  │(Search   │  │   │ seo-publisher   │               │   │
 │  │     │  │Console)  │  │   │ (QC + publish)  │               │   │
 │  │     │  ├──────────┤  │   └────────┬────────┘               │   │
 │  │     │  │ga4-      │  │            |                        │   │
 │  │     │  │insight   │  │            v                        │   │
 │  │     │  │(Analytics│  │     ┌──────────────┐                │   │
 │  │     │  │)        │  │     │ Webflow CMS  │                │   │
 │  │     │  └──────────┘  │     └──────────────┘                │   │
 │  │     └────────────────┘                                      │   │
 │  └─────────────────────────────────────────────────────────────┘   │
 │                                                                     │
 │  Skills:                                                            │
 │  ┌──────────────┬──────────────┬──────────────┬──────────────┐     │
 │  │ publish-to-  │ article-     │ check-       │ find-article-│     │
 │  │ webflow      │ components   │ cannibaliz.  │ images       │     │
 │  └──────────────┴──────────────┴──────────────┴──────────────┘     │
 │                                                                     │
 │  MCP Servers:                                                       │
 │  ┌──────────┬──────────┬──────────┬──────────┐                     │
 │  │   GSC    │   GA4    │ Webflow  │ Unsplash │                     │
 │  └──────────┴──────────┴──────────┴──────────┘                     │
 └─────────────────────────────────────────────────────────────────────┘
                              |
                              v
                     YOUR LIVE WEBSITE
```

---

## 1-Minute Setup

```bash
git clone https://github.com/YOUR_USERNAME/seo-agent-stack.git
cd seo-agent-stack
claude
```

Then type:

```
/setup
```

That's it. The setup wizard will:
- Ask you a few questions about your site
- Auto-detect your Webflow collections and content
- Configure all MCP connections
- Generate your `CLAUDE.md` config
- Test everything

See [SETUP.md](SETUP.md) for the detailed manual guide if you prefer.

---

## What You Get

### 5 Agents

| Agent | What it Does |
|-------|-------------|
| **seo-planner** | Crosses GSC + GA4 data to find quick wins, content gaps, and build editorial calendars |
| **seo-article-writer** | Writes SEO-optimized articles in HTML with internal linking and visual components |
| **seo-publisher** | Runs 7-point quality control, then publishes to Webflow CMS |
| **gsc-insight** | Answers any question about your search rankings, positions, CTR, indexation |
| **google-analytics-insight** | Answers any question about your traffic, behavior, engagement |

### 5 Skills

| Skill | Purpose |
|-------|---------|
| **publish-to-webflow** | Technical Webflow CMS publication logic |
| **article-components** | Visual HTML embeds (key takeaways, info boxes, CTAs) for Webflow RichText |
| **check-cannibalization** | Prevents keyword cannibalization before creating new content |
| **find-article-images** | Sources royalty-free images from Unsplash with SEO alt texts |
| **report-seo** | Generates quarterly HTML performance reports for clients |

### 9 Slash Commands

| Command | Description |
|---------|-------------|
| `/setup` | **Interactive setup wizard** — configures everything in one conversation |
| `/health` | **Diagnostic check** — tests all connections and reports status |
| `/seo-pipeline` | Full pipeline: analyze → write → QC → images → publish |
| `/seo-planner` | Strategic analysis (GSC + GA4 cross-referenced) |
| `/seo-article-writer` | Write an SEO article |
| `/seo-publisher` | Quality check + publish to Webflow |
| `/gsc-insight` | Search Console analysis |
| `/google-analytics-insight` | GA4 traffic analysis |
| `/report-seo` | Generate quarterly performance report |

---

## The Full Pipeline

```
/seo-pipeline [topic or "auto"]
```

```
PHASE 1 ──── seo-planner analyzes GSC + GA4 data
              Recommends the best topic to write
                    |
                    v
          "Write this article?" ── YOU APPROVE
                    |
                    v
PHASE 2 ──── seo-article-writer creates the article
              HTML content + internal links + image placeholders
                    |
                    v
PHASE 3 ──── find-article-images sources real photos
              Replaces placeholders with Unsplash images
                    |
                    v
PHASE 4 ──── seo-publisher runs 7-point QC
              Auto-fixes issues, publishes draft to Webflow
                    |
                    v
              ARTICLE LIVE AS DRAFT ON WEBFLOW
```

One approval step. Everything else is automatic.

---

## Examples

```bash
# "What should I write next?"
/seo-planner Analyze my data and recommend the top 5 articles to write

# "Write it for me"
/seo-pipeline auto

# "Write about a specific topic"
/seo-article-writer Write an article about [topic] with keywords: [kw1], [kw2]

# "Check my rankings"
/gsc-insight What are my quick wins? Which keywords are almost top 3?

# "How's my traffic?"
/google-analytics-insight Compare this month vs last month

# "Quality check before publishing"
/seo-publisher QC the article articles/my-article.md

# "Client report"
/report-seo
```

---

## Customization

### Works for Any Sector

Originally built for a medical clinic, but works for **any business** on Webflow:

| Sector | Just change in CLAUDE.md |
|--------|------------------------|
| E-commerce | Products keywords, buying-intent tone |
| SaaS | Feature keywords, technical audience |
| Restaurant | Local keywords, casual tone |
| Agency | Service keywords, B2B tone |
| Healthcare | Medical sources, E-E-A-T compliance |

### Key Config Points

- **Tone**: Professional / casual / expert — set in CLAUDE.md
- **E-E-A-T**: Which sources to cite, what expertise to demonstrate
- **CSS Prefix**: All visual components use the `ss-` (SEO Stack) prefix — consistent and conflict-free
- **Report Colors**: Match your client's branding in the report skill
- **Language**: Articles written in whatever language you configure

---

## Project Structure

```
seo-agent-stack/
├── CLAUDE.md                     # YOUR CONFIG — the only file you edit
├── .mcp.json                     # MCP credentials (auto-generated by /setup)
├── .claude/
│   ├── agents/                   # 5 agent definitions
│   ├── commands/                 # 9 slash commands (incl. /setup, /health)
│   └── skills/                   # 5 reusable skills
├── articles/                     # Generated article drafts
├── analyses/                     # SEO analysis reports
├── planning/                     # Strategy & editorial calendar
├── rapport/                      # Client performance reports
├── examples/
│   └── CLAUDE.md.example         # Fully filled example (Paris Dental Clinic)
├── .mcp.json.example             # MCP template (for manual setup)
├── SETUP.md                      # Detailed manual guide
└── LICENSE                       # MIT
```

## Prerequisites

- [Claude Code](https://claude.ai/claude-code)
- A Webflow site with CMS
- Google Search Console access
- Google Analytics 4 access
- Node.js 18+ (for MCP servers)
- (Optional) Unsplash API key

## MCP Servers

| Server | Package | Purpose |
|--------|---------|---------|
| Google Search Console | `mcp-server-gsc` | Search rankings, impressions, CTR |
| Google Analytics 4 | `mcp-server-google-analytics` | Traffic, behavior, engagement |
| Webflow | `webflow-mcp-server` | CMS content management |
| Unsplash | `unsplash-mcp-server` | Royalty-free images |

## License

MIT — see [LICENSE](LICENSE).

---

## Built by

<table>
<tr>
<td>

### Jade Dagher — [IQ Project](https://github.com/jadedagher)

Built this system to solve a real problem: scaling SEO content for clients without losing quality or control.

Every agent, skill, and pipeline in this stack was designed, tested, and refined on live client sites — not in a sandbox.

</td>
</tr>
</table>

### Need a custom SEO agent system for your business?

**[Gradient](https://calendiq.lovable.app/cal/jade-dagher)** builds bespoke AI agent systems for SEO — tailored to your stack, your CMS, your workflows.

What we do:
- **Custom agent architectures** — agents designed around your specific content pipeline
- **Multi-CMS support** — Webflow, WordPress, Shopify, headless CMS
- **Advanced data integrations** — GSC, GA4, Ahrefs, SEMrush, custom APIs
- **White-label reports** — branded performance reports for your clients
- **Training & handoff** — your team runs it independently

> This open-source stack is the foundation. We build the skyscraper.

**[Book a call with Jade](https://calendiq.lovable.app/cal/jade-dagher)** to discuss your project.

---

<p align="center">
Built with <a href="https://claude.ai/claude-code">Claude Code</a> by Anthropic
</p>
