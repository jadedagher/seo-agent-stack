# Setup Guide

## The Fast Way (Recommended)

```bash
git clone https://github.com/YOUR_USERNAME/seo-agent-stack.git
cd seo-agent-stack
claude
```

Then type:

```
/setup
```

The wizard handles everything. You just answer questions. Done in 5 minutes.

---

## The Manual Way

If you prefer to configure things yourself, follow these steps.

### Step 1: Get Your Credentials

You need 3 things (4th is optional):

| # | What | Where to Get It | Time |
|---|------|----------------|------|
| 1 | **Google Service Account** (JSON file) | [Google Cloud Console](https://console.cloud.google.com/) → IAM → Service Accounts → Create → Download JSON key | 5 min |
| 2 | **Webflow API Token** | [Webflow Dashboard](https://webflow.com/dashboard) → Site Settings → Integrations → API Access | 1 min |
| 3 | **GA4 Property ID** | [Google Analytics](https://analytics.google.com/) → Admin → Property Settings → Property ID | 1 min |
| 4 | **Unsplash Key** (optional) | [Unsplash Developers](https://unsplash.com/developers) → New App → Access Key | 2 min |

#### Google Service Account Setup

1. Go to [console.cloud.google.com](https://console.cloud.google.com/)
2. **Create a project** (or use existing)
3. **Enable APIs**: search for and enable both:
   - `Google Search Console API`
   - `Google Analytics Data API`
4. **Create Service Account**: IAM & Admin → Service Accounts → Create
5. **Download JSON Key**: Click the account → Keys → Add Key → JSON
6. **Save it** somewhere safe (e.g., `~/.config/my-seo-credentials.json`)
7. **Grant GSC access**: [Search Console](https://search.google.com/search-console/) → Settings → Users → Add the service account email → Full permission
8. **Grant GA4 access**: [Analytics](https://analytics.google.com/) → Admin → Property Access Management → Add the service account email → Viewer role

### Step 2: Configure MCP

```bash
cp .mcp.json.example .mcp.json
```

Edit `.mcp.json`:

```json
{
  "mcpServers": {
    "gsc": {
      "command": "npx",
      "args": ["-y", "mcp-server-gsc"],
      "env": {
        "GOOGLE_APPLICATION_CREDENTIALS": "/absolute/path/to/credentials.json"
      }
    },
    "google-analytics": {
      "command": "npx",
      "args": ["-y", "mcp-server-google-analytics"],
      "env": {
        "GOOGLE_CLIENT_EMAIL": "sa-name@project.iam.gserviceaccount.com",
        "GOOGLE_PRIVATE_KEY": "-----BEGIN PRIVATE KEY-----\n...\n-----END PRIVATE KEY-----\n",
        "GA_PROPERTY_ID": "123456789"
      }
    },
    "webflow": {
      "command": "npx",
      "args": ["-y", "webflow-mcp-server@latest"],
      "env": {
        "WEBFLOW_TOKEN": "your_webflow_token_here"
      }
    }
  }
}
```

> The `GOOGLE_CLIENT_EMAIL` and `GOOGLE_PRIVATE_KEY` are both in your JSON credentials file.

### Step 3: Fill in CLAUDE.md

Open `CLAUDE.md` and replace the `{{...}}` placeholders. The essential ones:

| Placeholder | Example Value |
|-------------|--------------|
| `{{SITE_URL}}` | `https://www.mysite.com` |
| `{{SITE_NAME}}` | `My Business` |
| `{{SECTOR}}` | `e-commerce` |
| `{{LANGUAGE}}` | `en` |
| `{{GA4_PROPERTY_ID}}` | `123456789` |
| `{{GSC_PROPERTY}}` | `sc-domain:mysite.com` |
| `{{WEBFLOW_SITE_ID}}` | `abc123def456` |
| `{{COLLECTION_ARTICLES_ID}}` | `col_abc123` |

### Step 4: Test

```bash
claude
```

```
/gsc-insight List my properties
/google-analytics-insight How many visitors yesterday?
```

If both work, you're good.

---

## Troubleshooting

| Error | Fix |
|-------|-----|
| `Permission denied` on GSC | Add service account email in Search Console → Settings → Users |
| `Property not found` on GA4 | Wrong Property ID, or service account not added as Viewer |
| `Unauthorized` on Webflow | Regenerate API token in Webflow Settings → Integrations |
| MCP server won't start | Check `node -v` (need 18+). Run `npx --version` to verify |
| `uv` not found (Unsplash) | Install: `curl -LsSf https://astral.sh/uv/install.sh \| sh` |

---

## What Gets Created

After setup, your project looks like this:

```
CLAUDE.md          ← Filled with your site info (agents read this)
.mcp.json          ← Your credentials (gitignored, never committed)
planning/
  strategie.md     ← Initial strategy based on your keywords
```

Everything else is ready to use out of the box. Run `/seo-planner` to start.

---

## Need Help?

If the setup feels overwhelming or you want a custom implementation tailored to your business, **Gradient** can help.

**[Book a call with Jade Dagher](https://calendiq.lovable.app/cal/jade-dagher)** — we'll set it up for you and customize the agents to your specific needs.
