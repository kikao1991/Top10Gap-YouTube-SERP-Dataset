# Top10Gap YouTube SERP Staleness Dataset & MCP Server (2026)

Live empirical audit of **151** commercial, buyer-intent YouTube keywords and **1,510** Top-10 organic videos across **7** high-RPM niches. This repository publishes a machine-readable summary of Top10Gap's **State of Stale YouTube SERPs (2026)** dataset, plus documentation for the public read-only MCP server.

Dataset last refreshed (UTC): `2026-12-25T07:25:21.954Z`  
Source: `youtube-public-search`  
Machine-readable summary: [`data/top10gap-summary.json`](data/top10gap-summary.json)

## Canonical links

| Resource | URL |
| --- | --- |
| Canonical report | https://top10gap.com/reports/stale-youtube-serps-2026 |
| Markdown report | https://top10gap.com/reports/stale-youtube-serps-2026.md |
| Methodology | https://top10gap.com/methodology |
| Free Difficulty Checker | https://top10gap.com/tools/youtube-keyword-difficulty-checker |
| Live JSON API | https://top10gap.com/api/opportunities |
| Live MCP Server | https://top10gap.com/api/mcp |
| llms.txt | https://top10gap.com/llms.txt |

## Interactive Tools & Runnable Notebook

- **Runnable Python EDA Notebook (Kaggle):** [2026 YouTube Buyer-Keyword SERP Analysis](https://www.kaggle.com/code/top10gap/2026-youtube-buyer-keyword-serp-analysis)
- **Canonical Dataset & Live Directory:** [top10gap.com/dataset](https://top10gap.com/dataset)
- **Free YouTube Buyer-Keyword Generator:** [top10gap.com/tools/youtube-buyer-keyword-generator](https://top10gap.com/tools/youtube-buyer-keyword-generator)
- **Free YouTube Affiliate Revenue Calculator:** [top10gap.com/tools/youtube-affiliate-revenue-calculator](https://top10gap.com/tools/youtube-affiliate-revenue-calculator)
- **Free YouTube Title Freshness Grader:** [top10gap.com/tools/youtube-title-freshness-grader](https://top10gap.com/tools/youtube-title-freshness-grader)
- **Free YouTube Keyword Difficulty Checker:** [top10gap.com/tools/youtube-keyword-difficulty-checker](https://top10gap.com/tools/youtube-keyword-difficulty-checker)
- **2026 Tool Comparisons (vidIQ, TubeBuddy, Ahrefs, Semrush, 1of10, Viewstats):** [top10gap.com/compare](https://top10gap.com/compare)
- [YouTube SERP Decay & Hijack Score Checker](https://top10gap.com/tools/youtube-serp-decay-checker) — Instant 320-keyword SERP lookup + manual custom SERP decay scorer
- [Top10Gap 2026 YouTube SEO Guides](https://top10gap.com/guides) — Data-backed playbooks for Top-10 ranking, affiliate keywords, 9-tool comparisons, and high-RPM faceless niches
- [Free JSON API & Keyless MCP Docs](https://top10gap.com/api-docs) — Connect Cursor, Claude Desktop, Python, or curl with zero API keys

## Live MCP Server

Top10Gap exposes a public, read-only Model Context Protocol server so agents and MCP directories can query the live YouTube SERP dataset.

- **Remote Streamable HTTP endpoint:** `https://top10gap.com/api/mcp` (read-only, no auth required, CORS enabled)
- **Official MCP Registry:** `com.top10gap/top10gap`
- **Server card:** https://top10gap.com/.well-known/mcp/server-card.json
- **Tools:**
  - `search_opportunities` — search audited buyer-intent keywords by text, niche, and minimum Hijack Score
  - `get_opportunity_audit` — fetch the full Top-10 SERP audit for one keyword slug
  - `list_niches` — list niche summaries, keyword counts, and average Hijack Scores

Example MCP client JSON config:

```json
{
  "mcpServers": {
    "top10gap": {
      "url": "https://top10gap.com/api/mcp"
    }
  }
}
```

Send JSON-RPC 2.0 `POST` requests (`initialize`, `tools/list`, `tools/call`) to `https://top10gap.com/api/mcp`. The server is stateless Streamable HTTP and does not require an API key.

## Key Findings

Figures below are computed from the live JSON API snapshot in [`data/top10gap-summary.json`](data/top10gap-summary.json) and verified against the canonical 2026 report.

- Across **151** commercial YouTube keywords (**1,510** live Top-10 videos), **48.3%** of #1-ranking videos are 12+ months old and **24.5%** are 24+ months old.
- **51%** of audited buyer-intent SERPs (**77** of 151) still contain at least one outdated year tag (2021–2025) in the Top 10. **7.6%** of all Top-10 titles carry an outdated year tag.
- **63.8%** of Top-10 ranking videos (**964** of 1,510) hold their spot with fewer than 25,000 total views.
- Ecommerce & Shopify is the most vulnerable niche (avg Hijack Score **43.4/100**, avg Top-5 age **1.3 yr**). Cybersecurity & VPNs is the most competitive (avg **29/100**).
- The single easiest buyer-intent keyword to hijack right now is [best Shopify app for abandoned cart](https://top10gap.com/opportunities/best-shopify-app-for-abandoned-cart) (**60/100** in Ecommerce & Shopify), where the average Top-5 video is **2.5 yr** old.
- The median Hijack Score across all 151 keywords is **36/100** (mean **35.7/100**), with **60** keywords scoring 40+ and **9** keywords scoring 55+.

| Metric | Value |
| --- | --- |
| Keywords analyzed | 151 |
| Top-10 videos analyzed | 1,510 |
| Niches | 7 |
| #1 video stale (12+ months) | 48.3% |
| #1 video stale (24+ months) | 24.5% |
| SERPs with outdated year tags | 51% (77 of 151) |
| Top-10 titles with outdated year tags | 7.6% |
| Top-10 videos under 25k views | 63.8% (964 of 1,510) |
| Median Hijack Score | 36/100 |
| Mean Hijack Score | 35.7/100 |
| Keywords scoring 40+ | 60 |
| Keywords scoring 55+ | 9 |

## Niche Breakdown

Niches ranked by average Hijack Score. Higher scores indicate older Top-5 results, more outdated year tags, and weaker authority slots.

| Niche | Keywords | Avg Score | Avg Top-5 Age | #1 Stale (12m+) | Outdated Titles | Easiest Keyword |
| --- | --- | --- | --- | --- | --- | --- |
| [Ecommerce & Shopify](https://top10gap.com/niches/ecommerce-shopify) | 20 | 43.4/100 | 1.3 yr | 60% | 7% | [best Shopify app for abandoned cart](https://top10gap.com/opportunities/best-shopify-app-for-abandoned-cart) (60/100) |
| [Crypto & Trading](https://top10gap.com/niches/crypto-trading) | 23 | 38.2/100 | 1.1 yr | 34.8% | 10.9% | [best crypto tax software](https://top10gap.com/opportunities/best-crypto-tax-software) (59/100) |
| [AI & SaaS](https://top10gap.com/niches/ai-saas) | 21 | 35.1/100 | 10 mo | 57.1% | 7.1% | [Zapier alternatives](https://top10gap.com/opportunities/zapier-alternatives) (50/100) |
| [Dev & Automation](https://top10gap.com/niches/dev-automation) | 22 | 35/100 | 1.3 yr | 68.2% | 7.7% | [best API testing tools](https://top10gap.com/opportunities/best-api-testing-tools) (55/100) |
| [Creator & Marketing](https://top10gap.com/niches/creator-marketing) | 21 | 34.8/100 | 1.4 yr | 57.1% | 8.1% | [ConvertKit vs Mailchimp](https://top10gap.com/opportunities/convertkit-vs-mailchimp) (59/100) |
| [Finance & Prop Firms](https://top10gap.com/niches/finance-prop-firms) | 26 | 34.1/100 | 12 mo | 26.9% | 6.9% | [Crypto Fund Trader review](https://top10gap.com/opportunities/crypto-fund-trader-review) (60/100) |
| [Cybersecurity & VPNs](https://top10gap.com/niches/cybersecurity-vpn) | 18 | 29/100 | 12 mo | 38.9% | 5% | [best hardware security key](https://top10gap.com/opportunities/best-hardware-security-key) (45/100) |

## Top 25 Easiest Buyer-Intent Keywords

Highest-scoring commercial keywords in the live directory, sorted by Hijack Score descending.

| # | Keyword | Niche | Hijack Score | Tier | #1 Video Age | #1 Views | Avg Top-5 Age | Median Top-10 Views |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | [best Shopify app for abandoned cart](https://top10gap.com/opportunities/best-shopify-app-for-abandoned-cart) | Ecommerce & Shopify | 60/100 | Hijackable | 3 years ago | 414 | 30 mo | 1,584 |
| 2 | [Crypto Fund Trader review](https://top10gap.com/opportunities/crypto-fund-trader-review) | Finance & Prop Firms | 60/100 | Hijackable | 7 months ago | 9,364 | 16.2 mo | 1,872 |
| 3 | [best crypto tax software](https://top10gap.com/opportunities/best-crypto-tax-software) | Crypto & Trading | 59/100 | Hijackable | 3 years ago | 25,113 | 19.6 mo | 2,885 |
| 4 | [ConvertKit vs Mailchimp](https://top10gap.com/opportunities/convertkit-vs-mailchimp) | Creator & Marketing | 59/100 | Hijackable | 7 months ago | 278 | 26 mo | 851 |
| 5 | [best crypto launchpad](https://top10gap.com/opportunities/best-crypto-launchpad) | Crypto & Trading | 56/100 | Hijackable | 1 year ago | 3,581 | 17.2 mo | 2,451 |
| 6 | [best email marketing for Shopify](https://top10gap.com/opportunities/best-email-marketing-for-shopify) | Ecommerce & Shopify | 56/100 | Hijackable | 2 years ago | 3,652 | 21 mo | 3,318 |
| 7 | [best Shopify dropshipping app](https://top10gap.com/opportunities/best-shopify-dropshipping-app) | Ecommerce & Shopify | 56/100 | Hijackable | 3 years ago | 1,060 | 22.8 mo | 25,723 |
| 8 | [best Shopify review app](https://top10gap.com/opportunities/best-shopify-review-app) | Ecommerce & Shopify | 56/100 | Hijackable | 2 years ago | 46,789 | 19.2 mo | 4,962 |
| 9 | [best API testing tools](https://top10gap.com/opportunities/best-api-testing-tools) | Dev & Automation | 55/100 | Hijackable | 2 years ago | 12,222 | 21.6 mo | 27,214 |
| 10 | [Sentry vs Datadog](https://top10gap.com/opportunities/sentry-vs-datadog) | Dev & Automation | 54/100 | Contested | 1 year ago | 2,282 | 17 mo | 1,731 |
| 11 | [Audacity Capital review](https://top10gap.com/opportunities/audacity-capital-review) | Finance & Prop Firms | 53/100 | Contested | 10 months ago | 4,423 | 16.8 mo | 2,392 |
| 12 | [Lark Funding review](https://top10gap.com/opportunities/lark-funding-review) | Finance & Prop Firms | 53/100 | Contested | 2 years ago | 3,939 | 14.8 mo | 2,101 |
| 13 | [Keycloak vs Okta](https://top10gap.com/opportunities/keycloak-vs-okta) | Dev & Automation | 52/100 | Contested | 1 year ago | 1,004 | 26.5 mo | 1,331 |
| 14 | [City Traders Imperium review](https://top10gap.com/opportunities/city-traders-imperium-review) | Finance & Prop Firms | 51/100 | Contested | 2 years ago | 2,755 | 16.8 mo | 1,566 |
| 15 | [Playwright vs Cypress](https://top10gap.com/opportunities/playwright-vs-cypress) | Dev & Automation | 51/100 | Contested | 1 year ago | 9,620 | 19.4 mo | 5,453 |
| 16 | [Zapier alternatives](https://top10gap.com/opportunities/zapier-alternatives) | AI & SaaS | 50/100 | Contested | 7 months ago | 94,248 | 11.4 mo | 2,703 |
| 17 | [best stock screener](https://top10gap.com/opportunities/best-stock-screener) | Finance & Prop Firms | 49/100 | Contested | 3 years ago | 37,753 | 30 mo | 37,551 |
| 18 | [Gorgias vs Zendesk](https://top10gap.com/opportunities/gorgias-vs-zendesk) | Ecommerce & Shopify | 49/100 | Contested | 3 years ago | 18,390 | 16 mo | 32 |
| 19 | [Salesforce vs HubSpot](https://top10gap.com/opportunities/salesforce-vs-hubspot) | AI & SaaS | 49/100 | Contested | 2 years ago | 9,679 | 15.2 mo | 722 |
| 20 | [best crypto portfolio tracker](https://top10gap.com/opportunities/best-crypto-portfolio-tracker) | Crypto & Trading | 48/100 | Contested | 3 years ago | 87,305 | 19 mo | 6,595 |
| 21 | [best lighting for YouTube](https://top10gap.com/opportunities/best-lighting-for-youtube) | Creator & Marketing | 48/100 | Contested | 2 years ago | 603,713 | 40.8 mo | 531,307 |
| 22 | [CoinLedger vs Koinly](https://top10gap.com/opportunities/coinledger-vs-koinly) | Crypto & Trading | 48/100 | Contested | 11 months ago | 939 | 11.4 mo | 734 |
| 23 | [best inventory management software](https://top10gap.com/opportunities/best-inventory-management-software) | Ecommerce & Shopify | 47/100 | Contested | 1 year ago | 10,234 | 16.8 mo | 15,519 |
| 24 | [best Solana wallet](https://top10gap.com/opportunities/best-solana-wallet) | Crypto & Trading | 47/100 | Contested | 1 year ago | 488 | 16 mo | 6,567 |
| 25 | [Datadog alternatives](https://top10gap.com/opportunities/datadog-alternatives) | Dev & Automation | 47/100 | Contested | 3 years ago | 3,459 | 17.3 mo | 596 |

## Methodology

Every keyword is scored from **0 to 100** using live organic YouTube Top-10 search results. Full formula: https://top10gap.com/methodology

| Signal | Max points | What it measures |
| --- | --- | --- |
| Staleness | 35 | Top-5 and Top-10 videos aged 18+ and 24+ months |
| Outdated year tags | 20 | 4 pts per Top-5 title containing a past year (2021–2025) |
| Weak authority slots | 25 | Low view velocity for age (&lt;5K views, &lt;15K at 6m+, &lt;800/mo at 12m+, or &lt;20% of SERP median at 3m+) |
| Commercial buyer intent | 20 | Base 5 pts + 5 pts per buyer-intent modifier (`best`, `vs`, `review`, `pricing`, `alternatives`, `tutorial`) |

**Score tiers**

| Tier | Score range | Meaning |
| --- | --- | --- |
| Wide open | 75–100 | Severe freshness and authority gaps across the Top 5 |
| Hijackable | 55–74 | Clear stale or outdated-year slots a focused 2026 video can displace |
| Contested | 35–54 | Mixed SERP with selective stale or low-view openings |
| Defended | 0–34 | Recently updated, high-velocity Top 10 |

No third-party search-volume estimates are used. The directory is rescanned daily.

## JSON API

Public read-only endpoints. OpenAPI: https://top10gap.com/openapi.json

| Endpoint | Description |
| --- | --- |
| `GET https://top10gap.com/api/opportunities` | Full directory of audited keywords. Optional query params: `niche`, `minScore`, `limit` |
| `GET https://top10gap.com/api/opportunities/{slug}` | Full Top-10 SERP audit for one keyword slug |
| `GET https://top10gap.com/reports/stale-youtube-serps-2026.md` | Markdown version of the canonical 2026 report |
| `POST https://top10gap.com/api/mcp` | Streamable HTTP MCP server |

```bash
curl -sS "https://top10gap.com/api/opportunities?niche=ecommerce-shopify&minScore=55&limit=5"
```

```bash
curl -sS "https://top10gap.com/api/opportunities/best-shopify-app-for-abandoned-cart"
```

## Citation

Plain citation:

> Top10Gap. (2026). *State of Stale YouTube SERPs (2026): Live Analysis of 151 Buyer-Intent Keywords*. https://top10gap.com/reports/stale-youtube-serps-2026

BibTeX:

```bibtex
@misc{top10gap2026stale,
  title        = {State of Stale YouTube SERPs (2026): Live Analysis of 151 Buyer-Intent Keywords},
  author       = {{Top10Gap}},
  year         = {2026},
  howpublished = {\url{https://top10gap.com/reports/stale-youtube-serps-2026}},
  note         = {Dataset last refreshed 2026-12-25T07:25:21.954Z. Live JSON: https://top10gap.com/api/opportunities}
}
```

## License & Attribution

This summary is published for research, citation, and MCP/agent discovery. Credit **Top10Gap** and link to the canonical report when reusing figures:

- Publisher: Top10Gap
- Canonical report: https://top10gap.com/reports/stale-youtube-serps-2026
- Methodology: https://top10gap.com/methodology

The live dataset remains available from Top10Gap's public JSON API and MCP server. Figures in this repository reflect the snapshot timestamped `2026-12-25T07:25:21.954Z`.
