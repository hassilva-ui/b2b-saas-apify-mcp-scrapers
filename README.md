# B2B Cloud, SaaS Marketplaces, Agency Directories, M&A & Biotech Scrapers (Apify + MCP + n8n)

A curated suite of **9 ultra-fast, HTTP-direct Apify Actors** (128–256 MB RAM, ~2–9s runs, zero headless browser bloat) built for **B2B lead generation, Clay/CRM enrichment, SaaS intelligence, M&A valuation comps, scientific recruiting, n8n/Make automation, and AI agents via Apify MCP**.

---

## Live Apify Store Actors (9 Actors · 20 Ready-to-Run Examples)

| Actor | Target Ecosystem | Key Extracted Data | Ready-to-Run Examples |
| :--- | :--- | :--- | :--- |
| **[AWS Partner Network Directory Scraper](https://apify.com/hassilva/aws-partners-scraper)** | 10,000+ AWS Cloud, AI & SaaS Partners | Tier (`Premier`/`Advanced`/`Select`), paths, `websiteDomain`, multi-domains, AWS certifications, customer launches, competencies, AWS services, offices & case studies | [US Premier GenAI Partners](https://apify.com/hassilva/aws-partners-scraper/examples/us-premier-aws-genai-partners) · [Cloud Migration & Security Partners](https://apify.com/hassilva/aws-partners-scraper/examples/aws-security-migration-partners) |
| **[Google Cloud Partner Finder Scraper](https://apify.com/hassilva/google-cloud-partners-scraper)** | Global Google Cloud & Workspace Partners | **Direct contact `email` & multi-office `emails`**, phone, `websiteDomain`, tier (`Diamond`/`Premier`/`Select`), competencies, offices & Partner of the Year awards | [US Diamond AI Partners (Emails)](https://apify.com/hassilva/google-cloud-partners-scraper/examples/us-diamond-gcp-ai-partners-emails) · [Europe Partners (Emails)](https://apify.com/hassilva/google-cloud-partners-scraper/examples/europe-google-cloud-partners-emails) |
| **[monday.com App Marketplace Scraper](https://apify.com/hassilva/monday-marketplace-scraper)** | ~1,320+ B2B SaaS Apps & 620+ Developers | **Exact `installsCount`**, ratings, reviews, **direct `developerEmail`**, `websiteDomain`, partner tier (`Bronze`–`Platinum`), pricing plans & SOC 2/ISO/GDPR/HIPAA compliance | [Top CRM Apps + Emails](https://apify.com/hassilva/monday-marketplace-scraper/examples/top-monday-crm-apps-developer-emails) · [Gold & Platinum SaaS Partners](https://apify.com/hassilva/monday-marketplace-scraper/examples/monday-gold-platinum-saas-partners) |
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
- *"Use `hassilva/google-cloud-partners-scraper` to find 25 Diamond Google Cloud AI partners in Europe with direct contact emails."*
- *"Use `hassilva/monday-marketplace-scraper` to extract the top 20 CRM apps by exact install count with direct developer emails and SOC 2 status."*
- *"Use `hassilva/aws-partners-scraper` to list 20 Premier AWS Generative AI partners in the United States with their certification counts and domains."*
- *"Use `hassilva/stripe-marketplace-scraper` to extract 20 Stripe billing apps with free trials, including website domain and support email."*

---

## Free Importable n8n Workflows

Import any JSON file from [`n8n-workflows/`](./n8n-workflows/) into your n8n instance and set `APIFY_TOKEN` in your environment variables:

1. `n8n-workflows/hubspot-elite-agencies-to-sheets.json` — Weekly US Elite/Diamond HubSpot agency pipeline
2. `n8n-workflows/quietlight-dealflow-alerts.json` — Daily Quiet Light available deals (`minIncome: $250k+`) monitor
3. `n8n-workflows/nature-careers-weekly-biotech-digest.json` — Weekly US biomedicine new jobs digest (`postedWithinDays: 7`)

---

## Quick API Example (cURL)

```bash
curl -X POST "https://api.apify.com/v2/acts/hassilva~google-cloud-partners-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"country":"US","partnerTier":"Diamond","hasEmailOnly":true,"maxResults":10}'
```
