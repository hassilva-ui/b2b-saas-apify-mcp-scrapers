# B2B Cloud, SaaS Marketplaces, Agency Directories, M&A & Biotech Scrapers (Apify + MCP + n8n)

[![M8ven Score](https://m8ven.ai/badge/mcp/hassilva-ui-b2b-saas-apify-mcp-scrapers-7uhvhz?v=604cf49fff53db683e08c18958dd1689)](https://m8ven.ai/mcp/hassilva-ui-b2b-saas-apify-mcp-scrapers-7uhvhz?s=readme)

A curated suite of **9 ultra-fast, HTTP-direct Apify Actors** (256 MB RAM, ~2–9s runs, zero headless browser bloat, `$0` default proxy cost, `$0` platform usage fees) built for **B2B lead generation, Clay/CRM enrichment, SaaS intelligence, M&A valuation comps, scientific recruiting, n8n/Make automation, and AI agents via Apify MCP**.

> **Free to Test:** Every Actor works inside Apify's **$5/month free tier** — extract **200 to 1,000+ verified records free** before spending a dollar.

### Highlights: Official n8n Template #25242, AI Deal-Flow & v2 Pipelines

- **Approved Official n8n Template `#25242`:** [Generate B2B partner outreach drafts with Google Cloud, AWS, OpenAI and Gmail](https://n8n.io/workflows/25242) ([`n8n-workflows/multicloud-partner-ai-outbound-engine.json`](n8n-workflows/multicloud-partner-ai-outbound-engine.json)) — 30-node Multi-Cloud B2B Partner AI Outbound Engine.
- **9th n8n Workflow (Quiet Light M&A Deal-Flow & AI Due Diligence):** [`n8n-workflows/quietlight-ma-dealflow-ai-underwriting.json`](n8n-workflows/quietlight-ma-dealflow-ai-underwriting.json) — 29-node M&A engine with parallel Active + Sold Comps benchmarking, price-drop detection, OpenAI Structured Output memos, Gmail CIM drafts, Sheets & Slack alerts.
- **v2 Production Pipeline:** [`n8n-workflows/google-cloud-partners-icp-mx-verified.json`](n8n-workflows/google-cloud-partners-icp-mx-verified.json) — Adds **ICP Fit Scoring (0–100)** + free **Cloudflare DoH (`1.1.1.1`) DNS MX verification** to detect Google Workspace vs Microsoft 365 + dual-tab Google Sheets routing.
- **Live Verified CSV Sample:** [`samples/us-diamond-gcp-ai-partners-crm.csv`](samples/us-diamond-gcp-ai-partners-crm.csv) — 13 real US Diamond Google Cloud AI Partners with direct corporate emails, phones & specializations.
- **AI Discovery File:** [`llms.txt`](llms.txt) for LLM/MCP discovery.

---

## Live Apify Store Actors (9 Actors · 26 Ready-to-Run Examples)

| Actor | Target Ecosystem | Key Extracted Data | Ready-to-Run Examples |
| :--- | :--- | :--- | :--- |
| **[AWS Partner Network Scraper — 10K+ Cloud & AI Partners](https://apify.com/hassilva/aws-partners-scraper)** | 10,000+ AWS Cloud, AI & SaaS Partners | Tier (`Premier`/`Advanced`/`Select`), paths, `websiteDomain`, multi-domains, AWS certifications, customer launches, competencies, AWS services, offices & case studies | [US Premier GenAI Partners](https://apify.com/hassilva/aws-partners-scraper/examples/us-premier-aws-genai-partners) · [Cloud Migration & Security](https://apify.com/hassilva/aws-partners-scraper/examples/aws-security-migration-partners) · [AWS MSPs](https://apify.com/hassilva/aws-partners-scraper/examples/aws-managed-service-providers-msp) |
| **[Google Cloud Partner Finder — Direct Emails & Phones](https://apify.com/hassilva/google-cloud-partners-scraper)** | Global Google Cloud & Workspace Partners | **Direct contact `email` & multi-office `emails`**, phone, `websiteDomain`, tier (`Diamond`/`Premier`/`Select`), competencies, offices & Partner of the Year awards | [US Diamond AI Partners (Emails)](https://apify.com/hassilva/google-cloud-partners-scraper/examples/us-diamond-gcp-ai-partners-emails) · [Europe Partners (Emails)](https://apify.com/hassilva/google-cloud-partners-scraper/examples/europe-google-cloud-partners-emails) · [Workspace Resellers](https://apify.com/hassilva/google-cloud-partners-scraper/examples/google-workspace-resellers-emails) |
| **[monday.com App Marketplace — Exact Installs & Emails](https://apify.com/hassilva/monday-marketplace-scraper)** | ~1,327+ B2B SaaS Apps & 556+ Developers | **Exact `installsCount`**, ratings, reviews, **direct `developerEmail`** (93.4% coverage), `websiteDomain`, partner tier (`Bronze`–`Platinum`), pricing plans & SOC 2/ISO/GDPR/HIPAA compliance | [Top CRM Apps + Emails](https://apify.com/hassilva/monday-marketplace-scraper/examples/top-monday-crm-apps-developer-emails) · [Gold & Platinum Partners](https://apify.com/hassilva/monday-marketplace-scraper/examples/monday-gold-platinum-saas-partners) · [AI & Automation Apps](https://apify.com/hassilva/monday-marketplace-scraper/examples/monday-ai-automation-apps-scraper) |
| **[HubSpot Solutions Partners — 3.5K+ Agencies & Reviews](https://apify.com/hassilva/hubspot-solutions-scraper)** | ~3,565+ HubSpot Agencies | Tier (`elite`/`diamond`/`platinum`/`gold`), `websiteDomain`, offices, budgets, services, industries, certifications & client reviews | [US Elite/Diamond](https://apify.com/hassilva/hubspot-solutions-scraper/examples/us-elite-diamond-hubspot-agencies) · [CRM Migration](https://apify.com/hassilva/hubspot-solutions-scraper/examples/hubspot-crm-migration-partners) · [UK & Europe](https://apify.com/hassilva/hubspot-solutions-scraper/examples/uk-europe-hubspot-partner-agencies) · [Spanish Agencies](https://apify.com/hassilva/hubspot-solutions-scraper/examples/spanish-speaking-hubspot-agencies) |
| **[Stripe App Marketplace — 1.1K+ SaaS Apps & Emails](https://apify.com/hassilva/stripe-marketplace-scraper)** | ~1,165+ SaaS & FinTech Apps | Developer name, `websiteDomain`, **direct `supportEmail`**, pricing model, `freeTrialAvailable`, Stripe products & OAuth permissions | [Billing & Subscription Apps](https://apify.com/hassilva/stripe-marketplace-scraper/examples/stripe-billing-subscription-apps) · [Revenue Optimization](https://apify.com/hassilva/stripe-marketplace-scraper/examples/stripe-revenue-optimization-apps) · [Free Trial SaaS + Emails](https://apify.com/hassilva/stripe-marketplace-scraper/examples/stripe-saas-apps-free-trial-emails) |
| **[Webflow Certified Partners — 2K+ Agencies & Pricing](https://apify.com/hassilva/webflow-partners-scraper)** | 2,000+ Web Agencies & Studios | Tier (`Enterprise`/`Premium`/`Certified`), `websiteDomain`, `startingPriceUsd`, hourly dev/design rates, services & portfolios | [US Enterprise](https://apify.com/hassilva/webflow-partners-scraper/examples/us-enterprise-webflow-agencies) · [E-commerce Agencies](https://apify.com/hassilva/webflow-partners-scraper/examples/webflow-ecommerce-migration-agencies) · [Agencies Under $10K](https://apify.com/hassilva/webflow-partners-scraper/examples/webflow-agencies-under-10k-budget) |
| **[BigCommerce Partners — Agencies, Ratings & Domains](https://apify.com/hassilva/bigcommerce-partners-scraper)** | ~756+ E-commerce Agencies | Tier (`Elite`/`Preferred`), `websiteDomain`, PowerReviews ratings, review counts, recommend %, certifications & client cases | [North America Elite Agencies](https://apify.com/hassilva/bigcommerce-partners-scraper/examples/north-america-elite-bigcommerce-agencies) · [Top-Rated B2B (4.5+)](https://apify.com/hassilva/bigcommerce-partners-scraper/examples/top-rated-bigcommerce-b2b-agencies) |
| **[Quiet Light Scraper — Online Businesses & Sold Comps](https://apify.com/hassilva/quietlight-listings-scraper)** | ~295 Active & Sold Deals | Asking price, TTM revenue, SDE/income, `profitMarginPct`, `calculatedMultiple`, SBA flag, full narrative & advisor profile | [SaaS for Sale](https://apify.com/hassilva/quietlight-listings-scraper/examples/quietlight-saas-businesses-for-sale) · [Amazon FBA for Sale](https://apify.com/hassilva/quietlight-listings-scraper/examples/quietlight-amazon-fba-for-sale) · [Recently Sold Comps](https://apify.com/hassilva/quietlight-listings-scraper/examples/quietlight-recently-sold-comps) |
| **[Nature Careers Jobs — Biotech, Pharma & Science](https://apify.com/hassilva/nature-careers-scraper)** | ~1,120+ Biotech & Science Jobs | `JobPosting` JSON-LD dates, parsed international salaries (`salaryMin`/`Max`/`Currency`), disciplines & unwrapped ATS apply links | [US Biomedicine Postdocs (7d)](https://apify.com/hassilva/nature-careers-scraper/examples/us-biomedicine-postdoc-jobs) · [Bioinformatics Jobs](https://apify.com/hassilva/nature-careers-scraper/examples/bioinformatics-science-jobs) |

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

## 9 Free Importable n8n Workflows

Import any JSON file from [`n8n-workflows/`](./n8n-workflows/) into your n8n instance and set `APIFY_TOKEN` in your environment variables:

1. `n8n-workflows/multicloud-partner-ai-outbound-engine.json` — **Official n8n Template [`#25242`](https://n8n.io/workflows/25242):** 30-node Multi-Cloud B2B Partner AI Outbound Engine (Google Cloud, AWS, Cloudflare DoH MX, OpenAI, Gmail drafts, Google Sheets & Slack)
2. `n8n-workflows/quietlight-ma-dealflow-ai-underwriting.json` — **Quiet Light M&A Deal-Flow & AI Due Diligence:** 29-node M&A underwriting pipeline with Active + Sold Comps benchmarking, price-drop detection, OpenAI Structured Output memos, Gmail CIM/NDA drafts, Sheets & Slack
3. `n8n-workflows/google-cloud-partners-icp-mx-verified.json` — **v2 Production Pipeline:** US Diamond Google Cloud AI partners with ICP Fit Scoring (0–100), free Cloudflare DoH (`1.1.1.1`) DNS MX verification (Google Workspace vs Microsoft 365), and dual-tab Google Sheets routing
4. `n8n-workflows/google-cloud-diamond-partners-to-sheets.json` — Weekly US Diamond Google Cloud AI partners (direct emails) → Google Sheets
5. `n8n-workflows/aws-genai-partners-to-sheets.json` — Weekly US Premier AWS Generative AI partners → Google Sheets
6. `n8n-workflows/monday-crm-apps-to-sheets.json` — Weekly monday.com CRM apps (500+ installs + direct developer emails + SOC 2) → Google Sheets
7. `n8n-workflows/hubspot-elite-agencies-to-sheets.json` — Weekly US Elite/Diamond HubSpot agency pipeline
8. `n8n-workflows/quietlight-dealflow-alerts.json` — Daily Quiet Light available deals (`minIncome: $250k+`) monitor
9. `n8n-workflows/nature-careers-weekly-biotech-digest.json` — Weekly US biomedicine new jobs digest (`postedWithinDays: 7`)

---

## Live 2026 Market Data Studies & Guides

- [2026 monday.com App Marketplace Data Study (1,327 Live Apps)](https://dev.to/hassilvaui/2026-mondaycom-app-marketplace-data-study-real-install-counts-pricing-soc-2-analysis-across-4bgg)
- [2026 Online Business M&A Multiples: 295 Active & Sold Deals on Quiet Light](https://dev.to/hassilvaui/2026-online-business-ma-multiples-analyzing-295-active-sold-deals-on-quiet-light-saas-fba-744)
- [How to Scrape Google Cloud Partner Finder Direct Emails & Phones](https://dev.to/hassilvaui/how-to-scrape-google-cloud-partner-finder-direct-emails-phone-numbers-pure-http-no-browser-54f)
- [How to Extract Google Cloud, AWS & monday.com Partner Leads into Clay & n8n](https://dev.to/hassilvaui/how-to-extract-google-cloud-aws-mondaycom-partner-leads-direct-emails-domains-into-clay-and-2gh9)

---

## Quick API Example (cURL)

```bash
curl -X POST "https://api.apify.com/v2/acts/hassilva~google-cloud-partners-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"country":"US","partnerTier":"Diamond","hasEmailOnly":true,"maxResults":10}'
```
