# 50 Production n8n AI Agent Workflows (2026 Edition)

> **3 Complete Working `.n8n.json` Workflows Included FREE in [`free-samples/`](./free-samples/)** — import directly into self-hosted **n8n** or **n8n Cloud** (`Workflows -> Import from File`) and run with **OpenAI, Gemini, Claude, or OpenRouter**.

[![Live Interactive 50-Workflow Explorer](https://img.shields.io/badge/Live_Interactive_Explorer-Inspect_All_50_Graphs-00e5a0?style=for-the-badge)](https://gobinik44-beep.github.io/autocomm-tools/tools/n8n-50-vault.html)
[![Get All 50 Workflows ($19 One-Time)](https://img.shields.io/badge/Unlock_All_50_JSONs-%2419_One--Time-38bdf8?style=for-the-badge)](https://whop.com/checkout/plan_cSFkqJ5EhpSuR)

---

## Standard 7-Node Production Architecture (Every Workflow)

Every workflow in this repository and the full 50-workflow vault follows a hardened 7-node n8n architecture with strict JSON schema parsing, confidence gating, retry logic, and low-confidence escalation:

```mermaid
flowchart LR
    A["1. Webhook / Schedule Trigger"] --> B["2. Normalize & Sanitize Payload"]
    B --> C["3. AI Agent Reasoning (OpenAI / Gemini / Claude / OpenRouter)"]
    C --> D["4. Parse & Guard Strict JSON"]
    D --> E{"5. Confidence Gate (>= 70)"}
    E -- Pass --> F["6. Primary Action Dispatch (CRM / Slack / Email / Notion / Sheets)"]
    E -- Low Confidence --> G["7. Ops Escalation Alert"]
```

---

## 3 Free Working `.n8n.json` Workflows (Ready to Import Now)

| # | File | Category | What It Automates |
| :-: | :--- | :--- | :--- |
| **#01** | [`01-inbound-lead-qualifier-router.n8n.json`](./free-samples/01-inbound-lead-qualifier-router.n8n.json) | AI Sales & Lead Gen | Scores inbound webhook leads 0–100, extracts budget/timeline, drafts a 2-line opener, routes hot leads to Slack/CRM. |
| **#11** | [`11-faceless-shorts-script-storyboard-engine.n8n.json`](./free-samples/11-faceless-shorts-script-storyboard-engine.n8n.json) | Content & Media Ops | Generates 45-sec high-retention video script, 3-sec hook, shot-by-shot AI visual prompts & tags. |
| **#21** | [`21-rag-support-ticket-triage-agent.n8n.json`](./free-samples/21-rag-support-ticket-triage-agent.n8n.json) | AI Support & RAG | Classifies incoming support tickets, checks KB context, drafts grounded reply with confidence gating. |

### Quick Import (Self-Hosted n8n or n8n Cloud)
1. Download any `.n8n.json` file from [`free-samples/`](./free-samples/) (or inspect live in the **[Interactive 50-Workflow Explorer](https://gobinik44-beep.github.io/autocomm-tools/tools/n8n-50-vault.html)**).
2. In n8n, open **Workflows → Import from File** (or paste JSON).
3. Set your environment variables:
   - `OPENAI_API_KEY` (or `LLM_BASE_URL` for OpenRouter / Gemini OpenAI-compat / local Ollama)
   - `LLM_MODEL` (default: `gpt-4o-mini`)
   - `PRIMARY_WEBHOOK_URL` (Slack / Discord / CRM webhook)
4. Click **Test Workflow**.

---

## Full 50-Workflow Catalog (5 Categories)

- **Live Interactive Preview (Inspect All 50 Graphs):** [https://gobinik44-beep.github.io/autocomm-tools/tools/n8n-50-vault.html](https://gobinik44-beep.github.io/autocomm-tools/tools/n8n-50-vault.html)
- **Full 57-File ZIP Bundle (`$19` One-Time — Instant Download, Zero Subscription):** [https://whop.com/checkout/plan_cSFkqJ5EhpSuR](https://whop.com/checkout/plan_cSFkqJ5EhpSuR)
  - All 50 structurally validated `.n8n.json` workflows
  - Offline 50-Workflow HTML Explorer App
  - 3-Sheet Live-Formula LLM API Cost & Token Estimator Workbook (`.xlsx`)
  - Step-by-Step Setup SOP + Commercial License

| # | Category | Filename | Workflow | Trigger | Access |
| :-: | :--- | :--- | :--- | :-: | :--- |
| #01 | AI Sales & Lead Gen | `01-inbound-lead-qualifier-router.n8n.json` | Inbound Lead Qualifier & Hot-Lead Router | `WEBHOOK` | **FREE in `free-samples/`** |
| #02 | AI Sales & Lead Gen | `02-cold-email-icebreaker-enricher.n8n.json` | AI Cold Email Personalizer & Company Enricher | `WEBHOOK` | Full Vault ($19) |
| #03 | AI Sales & Lead Gen | `03-discovery-call-to-proposal-generator.n8n.json` | Discovery Call Transcript to SOW & Proposal Builder | `WEBHOOK` | Full Vault ($19) |
| #04 | AI Sales & Lead Gen | `04-missed-call-sms-ai-callback-agent.n8n.json` | Missed-Call Instant SMS & Booking Recovery Agent | `WEBHOOK` | Full Vault ($19) |
| #05 | AI Sales & Lead Gen | `05-linkedin-commenter-lead-capture.n8n.json` | Social Comment-to-DM Lead Magnet Fulfiller | `WEBHOOK` | Full Vault ($19) |
| #06 | AI Sales & Lead Gen | `06-stale-deal-revival-sequencer.n8n.json` | Stale CRM Deal Revival & Re-Engagement Agent | `SCHEDULE` | Full Vault ($19) |
| #07 | AI Sales & Lead Gen | `07-competitor-job-posting-intent-radar.n8n.json` | Hiring-Intent B2B Lead Scraper & Pitch Drafter | `SCHEDULE` | Full Vault ($19) |
| #08 | AI Sales & Lead Gen | `08-rfp-document-analyzer-scorer.n8n.json` | RFP & Tender Document Go/No-Go Scorer | `WEBHOOK` | Full Vault ($19) |
| #09 | AI Sales & Lead Gen | `09-meeting-prep-executive-dossier.n8n.json` | Pre-Call Executive Prospect Dossier Bot | `SCHEDULE` | Full Vault ($19) |
| #10 | AI Sales & Lead Gen | `10-referral-trigger-after-5star-nps.n8n.json` | 5-Star NPS Automatic Referral & Case Study Harvester | `WEBHOOK` | Full Vault ($19) |
| #11 | Faceless Content & Social | `11-faceless-shorts-script-storyboard-engine.n8n.json` | Faceless TikTok/Shorts Viral Script & Scene Storyboard Engine | `SCHEDULE` | **FREE in `free-samples/`** |
| #12 | Faceless Content & Social | `12-youtube-video-to-10-social-assets.n8n.json` | 1 YouTube Video to 10 Multi-Platform Content Assets | `WEBHOOK` | Full Vault ($19) |
| #13 | Faceless Content & Social | `13-viral-outlier-competitor-tracker.n8n.json` | Competitor Viral Outlier Video & Hook Tracker | `SCHEDULE` | Full Vault ($19) |
| #14 | Faceless Content & Social | `14-rss-news-to-daily-carousel-builder.n8n.json` | Trending Industry News to LinkedIn/IG Carousel Draft | `SCHEDULE` | Full Vault ($19) |
| #15 | Faceless Content & Social | `15-seo-longform-blog-brief-and-draft.n8n.json` | High-Intent SEO Keyword to Structured Article & FAQ JSON-LD | `WEBHOOK` | Full Vault ($19) |
| #16 | Faceless Content & Social | `16-youtube-comment-topic-miner.n8n.json` | YouTube Comment Question & Pain-Point Video Idea Miner | `SCHEDULE` | Full Vault ($19) |
| #17 | Faceless Content & Social | `17-podcast-episode-show-notes-and-clips.n8n.json` | Podcast Transcript to Show Notes, Chapters & Clip Timecodes | `WEBHOOK` | Full Vault ($19) |
| #18 | Faceless Content & Social | `18-newsletter-curator-and-subject-tester.n8n.json` | Weekly Automated Niche Newsletter Curator + 5 Subject Lines | `SCHEDULE` | Full Vault ($19) |
| #19 | Faceless Content & Social | `19-ad-hook-and-angle-variation-factory.n8n.json` | Paid Ad Hook, Angle & UGC Script Variation Factory | `WEBHOOK` | Full Vault ($19) |
| #20 | Faceless Content & Social | `20-content-calendar-auto-scheduler-sync.n8n.json` | Notion Content Calendar Status Sync & Publishing Reminder | `SCHEDULE` | Full Vault ($19) |
| #21 | AI Support & RAG | `21-rag-support-ticket-triage-agent.n8n.json` | RAG Support Ticket Classifier & Grounded Reply Drafter | `WEBHOOK` | **FREE in `free-samples/`** |
| #22 | AI Support & RAG | `22-churn-and-refund-risk-detector.n8n.json` | Urgent Churn & Refund-Risk Sentiment Escalation Bot | `WEBHOOK` | Full Vault ($19) |
| #23 | AI Support & RAG | `23-whatsapp-telegram-ai-concierge.n8n.json` | 24/7 WhatsApp / Telegram Business FAQ & Lead Concierge | `WEBHOOK` | Full Vault ($19) |
| #24 | AI Support & RAG | `24-google-trustpilot-review-responder.n8n.json` | 5-Star & Negative Review AI Response Manager | `SCHEDULE` | Full Vault ($19) |
| #25 | AI Support & RAG | `25-bug-report-to-github-linear-triager.n8n.json` | User Bug Report to Structured GitHub/Linear Issue Builder | `WEBHOOK` | Full Vault ($19) |
| #26 | AI Support & RAG | `26-kb-gap-weekly-detector.n8n.json` | Weekly Support Knowledgebase Gap Analyzer | `SCHEDULE` | Full Vault ($19) |
| #27 | AI Support & RAG | `27-vip-customer-onboarding-concierge.n8n.json` | Post-Purchase VIP Welcome & Day-3 Check-In Concierge | `WEBHOOK` | Full Vault ($19) |
| #28 | AI Support & RAG | `28-multilingual-support-auto-translator.n8n.json` | Bi-Directional Multilingual Support Ticket Translator | `WEBHOOK` | Full Vault ($19) |
| #29 | AI Support & RAG | `29-feature-request-aggregator-scorer.n8n.json` | Customer Feature Request Cluster & Revenue-Weight Scorer | `WEBHOOK` | Full Vault ($19) |
| #30 | AI Support & RAG | `30-sla-breach-countdown-watchdog.n8n.json` | Support Ticket SLA Breach Watchdog & Auto-Escalator | `SCHEDULE` | Full Vault ($19) |
| #31 | E-Commerce & Store Ops | `31-instant-digital-order-fulfillment-router.n8n.json` | Instant Digital Product Order Verification & Delivery Router | `WEBHOOK` | Full Vault ($19) |
| #32 | E-Commerce & Store Ops | `32-abandoned-checkout-3step-recovery.n8n.json` | Abandoned Checkout Personalized 3-Step AI Recovery | `WEBHOOK` | Full Vault ($19) |
| #33 | E-Commerce & Store Ops | `33-etsy-shopify-margin-and-fee-alert.n8n.json` | Real-Time Margin & Etsy Offsite-Ads Fee Leak Watchdog | `WEBHOOK` | Full Vault ($19) |
| #34 | E-Commerce & Store Ops | `34-daily-roas-and-pnl-executive-digest.n8n.json` | Daily 8 AM Store Revenue, Ad Spend & Net P&L Digest | `SCHEDULE` | Full Vault ($19) |
| #35 | E-Commerce & Store Ops | `35-product-listing-seo-optimizer.n8n.json` | Etsy / Shopify / Whop High-Converting Listing SEO Rewriter | `WEBHOOK` | Full Vault ($19) |
| #36 | E-Commerce & Store Ops | `36-competitor-price-and-promo-watcher.n8n.json` | Competitor Pricing & Offer Change Monitor | `SCHEDULE` | Full Vault ($19) |
| #37 | E-Commerce & Store Ops | `37-failed-subscription-dunning-recovery.n8n.json` | Failed Subscription Payment Smart Dunning Recovery | `WEBHOOK` | Full Vault ($19) |
| #38 | E-Commerce & Store Ops | `38-inventory-low-stock-reorder-po.n8n.json` | Low-Stock Inventory Forecaster & Supplier PO Drafter | `SCHEDULE` | Full Vault ($19) |
| #39 | E-Commerce & Store Ops | `39-affiliate-partner-onboarding-kit.n8n.json` | New Affiliate Auto-Onboarding & Swipe-Asset Dispatcher | `WEBHOOK` | Full Vault ($19) |
| #40 | E-Commerce & Store Ops | `40-chargeback-evidence-pack-compiler.n8n.json` | Chargeback & Dispute Evidence Dossier Auto-Compiler | `WEBHOOK` | Full Vault ($19) |
| #41 | Agency Ops & LLM Control | `41-llm-token-spend-circuit-breaker.n8n.json` | LLM API Token Spend Circuit Breaker & Cost Guardrail | `SCHEDULE` | Full Vault ($19) |
| #42 | Agency Ops & LLM Control | `42-multi-model-ai-fallback-router.n8n.json` | Multi-Model LLM Complexity & Failover Router | `WEBHOOK` | Full Vault ($19) |
| #43 | Agency Ops & LLM Control | `43-new-client-workspace-provisioner.n8n.json` | Zero-Touch New Client Onboarding Workspace Provisioner | `WEBHOOK` | Full Vault ($19) |
| #44 | Agency Ops & LLM Control | `44-overdue-invoice-escalation-chaser.n8n.json` | Automated Overdue Invoice Escalation Sequence (3d/7d/14d) | `SCHEDULE` | Full Vault ($19) |
| #45 | Agency Ops & LLM Control | `45-weekly-client-kpi-report-generator.n8n.json` | Automated Friday Client KPI & Wins Executive Report | `SCHEDULE` | Full Vault ($19) |
| #46 | Agency Ops & LLM Control | `46-meeting-action-items-to-task-board.n8n.json` | Client Call Recording to Action-Item Task Extractor | `WEBHOOK` | Full Vault ($19) |
| #47 | Agency Ops & LLM Control | `47-contractor-timesheet-and-margin-audit.n8n.json` | Contractor Hours vs Retainer Margin Profitability Auditor | `SCHEDULE` | Full Vault ($19) |
| #48 | Agency Ops & LLM Control | `48-sop-screen-notes-to-playbook-writer.n8n.json` | Raw Loom/Voice Notes to Clean Employee SOP Formatter | `WEBHOOK` | Full Vault ($19) |
| #49 | Agency Ops & LLM Control | `49-webhook-dead-letter-error-monitor.n8n.json` | Production n8n Workflow Failure & Error Recovery Monitor | `WEBHOOK` | Full Vault ($19) |
| #50 | Agency Ops & LLM Control | `50-monthly-retainer-renewal-upsell-radar.n8n.json` | Retainer Renewal & Quarterly Upsell Opportunity Radar | `SCHEDULE` | Full Vault ($19) |

---

## License
- The 3 workflows inside `free-samples/` are free to import, modify, and self-host under the MIT License.
- The full 50-workflow commercial bundle includes a single-operator commercial license via [AutoCommerce Digital Vault](https://autocommerce-digital-vault.whop.site/n8n).
