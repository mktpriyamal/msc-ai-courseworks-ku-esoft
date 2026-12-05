# 08: Sri Lankan Social-Commerce Context and Regulation

**Relevance:** This file supports the problem statement (small sellers depend on Facebook and WhatsApp, leads are lost, cash on delivery is common) and the ethics/legal chapter (PDPA).

---

## 1. Digital adoption (headline numbers)

| Indicator | Value | Source | Notes |
|---|---|---|---|
| Internet users (end 2025) | **≈ 13.9 million** (+1.5M vs 2024) | Daily Mirror, reporting *Digital 2026: Sri Lanka* (DataReportal / Kepios). https://www.dailymirror.lk/front-page/40-3-per-cent-of-Sri-Lankans-still-offline-in-2025/238-331925 | Same article: 9.37M offline and a "40.3% offline" headline. The figures don't fully reconcile, so check the original report. |
| Social media user identities (Oct 2026) | **≈ 9.93 million (42.5% of population)** | DataReportal, *Digital 2027: Sri Lanka*. https://datareportal.com/reports/digital-2027-sri-lanka | The newest edition. Use it for "current" figures. |
| Facebook users (2026) | **≈ 10.9 million**; Messenger ≈ 9.7M | NapoleonCat. https://stats.napoleoncat.com/social-media-users-in-sri_lanka/2026/ | Ad-audience figures, not de-duplicated people. |
| Earlier editions | — | DataReportal *Digital 2024 / 2025 / 2026: Sri Lanka*. https://datareportal.com/reports/digital-2026-sri-lanka | Good for trend charts. |
| Social media platform share (traffic) | — | StatCounter. https://gs.statcounter.com/social-media-stats/all/sri-lanka | Referral traffic share, not usage. |

## 2. E-commerce market and payments

| Indicator | Value | Source |
|---|---|---|
| E-commerce transaction value 2024 | **> US$4.61 bn**; card payments +27% | DHL Sri Lanka guide, citing the Central Bank of Sri Lanka. https://www.dhl.com/discover/en-lk/e-commerce-advice/e-commerce-best-practice/digital-payments-sri-lanka-online-shopping (courier marketing, so check the CBSL Payments Bulletin) |
| E-commerce revenue 2025 | ≈ US$4.18 bn (ECDB); 20–25% growth; online is 5–10% of retail; electronics is the largest category | ECDB. https://ecdb.com/resources/sample-data/market/lk/all (commercial estimate) |
| Market forecasts | — | Statista Market Insights. https://www.statista.com/outlook/emo/ecommerce/sri-lanka |
| **Cash on delivery preference** | **52%** of online shoppers prefer COD (up from 48%) | *Digital Outlook Sri Lanka 2025*, Asia Pacific Institute of Digital Marketing, via Daily Mirror (May 2025). https://www.dailymirror.lk/breaking-news/Sri-Lankan-online-shoppers-stick-to-cash-on-delivery-amid-digital-payment-hesitation/108-307888 |
| COD → high return rates | COD orders have much higher returns than prepaid ones | SLIIT research repository. https://rda.sliit.lk/entities/publication/6a9e0006-94ad-4d4d-9e57-2b32163b2cbe/full |
| Marketplace view | Daraz keeps COD to build trust and nudges users toward digital payments | Ada Derana Biz. https://bizenglish.adaderana.lk/empowering-the-next-wave-of-digital-commerce-in-sri-lanka-how-daraz-is-rethinking-access-affordability-and-opportunity |

**Design implication:** COD and high return rates mean that a "purchase" reward should ideally be a **delivered/accepted** order, not just a placed order. You can mention this as a reward-delay issue for the bandit.

## 3. Social commerce and MSMEs in Sri Lanka (academic and policy)

| Source | Key finding | Status |
|---|---|---|
| World Bank-linked scoping study, *Social Media for Business: Sri Lanka* (presented 2021, data 2019–20). https://thedocs.worldbank.org/en/doc/2f814a0237cf9df413e70fd0036dda12-0310012021/related/Updated-SM-for-Business-SL-Harini.pdf | Social-media businesses are mostly **young and female-led**. Only 27% felt policy supports them. Social-media blockades cut sales by about **40%**. | ✅ |
| DAI (2022) *Sri Lanka Country Brief* (MSME digital survey, n = 1,026). https://www.dai.com/uploads/sri-lanka-country-brief.pdf | WhatsApp used to market to customers (30%) and to talk to suppliers (28%). **83%** said Facebook apps helped them adapt during COVID-19. Offline methods still matter. | ✅ |
| *Do technological, environmental and entrepreneurial factors affect social commerce adoption?* (2024). *Journal of Small Business and Enterprise Development*. doi:10.1108/JSBED-09-2023-0420 | Drivers of SME social-commerce adoption after COVID-19 (Western Province). | ✅ |
| Panditasekara & Rasaputhra (2023) SLIIT conference paper on entrepreneurial factors in social commerce (SEM). https://rda.sliit.lk/handle/123456789/4011 | Local empirical study. | ✅ |
| *Vidyodaya Journal of Management* (USJ). https://journals.sjp.ac.lk/index.php/vjm/article/view/8923/6254 | Women entrepreneurs: **Facebook for promotion, WhatsApp for personalised communication**, Instagram/YouTube for branding. | ✅ (title to confirm) |
| *Journal of Business Research and Insights* (2025): relationship marketing among small online clothing sellers. | FB, Instagram, WhatsApp and TikTok are used widely by small clothing sellers. | ✅ (snippet) |
| University of Jaffna repository item. https://rer.jfn.ac.lk/items/fd9c09d9-0759-4220-9a77-30c7d159d02d | Northern-province perspective (read it). | ⚠️ |
| ITU (2017) *Empowering SMEs through E-Commerce*. https://www.itu.int/en/ITU-D/Regional-Presence/AsiaPacific/Documents/Events/2017/Sep-SEI/Empowering%20SMEs%20through%20E-Commerce%20Nilla.pdf | Old, general background. | ✅ (low weight) |

**Story for the introduction:** Sri Lankan MSMEs, many led by women, sell mainly through **Facebook (discovery) → WhatsApp (conversation and closing)** with COD. This is exactly the cross-channel handover where context is lost, which is the problem your system solves.

## 4. Personal Data Protection Act (PDPA), No. 9 of 2022

| Item | Detail | Source |
|---|---|---|
| Act | Personal Data Protection Act, No. 9 of 2022, certified 19 Mar 2022. The **first comprehensive privacy law in South Asia**. | Act text: https://documents.gov.lk/view/acts/2022/3/09-2022_E.pdf ; WilmerHale summary: https://www.wilmerhale.com/en/insights/blogs/WilmerHale-Privacy-and-Cybersecurity-Law/20220330-sri-lanka-becomes-the-first-south-asian-country-to-pass-comprehensive-privacy-legislation |
| Amendment | **PDP (Amendment) Act, No. 22 of 2025**. It changes provisions including withdrawal of consent. | https://dpa.gov.lk/acts/22-2025_E_251104_201549.pdf |
| Regulator | Data Protection Authority of Sri Lanka | https://dpa.gov.lk |
| **Commencement** | Extraordinary Gazette **2498/16 (22 Jul 2026)**: Sections 2–3, **Part I (Processing of Personal Data)** and **Part III (Controllers & Processors)** come into force on **1 January 2027**. | Gazette: https://documents.gov.lk/view/egz/2026/7/2498-16_E.pdf ; FT.lk: https://www.ft.lk/front-page/Data-protection-compliance-regime-takes-effect-on-1-Jan-2027/44-795776 |
| Direct marketing | The Act regulates direct marketing. Consent and a clear **opt-out** are required. *The exact section and its commencement were not confirmed in this search. Read the Act (Part on direct marketing / "solicited messages") and the latest gazettes.* | DLA Piper: https://www.dlapiperdataprotection.com/?c=LK&t=law ; DataGuidance: https://www.dataguidance.com/jurisdiction/sri-lanka |

**Implications for the system design (ethics chapter):**
- Lawful basis / **consent** before adding a customer to email or WhatsApp campaigns. WhatsApp also requires its own opt-in (file 09).
- **Purpose limitation and data minimisation** for identity resolution. Probabilistic linking of a person across channels is *profiling*, so disclose it in the privacy notice.
- **Data subject rights:** access, correction, erasure, and withdrawal of consent. The unified profile must support deletion.
- Anonymise or pseudonymise data used in research. Get ethics approval from the university before the live validation.
- The Act came into force **during your project** (1 Jan 2027). Mention this as timely.
