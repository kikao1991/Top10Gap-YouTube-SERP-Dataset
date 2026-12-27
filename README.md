# Top10Gap YouTube SERP Staleness Dataset & MCP Server (2026)

Live empirical audit of **320** commercial, buyer-intent YouTube keywords and **3,200** Top-10 organic videos across **7** high-RPM niches. This repository publishes Top10Gap's **State of Stale YouTube SERPs (2026)** dataset (CSV & JSON) plus documentation for the public read-only MCP server.

Dataset last refreshed (UTC): `2026-12-26T19:59:40.948Z`  
Source: `youtube-public-search`  
Live report: https://top10gap.com/reports/stale-youtube-serps-2026

## Canonical links

| Resource | URL |
| --- | --- |
| Homepage | https://top10gap.com |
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

Figures below match the live 320-keyword dataset in this repository and the canonical [2026 Stale YouTube SERPs Report](https://top10gap.com/reports/stale-youtube-serps-2026).

- Across **320** commercial YouTube keywords (**3,200** live Top-10 videos), **52.8%** of #1-ranking videos are 12+ months old and **21.9%** are 24+ months old.
- **50.9%** of audited buyer-intent SERPs (**163** of 320) still contain at least one outdated year tag (2021–2025) in the Top 10, representing **8.1%** of all Top-10 titles (**7.9%** specifically tagged 2023–2025).
- **71.2%** of Top-10 ranking videos (**2,277** of 3,200) hold their spot with fewer than 25,000 total views.
- Ecommerce & Shopify is the most vulnerable niche (avg Hijack Score **45/100**, avg Top-5 age **1.3 yr**). Cybersecurity & VPNs is the most competitive (avg **31.9/100**).
- The easiest buyer-intent keywords to hijack right now are [best shipping software for ecommerce](https://top10gap.com/opportunities/best-shipping-software-for-ecommerce) (**68/100**, avg Top-5 age **2.5 yr**) and [best 3PL for Shopify](https://top10gap.com/opportunities/best-3pl-for-shopify) (**68/100**, avg Top-5 age **3.1 yr**).
- The median Hijack Score across all 320 keywords is **37/100** (mean **36.8/100**), with **41.9%** (**134** keywords) scoring 40+ and **5.9%** (**19** keywords) scoring 55+.

| Metric | Value |
| --- | --- |
| Keywords analyzed | 320 |
| Top-10 videos analyzed | 3,200 |
| Niches | 7 |
| #1 video stale (12+ months) | 52.8% |
| #1 video stale (24+ months) | 21.9% |
| SERPs with outdated year tags | 50.9% (163 of 320) |
| Top-10 titles with outdated year tags | 8.1% (7.9% tagged 2023–2025) |
| Top-10 videos under 25k views | 71.2% (2,277 of 3,200) |
| Median Hijack Score | 37/100 |
| Mean Hijack Score | 36.8/100 |
| Keywords scoring 40+ | 134 (41.9%) |
| Keywords scoring 55+ | 19 (5.9%) |

## Niche Breakdown

Niches ranked by average Hijack Score. Higher scores indicate older Top-5 results, more outdated year tags, and weaker authority slots.

| Niche | Keywords | Avg Score | Avg Top-5 Age | #1 Stale (12m+) | Outdated Titles | Easiest Keyword |
| --- | --- | --- | --- | --- | --- | --- |
| [Ecommerce & Shopify](https://top10gap.com/niches/ecommerce-shopify) | 45 | 45/100 | 1.3 yr | 64.4% | 9.6% | [best shipping software for ecommerce](https://top10gap.com/opportunities/best-shipping-software-for-ecommerce) (68/100) |
| [Creator & Marketing](https://top10gap.com/niches/creator-marketing) | 46 | 37.5/100 | 1.2 yr | 67.4% | 9.1% | [best royalty free music for YouTube](https://top10gap.com/opportunities/best-royalty-free-music-for-youtube) (61/100) |
| [Crypto & Trading](https://top10gap.com/niches/crypto-trading) | 46 | 37.4/100 | 1 yr | 39.1% | 9.3% | [best crypto launchpad](https://top10gap.com/opportunities/best-crypto-launchpad) (56/100) |
| [Dev & Automation](https://top10gap.com/niches/dev-automation) | 46 | 35.7/100 | 1.1 yr | 65.2% | 8.7% | [best error tracking tools](https://top10gap.com/opportunities/best-error-tracking-tools) (64/100) |
| [AI & SaaS](https://top10gap.com/niches/ai-saas) | 46 | 35.5/100 | 11 mo | 56.5% | 6.7% | [Zapier alternatives](https://top10gap.com/opportunities/zapier-alternatives) (51/100) |
| [Finance & Prop Firms](https://top10gap.com/niches/finance-prop-firms) | 46 | 35/100 | 12 mo | 43.5% | 6.7% | [Crypto Fund Trader review](https://top10gap.com/opportunities/crypto-fund-trader-review) (60/100) |
| [Cybersecurity & VPNs](https://top10gap.com/niches/cybersecurity-vpn) | 45 | 31.9/100 | 11 mo | 33.3% | 6.7% | [PIA vs NordVPN](https://top10gap.com/opportunities/pia-vs-nordvpn) (53/100) |

## Top 15 Easiest Buyer-Intent Keywords to Hijack

Highest-scoring commercial keywords in the live directory, sorted by Hijack Score descending.

| # | Keyword | Niche | Hijack Score | Tier | #1 Video Age | #1 Views | Avg Top-5 Age |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | [best shipping software for ecommerce](https://top10gap.com/opportunities/best-shipping-software-for-ecommerce) | [Ecommerce & Shopify](https://top10gap.com/niches/ecommerce-shopify) | 68/100 | Hijackable | 2 yr | 2.3K | 2.5 yr |
| 2 | [best 3PL for Shopify](https://top10gap.com/opportunities/best-3pl-for-shopify) | [Ecommerce & Shopify](https://top10gap.com/niches/ecommerce-shopify) | 68/100 | Hijackable | 4 yr | 7K | 3.1 yr |
| 3 | [best error tracking tools](https://top10gap.com/opportunities/best-error-tracking-tools) | [Dev & Automation](https://top10gap.com/niches/dev-automation) | 64/100 | Hijackable | 1 yr | 211 | 2.2 yr |
| 4 | [Zendrop vs CJdropshipping](https://top10gap.com/opportunities/zendrop-vs-cjdropshipping) | [Ecommerce & Shopify](https://top10gap.com/niches/ecommerce-shopify) | 64/100 | Hijackable | 3 yr | 11K | 1.8 yr |
| 5 | [best royalty free music for YouTube](https://top10gap.com/opportunities/best-royalty-free-music-for-youtube) | [Creator & Marketing](https://top10gap.com/niches/creator-marketing) | 61/100 | Hijackable | 3 yr | 984K | 3.4 yr |
| 6 | [Crypto Fund Trader review](https://top10gap.com/opportunities/crypto-fund-trader-review) | [Finance & Prop Firms](https://top10gap.com/niches/finance-prop-firms) | 60/100 | Hijackable | 7 mo | 9.4K | 1.3 yr |
| 7 | [best Shopify app for abandoned cart](https://top10gap.com/opportunities/best-shopify-app-for-abandoned-cart) | [Ecommerce & Shopify](https://top10gap.com/niches/ecommerce-shopify) | 60/100 | Hijackable | 3 yr | 414 | 2.5 yr |
| 8 | [Buffer vs Hootsuite](https://top10gap.com/opportunities/buffer-vs-hootsuite) | [Creator & Marketing](https://top10gap.com/niches/creator-marketing) | 60/100 | Hijackable | 2 yr | 862 | 1.7 yr |
| 9 | [ConvertKit vs Mailchimp](https://top10gap.com/opportunities/convertkit-vs-mailchimp) | [Creator & Marketing](https://top10gap.com/niches/creator-marketing) | 59/100 | Hijackable | 7 mo | 278 | 2.2 yr |
| 10 | [Northbeam vs Triple Whale](https://top10gap.com/opportunities/northbeam-vs-triple-whale) | [Ecommerce & Shopify](https://top10gap.com/niches/ecommerce-shopify) | 58/100 | Hijackable | 4 yr | 3K | 2.2 yr |
| 11 | [Shopify Plus pricing](https://top10gap.com/opportunities/shopify-plus-pricing) | [Ecommerce & Shopify](https://top10gap.com/niches/ecommerce-shopify) | 57/100 | Hijackable | 6 yr | 1.5K | 3.4 yr |
| 12 | [best crypto launchpad](https://top10gap.com/opportunities/best-crypto-launchpad) | [Crypto & Trading](https://top10gap.com/niches/crypto-trading) | 56/100 | Hijackable | 1 yr | 3.6K | 1.4 yr |
| 13 | [best email marketing for Shopify](https://top10gap.com/opportunities/best-email-marketing-for-shopify) | [Ecommerce & Shopify](https://top10gap.com/niches/ecommerce-shopify) | 56/100 | Hijackable | 2 yr | 3.7K | 1.8 yr |
| 14 | [best Shopify review app](https://top10gap.com/opportunities/best-shopify-review-app) | [Ecommerce & Shopify](https://top10gap.com/niches/ecommerce-shopify) | 56/100 | Hijackable | 2 yr | 47K | 1.6 yr |
| 15 | [best Shopify dropshipping app](https://top10gap.com/opportunities/best-shopify-dropshipping-app) | [Ecommerce & Shopify](https://top10gap.com/niches/ecommerce-shopify) | 56/100 | Hijackable | 3 yr | 1.1K | 1.9 yr |

## Methodology

Every keyword is scored from **0 to 100** using live organic YouTube Top-10 search results. Full formula: https://top10gap.com/methodology

| Signal | Max points | What it measures |
| --- | --- | --- |
| Staleness | 35 | Top-5 and Top-10 videos aged 18+ and 24+ months |
| Outdated year tags | 20 | 4 pts per Top-5 title containing a past year (2021–2025) |
| Weak authority slots | 25 | Low view velocity for age (<5K views, <15K at 6m+, <800/mo at 12m+, or <20% of SERP median at 3m+) |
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
curl -sS "https://top10gap.com/api/opportunities/best-shipping-software-for-ecommerce"
```

## Citation

Plain citation:

> Top10Gap. (2026). *State of Stale YouTube SERPs (2026): Live Analysis of 320 Buyer-Intent Keywords*. https://top10gap.com/reports/stale-youtube-serps-2026

BibTeX:

```bibtex
@misc{top10gap2026stale,
  title        = {State of Stale YouTube SERPs (2026): Live Analysis of 320 Buyer-Intent Keywords},
  author       = {{Top10Gap}},
  year         = {2026},
  howpublished = {\url{https://top10gap.com/reports/stale-youtube-serps-2026}},
  note         = {Dataset last refreshed 2026-12-26T19:59:40.948Z. Live JSON: https://top10gap.com/api/opportunities}
}
```

## License & Attribution

This summary is published for research, citation, and MCP/agent discovery. Credit **Top10Gap** and link to the canonical report when reusing figures:

- Publisher: Top10Gap
- Canonical report: https://top10gap.com/reports/stale-youtube-serps-2026
- Methodology: https://top10gap.com/methodology

License: [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/), the same license as the [Kaggle dataset](https://www.kaggle.com/datasets/top10gap/top10gap-2026-youtube-buyer-keywords-serp-320). See [`LICENSE`](LICENSE).

The live dataset remains available from Top10Gap's public JSON API and MCP server. Figures in this repository reflect the snapshot timestamped `2026-12-26T19:59:40.948Z`.
