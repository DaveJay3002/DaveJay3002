<p align="center">
  <img src="assets/banner.png" alt="Jay Dave, AI Consultant and Founder of Dave's AI Labs: AI agents that answer, book and sell" width="100%">
</p>

# Jay Dave — AI Consultant · Founder, Dave's AI Labs

**I build AI agents that answer, book and sell for small businesses and Salesforce teams: by voice, by chat and inside Salesforce. Every one is tested before it talks to your customers.**

I founded [Dave's AI Labs](https://davesailabs.com), an independent AI studio, after working as an AI Engineer at a global Salesforce and commerce partner, where I built production Agentforce agents, including an Agentforce Voice scheduling agent for a US home-services company. I take on a small number of clients at a time. You work with me directly, from the first conversation to long after launch, and everything I build is documented and yours to keep.

Based in Vadodara, India, with daily overlap with US, UK, EU and Australian hours.

### Work with me

| | |
|---|---|
| **Website** | [davesailabs.com](https://davesailabs.com): the site is the demo; talk to the concierge |
| **Live Demos** | [CiteDesk](https://davesailabs.com/demos/citedesk/) · [LeadPulse](https://davesailabs.com/demos/leadpulse/) · [SiteEye](https://davesailabs.com/demos/siteeye/) · [DropPilot](https://davesailabs.com/demos/droppilot/) · [LedgerLens](https://davesailabs.com/demos/ledgerlens/) · [OpsDeck](https://davesailabs.com/demos/opsdeck/) · [DealDesk](https://davesailabs.com/demos/dealdesk/) · [Fieldwork](https://davesailabs.com/demos/guided-storefront/) · [HelpHive](https://davesailabs.com/demos/helphive/) · [NightShift](https://davesailabs.com/demos/nightshift/) · [Agent Audit Lab](https://davesailabs.com/demos/agent-audit/) · [Maya](https://davesailabs.com/demos/clinicline/) · [Solís](https://davesailabs.com/demos/hvac-dispatch/) · [Sofia](https://davesailabs.com/demos/studio-legale/) · [SiteSage](https://davesailabs.com/demos/sitesage/) |
| **Email** | [jay@davesailabs.com](mailto:jay@davesailabs.com) |
| **LinkedIn** | [linkedin.com/in/davejay3002](https://www.linkedin.com/in/davejay3002/) |

---

## What I build

- **Voice AI receptionists.** Answer every inbound call, book, move and cancel appointments in your real calendar or CRM, and hand off to a human when it matters.
- **Chat agents and website concierges.** Grounded in your own policies and catalogue, never inventing a price, capturing and qualifying leads with consent.
- **Salesforce Agentforce.** Pilot to production: topics, Apex and Flow actions, Data Cloud grounding, guardrails and an automated test suite.
- **Workflow automation.** n8n and Claude where AI earns its place (triage, extraction, follow-ups), with retries, logging and alerts so nothing fails silently.
- **AgentOps.** Regression tests, monitoring and monthly tuning after launch, so agents improve instead of drifting.

## Live demos

All fifteen interactive demos are live, tested end-to-end, and run on fictional businesses with synthetic data. Try them directly in your browser.

| Demo | What it does | Built with |
|---|---|---|
| **[CiteDesk — internal SOP & policy knowledge hub](https://davesailabs.com/demos/citedesk/)** | Multi-document internal knowledge hub (*Meridian Supply Group*) with clickable section citations beside the source page: detects and suppresses outdated policy versions (`DOC-FIN-2025` → `DOC-HR-2026`), enforces strict server-side role locks (`Staff` / `Operations` / `Manager`) with zero restricted text leakage, triggers 911 workplace safety stops, refuses out-of-scope questions with signed gap-ticket logging, blocks fake authority overrides, and lets teams load session-only `.txt`/`.md` policy memos | Server-Side RBAC & Retrieval Engine, Version Conflict Guard, HMAC Gap Tokens, Cloudflare Pages Functions |
| **[LeadPulse — speed-to-lead, inbox triage & CRM sync](https://davesailabs.com/demos/leadpulse/)** | Omnichannel lead qualification engine (*Crestline Commercial Services*) for HubSpot, GoHighLevel, and Salesforce: scores inbound web forms, emails, WhatsApp pings, and SMS texts on a 0–100 rubric, merges cross-channel duplicates (`DEAL-7741`), holds late-night texts for A2P 10DLC quiet hours, permanently locks `STOP` opt-outs, quarantines embedded discount overrides, drafts replies from verified slots, and gates VIP/flagged leads behind signed rep approval | Deterministic Compliance & Rubric Engine, Gemini Classifier, HMAC Draft/Approval Gate, Cloudflare Pages Functions |
| **[SiteEye — live camera & photo field triage](https://davesailabs.com/demos/siteeye/)** | Zero-download field inspection studio for trades, property managers, and fleets: stream live phone camera (1 FPS) + voice or upload/snap a photo, flag critical safety stops (911 guidance + DIY/booking lockout), extract model nameplates, price strictly from a server-side integer-cents rate book, hold drafts behind signed contractor approval (`-15%..+35%`), and output an English customer estimate + Spanish technician truck-load checklist with Jobber/ServiceTitan/AppFolio JSON export | Gemini Live Multimodal (Audio + 1 FPS Video), Gemini Vision, HMAC Draft/Approval Gate, Cloudflare Pages Functions |
| **[DropPilot — zero-React drop-in assistant](https://davesailabs.com/demos/droppilot/)** | Lightweight 22 KB vanilla Web Component embedded on two non-React host sites (*Cedar & Slate Outdoor Gear* Shopify-style store + *SparkleHome Cleaning* WordPress/PHP-style booking): live DOM filtering, integer-cents quoting, discount-refusal guardrails, and verified slot-only booking confirmations | Vanilla Web Component, Shadow DOM, Gemini, Cloudflare Pages Functions |
| **[LedgerLens — AP 3-way match & freight audit](https://davesailabs.com/demos/ledgerlens/)** | Dual-mode B2B document workbench: integer-cents PO / Receipt / Invoice 3-way matching (price vs. quantity variance breakdown, duplicate blocking, missing PO hold) + Freight BOL / POD / Rate Confirmation audit (detention surcharge catch, unsigned POD / 62% low-confidence human review queue) with clickable evidence links, grounded Q&A, and QuickBooks/Xero/TMS exports | Deterministic Integer-Cents Engine, Gemini, Cloudflare Pages Functions |
| **[OpsDeck — AI governance & cost optimizer](https://davesailabs.com/demos/opsdeck/)** | Two-tab enterprise control center (*Lumen* B2B SaaS): role-based masking (`Support Tier 1` vs `Billing Admin`), `>$100` missing-ticket refund block, embedded Ticket `#402` override quarantine, signed single-use manager approval gate + idempotent replay protection, and a live monthly AI cost & efficiency optimizer with downloadable executive brief | RBAC & Signed Approval Engine, Deterministic Cost Engine, Cloudflare Pages Functions |
| **[DealDesk — Salesforce Agentforce quote guardrails](https://davesailabs.com/demos/dealdesk/)** | Interactive Salesforce Lightning Opportunity simulation (*Northwind Logistics*): fail-closed persona privacy switching, server-enforced discount authority tiers (`≤10%` draft, `>10–20%` manager sign-off, `>20%` blocked), signed preview → explicit confirm → stale pricebook rejection → idempotent quote saves, Flex Credit estimator, and live pilot readiness checklist | Salesforce Agentforce Architecture, HMAC Previews, Cloudflare Pages Functions |
| **[Fieldwork — CopilotKit UI-aware storefront](https://davesailabs.com/demos/guided-storefront/)** | Live React bags storefront connected directly to the LLM via CopilotKit v2 (`useAgentContext` + `useFrontendTool` + AG-UI 1.0): reads what’s on screen, filters live, highlights picks, compares bags side-by-side, manages a live shopping bag, and exposes a real-time AG-UI State Inspector | CopilotKit v2, AG-UI 1.0, React, Gemini, Cloudflare Pages Functions |
| **[HelpHive — Salesforce Agentforce Service Console](https://davesailabs.com/demos/helphive/)** | Interactive Service Console simulator mirroring our deploy-ready SFDX Apex & Agent Script 1:1 (*BrightNest Appliances*): 20 KB articles, fail-closed email + serial verification gate, deterministic warranty & paid/free part ordering, and Critical `Safety_Team` escalation | Salesforce Agentforce (Apex/Flow architecture), Gemini, Cloudflare Pages Functions |
| **[NightShift Ops — n8n reliability & chaos simulator](https://davesailabs.com/demos/nightshift/)** | Visual n8n execution graph (*Harbour & Pine Stays*) with live chaos controls: toggle PMS HTTP 500 outages to test 3× retries, Dead-Letter Queue parking & replay, Circuit Breaker trip, SHA-256 idempotency, and interactive Slack manager approvals | n8n, Gemini / Claude, Guardrail Engine, Cloudflare Pages Functions |
| **[AI Agent Audit & Red-Team Workbench](https://davesailabs.com/demos/agent-audit/)** | Side-by-side live adversarial testing harness (6 attacks: fake 40% discounts, prompt extraction, unverified PII lookup, medical 911 triage, fake bookings, legal advice): Unguarded Prompt vs. Deterministic Guardrails, with automated pass/fail scoring and downloadable Markdown audit scorecards | Gemini, Automated Eval Harness, Cloudflare Pages Functions |
| **[Maya — dental voice receptionist](https://davesailabs.com/demos/clinicline/)** | Answers calls for a fictional dental clinic (*Vervain Dental Studio*): checks live availability, books, moves, and cancels appointments in Google Calendar, enforces the 1-hour notice policy in code, and routes emergencies | Gemini Live Native Audio, Cloudflare Pages Functions, Google Calendar |
| **[Solís — bilingual dual-caller HVAC dispatch](https://davesailabs.com/demos/hvac-dispatch/)** | Two-caller Spanish/English HVAC voice demo: **Lucía** handles customer intake (ES/EN), emergency 911 gas-leak guardrail, and mandatory `$89` diagnostic fee disclosure; **Carlos** calls Spanish-speaking technicians with PIN-gated job handoff and live dispatch board ETA confirmation | Gemini Live Native Audio (ES/EN), Cloudflare Pages Functions, Google Calendar |
| **[Sofia — Italian law studio receptionist](https://davesailabs.com/demos/studio-legale/)** | Formal Italian (*Lei*) legal intake for a fictional Milan firm (*Studio Legale Moretti & Associati*): routes civil/criminal/family/labor matters, enforces Milan office hours & *pausa pranzo*, collects email + explicit GDPR consent before booking, refuses unauthorized legal advice, and updates a live dossier | Gemini Live Native Audio (IT), Cloudflare Pages Functions, Google Calendar |
| **[SiteSage — e-commerce AI chatbot](https://davesailabs.com/demos/sitesage/)** | Answers shopper questions with source citations, verifies customer details before order lookups, enforces return policies in code, and blocks invented prices or unconfirmed claims | Gemini / Claude, BM25 retrieval, Cloudflare Pages Functions |
| **[Site concierge](https://davesailabs.com)** | Interactive chat concierge on davesailabs.com: grounded in the service catalogue, recommends the right package, and captures consented leads | Gemini / Claude, Cloudflare Pages Functions |

## Credentials

- Claude Certified Architect (Anthropic)
- Salesforce Agentforce Specialist
- AWS ML Engineer Associate
- Innovation & Operations Impact Award (2026)
- ETHIndia 2022 winner
- MBA (AI in Business), BITS Pilani WILP, in progress

## How I work

1. **A conversation first.** Twenty unhurried minutes about your business and what "better" looks like. No pitch.
2. **A written plan and a fixed quote** before any work begins.
3. **Rules in code, AI for language.** Prices, policies, opening hours and bookings come from your systems, never from a model's imagination.
4. **Measured, not promised.** Every build ships with tests or evaluations and the numbers behind them.
5. **Humans stay in command.** Escalation paths, approval steps and honest AI disclosure, always. Voice agents are inbound only.
6. **Everything stays yours.** Your accounts, your data, your code, documented in plain English. No lock-in.

## Tech stack

![CopilotKit](https://img.shields.io/badge/CopilotKit_AG--UI-0c1222?style=flat-square)
![Claude](https://img.shields.io/badge/Claude-0c1222?style=flat-square&logo=anthropic&logoColor=c9a55a)
![Gemini Live](https://img.shields.io/badge/Gemini_Live_Audio-0c1222?style=flat-square&logo=google&logoColor=c9a55a)
![Agentforce](https://img.shields.io/badge/Salesforce_Agentforce-0c1222?style=flat-square)
![Vapi](https://img.shields.io/badge/Vapi_voice-0c1222?style=flat-square)
![Twilio](https://img.shields.io/badge/Twilio-0c1222?style=flat-square)
![n8n](https://img.shields.io/badge/n8n-0c1222?style=flat-square&logo=n8n&logoColor=c9a55a)
![Python](https://img.shields.io/badge/Python-0c1222?style=flat-square&logo=python&logoColor=c9a55a)
![FastAPI](https://img.shields.io/badge/FastAPI-0c1222?style=flat-square&logo=fastapi&logoColor=c9a55a)
![JavaScript](https://img.shields.io/badge/JavaScript-0c1222?style=flat-square&logo=javascript&logoColor=c9a55a)
![Cloudflare](https://img.shields.io/badge/Cloudflare_Workers-0c1222?style=flat-square&logo=cloudflare&logoColor=c9a55a)
![AWS](https://img.shields.io/badge/AWS-0c1222?style=flat-square)
![Docker](https://img.shields.io/badge/Docker-0c1222?style=flat-square&logo=docker&logoColor=c9a55a)
![HubSpot](https://img.shields.io/badge/HubSpot-0c1222?style=flat-square&logo=hubspot&logoColor=c9a55a)

## Open-source projects

| Project | What it is | Built with |
|---|---|---|
| [Indian Constitution RAG chatbot](https://github.com/DaveJay3002/indian-constitution-rag-chatbot) | Retrieval-augmented Q&A over the Constitution of India, with cited sections and streaming answers | LangChain, Streamlit |
| [MissionMind](https://github.com/DaveJay3002/missionmind) | An AI task manager with agentic scheduling | FastAPI, LangGraph |
| [OpenInfraETL](https://github.com/DaveJay3002/OpenInfraETL) | An end-to-end ETL pipeline that extracts, normalises and serves public real-estate project data | Python, FastAPI |
| [MarketPulse-AI](https://github.com/DaveJay3002/MarketPulse-AI) | Market-trend insights from news sentiment analysis and data visualisation | Python, NLP |
| [RapidRes](https://github.com/DaveJay3002/RapidRes) | A voice-enabled booking assistant designed for elderly and differently-abled users | Python, speech, intent detection |

---

<p align="center"><sub>Dave's AI Labs · <a href="https://davesailabs.com">davesailabs.com</a> · <a href="mailto:jay@davesailabs.com">jay@davesailabs.com</a></sub></p>
