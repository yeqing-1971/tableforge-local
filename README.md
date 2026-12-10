# TableForge Local Pro — Zero-Subscription Web Table & List Extractor

[![Get TableForge Local Pro ($14.90 Lifetime)](https://img.shields.io/badge/Gumroad-Get%20Lifetime%20Pro%20(%2414.90)-ff90e8?style=for-the-badge&logo=gumroad)](https://zhuyeqing3.gumroad.com/l/tableforge-local-pro)
[![Interactive Demo Playground](https://img.shields.io/badge/Live%20Demo-45--Item%20Playground-38bdf8?style=for-the-badge)](https://yeqing-1971.github.io/tableforge-local/)
[![Manifest V3](https://img.shields.io/badge/Manifest-V3%20(Chrome%20%7C%20Edge%20%7C%20Firefox)-34d399?style=for-the-badge)](#privacy--minimal-permissions)

![TableForge Local Pro Cover](https://public-files.gumroad.com/le0ewz3mr56ll5tae7v26dqn1byg)

**Stop paying $29–$49/month subscriptions just to export tables, directories, and product grids from your browser.**

**TableForge Local Pro** is a lightweight, 100% local Manifest V3 browser extension (Chrome, Edge, Firefox) that auto-detects repeating DOM structures and HTML tables, paginates cleanly with row deduplication, and exports straight to **Excel-safe UTF-8 BOM CSV**, **Clean JSON**, **Markdown tables**, **Obsidian YAML Frontmatter notes**, or **n8n / Make Webhooks** — with **zero servers, zero telemetry, and a one-time $14.90 lifetime license**.

---

## Live Interactive Test Playground

Try the 3-page, 45-item multi-layout test directory right in your browser:
👉 **[https://yeqing-1971.github.io/tableforge-local/](https://yeqing-1971.github.io/tableforge-local/)**

It includes:
- Repeating product card grids with real client-side pagination (3 pages × 15 items)
- Infinite-scroll / Load-more mode toggle
- Structured HTML comparison tables (`<table>`) with mixed Unicode / CJK characters to verify Excel UTF-8 BOM export integrity

---

## Why TableForge Local vs Cloud Subscription Scrapers

| Feature | Cloud Subscription Scrapers | TableForge Local Pro |
|---|---|---|
| **Pricing** | $29 – $49 / month forever | **$14.90 one-time lifetime** |
| **Data Privacy** | Scraped pages routed through cloud servers | **100% local in-browser processing** |
| **Permissions** | Often requests `<all_urls>` / broad host access | Strictly **`activeTab`, `storage`, `scripting`** |
| **Excel CJK / UTF-8 Export** | Frequently garbles Chinese/Japanese/accented text | **Native UTF-8 BOM CSV** (opens cleanly in Excel) |
| **Obsidian & Automation** | Usually missing or Enterprise-only | **Obsidian YAML `.md` + Direct n8n/Make Webhook Push** |
| **Auto-Pagination & Dedup** | Credit-metered per page | **Unlimited local pagination + infinite scroll dedup** |

---

## Privacy & Minimal Permissions

TableForge Local is intentionally engineered to avoid invasive browser permissions:

```json
"permissions": ["activeTab", "storage", "scripting"]
```

- **No `<all_urls>`**
- **No background tracking or remote analytics**
- **No external runtime dependencies** — pure vanilla MV3 JavaScript

---

## Quick Install (10 Seconds)

1. Get the complete signed release ZIP (`TableForge-Local-Pro-v1.0.zip`) on Gumroad:  
   👉 **[Download TableForge Local Pro ($14.90 Lifetime)](https://zhuyeqing3.gumroad.com/l/tableforge-local-pro)**
2. Unzip the package locally.
3. Open `chrome://extensions` (or `edge://extensions`), toggle **Developer Mode** ON, and click **Load unpacked** → select the unzipped folder.
4. Click the TableForge icon on any table/directory page (or on the [Live Demo Playground](https://yeqing-1971.github.io/tableforge-local/)).

---

## Pairs Natively with n8n Automation

Push extracted JSON rows straight from TableForge Local Pro into an automated content or lead-enrichment pipeline using our **[Production n8n AI Automation Suite (3 Error-Proof Workflows, 53 Nodes)](https://zhuyeqing3.gumroad.com/l/n8n-production-ai-suite)** — or lint your own n8n JSON files for free with **[n8n-production-ai-workflows](https://github.com/yeqing-1971/n8n-production-ai-workflows)**.

Need custom scraping rules or self-hosted n8n CRM pipelines? Open an issue or visit [zhuyeqing3.gumroad.com](https://zhuyeqing3.gumroad.com/).
