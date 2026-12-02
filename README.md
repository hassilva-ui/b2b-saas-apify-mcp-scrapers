# B2B SaaS, Agency Directories, M&A Deal-Flow & Biotech Job Scrapers (Apify + MCP + n8n)

A curated suite of **6 ultra-fast, HTTP-direct Apify Actors** (128–256 MB RAM, ~2s runs, zero browser bloat) built for **B2B lead generation, Clay/CRM enrichment, M&A valuation comps, scientific recruiting, n8n/Make automation, and AI agents via Apify MCP**.

---

## Live Apify Store Actors

| Actor | Target Ecosystem | Key Extracted Data | Ready-to-Run Examples |
| :--- | :--- | :--- | :--- |
| **[HubSpot Solutions Partner Directory Scraper](https://apify.com/hassilva/hubspot-solutions-scraper)** | ~3,565+ HubSpot Agencies | Tier (`elite`/`diamond`/`platinum`/`gold`), `websiteDomain`, offices, budgets, services, industries, certifications & client reviews | [US Elite/Diamond Agencies](https://apify.com/hassilva/hubspot-solutions-scraper/examples/us-elite-diamond-hubspot-agencies) · [CRM Migration Partners](https://apify.com/hassilva/hubspot-solutions-scraper/examples/hubspot-crm-migration-partners) · [Spanish Agencies](https://apify.com/hassilva/hubspot-solutions-scraper/examples/spanish-speaking-hubspot-agencies) |
| **[Stripe App Marketplace Scraper](https://apify.com/hassilva/stripe-marketplace-scraper)** | ~1,119+ SaaS & FinTech Apps | Developer name, `websiteDomain`, **direct `supportEmail`**, pricing model, `freeTrialAvailable`, Stripe products & OAuth permissions | [Billing & Subscription Apps](https://apify.com/hassilva/stripe-marketplace-scraper/examples/stripe-billing-subscription-apps) · [Revenue Optimization Apps](https://apify.com/hassilva/stripe-marketplace-scraper/examples/stripe-revenue-optimization-apps) |
| **[Webflow Certified Partners Scraper](https://apify.com/hassilva/webflow-partners-scraper)** | 2,000+ Web Agencies & Studios | Tier (`Enterprise`/`Premium`/`Certified`), `websiteDomain`, `startingPriceUsd`, hourly dev/design rates, services & portfolios | [US Enterprise Agencies](https://apify.com/hassilva/webflow-partners-scraper/examples/us-enterprise-webflow-agencies) · [E-commerce Agencies](https://apify.com/hassilva/webflow-partners-scraper/examples/webflow-ecommerce-migration-agencies) |
| **[BigCommerce Partner Directory Scraper](https://apify.com/hassilva/bigcommerce-partners-scraper)** | ~756+ E-commerce Agencies | Tier (`Elite`/`Preferred`), `websiteDomain`, PowerReviews ratings, review counts, recommend %, certifications & client cases | [North America Elite Agencies](https://apify.com/hassilva/bigcommerce-partners-scraper/examples/north-america-elite-bigcommerce-agencies) · [Top-Rated B2B (4.5+)](https://apify.com/hassilva/bigcommerce-partners-scraper/examples/top-rated-bigcommerce-b2b-agencies) |
| **[Quiet Light Online Businesses for Sale Scraper](https://apify.com/hassilva/quietlight-listings-scraper)** | ~96 Active Deals + 220+ Sold Comps | Asking price, TTM revenue, SDE/income, `profitMarginPct`, `calculatedMultiple`, SBA flag, full narrative & advisor profile | [SaaS for Sale](https://apify.com/hassilva/quietlight-listings-scraper/examples/quietlight-saas-businesses-for-sale) · [Amazon FBA for Sale](https://apify.com/hassilva/quietlight-listings-scraper/examples/quietlight-amazon-fba-for-sale) · [Recently Sold Comps](https://apify.com/hassilva/quietlight-listings-scraper/examples/quietlight-recently-sold-comps) |
| **[Nature Careers Job Scraper](https://apify.com/hassilva/nature-careers-scraper)** | ~1,120+ Biotech & Science Jobs | `JobPosting` JSON-LD dates, parsed international salaries (`salaryMin`/`Max`/`Currency`), disciplines & unwrapped ATS apply links | [US Biomedicine Postdocs (7d)](https://apify.com/hassilva/nature-careers-scraper/examples/us-biomedicine-postdoc-jobs) · [Bioinformatics Jobs](https://apify.com/hassilva/nature-careers-scraper/examples/bioinformatics-science-jobs) |

---

## Use with AI Agents (Claude Desktop, Cursor, OpenAI via Apify MCP)

Add the official Apify MCP server to your MCP client config:

```json
{
  "mcpServers": {
    "apify": {
      "command": "npx",
      "args": ["-y", "@apify/actors-mcp-server"],
      "env": {
        "APIFY_TOKEN": "YOUR_APIFY_TOKEN"
      }
    }
  }
}
```

Then ask your agent directly:
- *"Use `hassilva/stripe-marketplace-scraper` to extract 20 Stripe billing apps with free trials, including website domain and support email."*
- *"Use `hassilva/hubspot-solutions-scraper` to find 15 Elite HubSpot partners in the US offering CRM Migration."*
- *"Use `hassilva/webflow-partners-scraper` to list Enterprise Webflow agencies in the US with starting price under $25,000."*

---

## Free Importable n8n Workflows

Import any JSON file from [`n8n-workflows/`](./n8n-workflows/) into your n8n instance and set `APIFY_TOKEN` in your environment variables:

1. `n8n-workflows/hubspot-elite-agencies-to-sheets.json` — Weekly US Elite/Diamond HubSpot agency pipeline
2. `n8n-workflows/quietlight-dealflow-alerts.json` — Daily Quiet Light available deals (`minIncome: $250k+`) monitor
3. `n8n-workflows/nature-careers-weekly-biotech-digest.json` — Weekly US biomedicine new jobs digest (`postedWithinDays: 7`)

---

## Quick API Example (cURL)

```bash
curl -X POST "https://api.apify.com/v2/acts/hassilva~stripe-marketplace-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"category":"billing","maxResults":10,"includeDetails":true}'
```
