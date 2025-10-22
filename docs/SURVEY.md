# 🧭 Félix Pago — Company & Engineering Wiki

---

## 📚 Table of Contents

1. [Company Overview](#-company-overview)  
2. [Meaning of the Name “Félix”](#-meaning-of-the-name-félix)  
3. [Funding Journey and Series Stages](#-funding-journey-and-series-stages)  
4. [Major Investors and Portfolios](#-major-investors-and-portfolios)  
5. [Business Model & Core Value Proposition](#-business-model--core-value-proposition)  
6. [User Journey](#-user-journey)  
7. [Technology & Infrastructure Overview](#-technology--infrastructure-overview)  
8. [Key Achievements](#-key-achievements)  
9. [Engineering & Platform Challenges](#-engineering--platform-challenges)  
10. [Opportunities for Engineering and Platform Teams](#-opportunities-for-engineering-and-platform-teams)  
11. [Strategic Decisions & Rationale](#-strategic-decisions--rationale)  
12. [Summary Statement](#-summary-statement)
13. [Competitive Landscape](#-competitive-landscape)
14. [References](#-references)

---

## 📌 Company Overview

- **Name:** Félix Pago (Félix Technologies Inc.)  
- **Headquarters:** San Francisco, California, USA  
- **Founded:** 2021  
- **Industry:** Fintech / Payments / Crypto / AI Chatbots  
- **Stage:** Series B (hyper-growth)  
- **Employees:** 51–200  
- **Funding Raised:** Over US $100 million  
- **Investors:** QED Investors, Monashees, Castle Island Ventures, General Catalyst  
- **Mission:** Build the financial ecosystem for Latin immigrants in the U.S.  
- **Core Product:** AI-powered chatbot on WhatsApp for cross-border remittances.  
- **Core Values:** Ownership, bias for action, radical transparency, customer obsession.  

---

## 🧬 Meaning of the Name “Félix”

From Latin *felix*, meaning “happy” or “prosperous.”  
The name aligns with the company’s goal of **empowering prosperity and trust** among immigrant communities.  

---

## 💰 Funding Journey and Series Stages

| Stage | Goal | Investment | Focus |
|-------|------|-------------|-------|
| Seed | Validate MVP | US $1–5M | Product-market fit |
| Series A | Scale early traction | US $5–25M | Growth & team building |
| **Series B** | Global expansion | US $25–100M+ | Automation, compliance, infrastructure |
| Series C+ | Consolidation & IPO prep | US $100M+ | Global operations |

Félix Pago’s Series B positions it for expansion, cost governance, and security maturity. [ref:orrick]

---

## 🏦 Major Investors and Portfolios

- **QED Investors:** Fintech-focused VC (Nubank, Remitly, Credit Karma). [ref:qed]  
- **Monashees:** Latin America tech fund (Rappi, Wildlife, Loft). [ref:monashees]  
- **Castle Island Ventures:** Crypto and blockchain infra (Anchorage, Chainalysis). [ref:castle]  
- **General Catalyst:** Global category leaders (Stripe, Airbnb, Canva). [ref:gc]

---

## 💡 Business Model & Core Value Proposition

- **Problem:** Traditional remittance rails are slow, expensive, and inconvenient.  
- **Solution:** WhatsApp chatbot + AI + blockchain (USDC via Stellar) + local cash-out partners.  
- **Compliance:** Licensed Money Transmitter (NMLS #2302775). [ref:felix]

---

## 👥 User Journey

1. User chats with Félix via WhatsApp.  
2. AI detects intent (e.g., “Send $100 to my mom”).  
3. User verification (KYC) occurs.  
4. Payment processed via Stripe (USD).  
5. USD → USDC through Circle Mint.  
6. Transfer via Stellar → Bitso → local payout (MXN, COP, etc.).  
7. User notified instantly in chat. [ref:circle] [ref:stellar]

---

## ⚙️ Technology & Infrastructure Overview

| Layer | Description |
|-------|-------------|
| **Frontend** | AI chatbot on WhatsApp. |
| **Payment Processing** | Stripe / Checkout.com for USD. |
| **Settlement Layer** | Circle USDC + Stellar blockchain. |
| **Payout Partners** | Bitso, Mastercard network. |
| **Cloud Infra** | Google Cloud Platform (Firestore, BigQuery). |
| **Cost Optimization** | DoiT International FinOps automation. [ref:doit] |

---

## 🏆 Key Achievements

- **70 % cost reduction on GCP** through DoiT collaboration. [ref:doit]  
- **Integration of Stellar + USDC** for instant liquidity. [ref:circle]  
- **Expansion across Central America** with Mastercard partnership. [ref:ffnews]  
- **Industry Recognition:** Endeavor Entrepreneurs & CrossTech Fintech Award.  

---

## 🧱 Engineering & Platform Challenges

| Area | Challenge |
|------|------------|
| Scalability | Multi-country growth, high volume, localized integrations. |
| Compliance | Regional AML/KYC regulations. |
| FinOps | Control cost while expanding. |
| Security | Strong IAM, Vault, audit readiness. |
| Automation | Infrastructure as Code, GitOps, policy enforcement. |

Being Series B means **pressure to grow without overspending**, while building automation and compliance maturity.  

---

## 🚀 Opportunities for Engineering and Platform Teams

- Modular architecture for fast corridor expansion.  
- FinOps automation dashboards (GCP + DoiT).  
- Unified observability (metrics, traces, costs).  
- Security as code (Vault sync, IAM rotation).  
- Compliance automation (audits, retention, alerts).  

---

## 🧠 Strategic Decisions & Rationale

### 💬 Why WhatsApp?
- 90 %+ adoption in LatAm; most accessible UX. [ref:qed]  
- Familiarity reduces onboarding friction.  
- Enables AI-based support in natural language.  

### 🪙 Why USDC, not Tether?
- Fully audited, U.S.-regulated stablecoin from Circle. [ref:circle]  
- Seamless fiat ↔ crypto integration via Circle Mint.  
- Bank-grade transparency and partner trust.  

### 🌐 Why Stellar?
- Purpose-built for remittances (fast, cheap, stable). [ref:stellar]  
- Integration with USDC and anchors like Bitso.  
- Transaction cost ≈ fractions of a cent.  

### 🤝 Why Focus on Latin Immigrants?
- Massive underserved market (US $150B+ remittances yearly). [ref:qed]  
- Emotional and cultural connection (WhatsApp + transparency).  
- Mission-driven approach: inclusion through simplicity.  

### ⚙️ Why Crypto Rails?
- 24/7 liquidity and instant settlement.  
- Lower operating cost vs banking intermediaries.  
- Composable rails for expansion. [ref:circle]

### 🔒 Why Compliance Focus?
- U.S. licensing (NMLS #2302775) ensures regulatory moat. [ref:felix]  
- Builds trust with banks, investors, and users.  

### 🚀 Why AI Chatbot?
- Scalable support and onboarding automation.  
- Contextual, language-adaptive interactions. [ref:qed]  

### 💡 Why Build Now?
- Remittance market booming, tech stack mature.  
- AI, WhatsApp APIs, and stablecoins now production-ready.  
- Investor alignment across fintech × crypto × LatAm. [ref:qed]  

---

## 🏁 Competitive Landscape

Félix Pago operates in one of the world’s most competitive fintech verticals — cross-border remittances — where speed, cost efficiency, and user trust define success.  
Below is an overview of its main competitors and how Félix differentiates itself within this ecosystem.

---

### 🏦 Traditional Remittance Providers

| Company | Overview | Notes |
|----------|-----------|-------|
| **Western Union** | Global remittance giant with physical agent network across Latin America. | High fees (up to 10 %), slow settlement times; heavy legacy infrastructure. |
| **MoneyGram** | Similar to Western Union, but with growing digital adoption. | Recently experimented with blockchain pilots via Stellar. |

---

### 💻 Digital-First Fintech Competitors

| Company | Overview | Notes |
|----------|-----------|-------|
| **Remitly** | U.S.-based digital remittance platform focused on migrant workers. | Strong presence in U.S.–LatAm corridors; direct competitor in mission and audience. |
| **Wise (TransferWise)** | Borderless transfer platform offering low-fee global bank transfers. | Focused on multi-currency accounts and transparency, not chat UX. |
| **WorldRemit / Zepz** | Operates in 130+ countries, offering app-based transfers. | Competes on reach but lacks conversational experience. |

---

### 🪙 Crypto & Blockchain-Based Players

| Company | Overview | Notes |
|----------|-----------|-------|
| **Bitso** | Mexican crypto exchange and remittance rail partner for US–Mexico corridor. | Sometimes partner, sometimes competitor; also uses Stellar and USDC. |
| **Revolut** | Offers global crypto and fiat remittances through app wallets. | Competes indirectly in tech-savvy immigrant segment. |
| **Circle / USDC ecosystem** | Provides the same stablecoin infrastructure Félix uses. | Partner at the infrastructure layer, but competitors may use same rails. |

---

### 🌎 Latin American Fintech Ecosystem

| Company | Overview | Notes |
|----------|-----------|-------|
| **Pomelo** | Infrastructure-as-a-service for cards and payments in LatAm. | Partner potential rather than direct competition. |
| **Belvo** | Open finance API provider for LatAm fintechs. | Complementary technology; enables integrations for financial data. |
| **Mercado Pago** | Digital wallet and payments leader in Latin America. | Indirect competitor; offers peer-to-peer and cross-border payments at scale. |

---

### ⚖️ Félix Pago’s Differentiation

1. **Chat-First Experience** – The only remittance platform using **WhatsApp as the primary interface**, eliminating the need for separate apps.  
2. **Stablecoin Settlement** – Uses **USDC on Stellar**, providing real-time liquidity and transparency.  
3. **Cultural Proximity** – Deep understanding of **Latin American migrant behavior**, communication patterns, and trust barriers.  
4. **AI-Powered Operations** – Combines automation, natural language, and compliance workflows in one user flow.  
5. **FinOps Efficiency** – Proven ability to scale cloud infrastructure with cost efficiency (70 % reduction via DoiT partnership).  

---

## 🧩 Summary Statement

Félix Pago is a **hyper-growth Series B fintech** merging **AI, chat UX, and blockchain** to simplify cross-border remittances for Latin American immigrants.  
Its engineering culture sits at the intersection of **FinOps, automation, and security**, balancing speed, compliance, and innovation for sustainable scaling.

---

## 🔗 References

See [REFERENCES.md](./REFERENCES.md) for the full list of sources and case studies.
