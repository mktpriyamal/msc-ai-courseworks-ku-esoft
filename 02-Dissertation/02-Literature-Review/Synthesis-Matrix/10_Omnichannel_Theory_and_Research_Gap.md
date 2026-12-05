# 10: Omnichannel Theory and Research Gap

**Relevance:** This supports the Introduction and Literature Review. It defines *omnichannel* and shows clearly what existing work does not cover.

---

## 1. Omnichannel retailing (marketing / IS literature)

| Source | Key idea | Status |
|---|---|---|
| Verhoef, P.C., Kannan, P.K. & Inman, J.J. (2015) *From Multi-Channel Retailing to Omni-Channel Retailing: Introduction to the Special Issue on Multi-Channel Retailing*. *Journal of Retailing*, 91(2), pp. 174–181. doi:10.1016/j.jretai.2015.02.005 | **The standard definition:** "the synergetic management of the numerous available channels and customer touchpoints, in such a way that the customer experience across channels and the performance over channels are optimized." Customers move seamlessly between channels along the journey. | ✅ (via citing papers; ⚠️ DOI) |
| Neslin, S.A. (2022) *The omnichannel continuum: Integrating online and offline channels along the customer journey*. *Journal of Retailing*, 98(1) | Omnichannel is a **continuum of integration intensity**, not a yes/no state. You can place your system on it (integrating social, chat and email). | ✅ (via citation) |
| Lemon, K.N. & Verhoef, P.C. (2016) *Understanding Customer Experience Throughout the Customer Journey*. *Journal of Marketing*, 80(6), pp. 69–96 | The customer-journey framework (pre-purchase, purchase, post-purchase touchpoints). | ⚠️ verify |
| Systematic review of omnichannel value creation (Springer *Electronic Markets*, 2021). doi:10.1007/s12525-021-00511-1 | Most retailers still fall short on channel integration. | ✅ |
| *Value creation through omnichannel practices for multi-actor customers* (*Journal of Electronic Commerce in Organizations / JEC*, 2022). doi:10.1108/JEC-07-2021-0100 | Omnichannel practices are poorly conceptualised. | ✅ |
| Review of channel choice in omnichannel (*Management Review Quarterly*, 2022). doi:10.1007/s11301-022-00281-w | Channel choice drivers. | ✅ |
| PMC article on omnichannel (2022). https://pmc.ncbi.nlm.nih.gov/articles/PMC9301622 | Context. | ✅ |

**Social commerce:** buying and selling directly inside social media and messaging. In Sri Lanka this is often **informal**, with no website: FB post → comment → WhatsApp → COD (file 08).

---

## 2. Gap analysis (positioning table for the literature review)

| Work | Campaign gen | Intent / lead | Cross-channel identity | Recommendation | Learned offer (bandit) | Business-rule guardrails | Multi-channel social/chat | Emerging-market context |
|---|---|---|---|---|---|---|---|---|
| CRMAgent (2025) | ✅ | – | – | – | – | partial (EvaluateAgent) | email/SMS | – |
| RAMP (Adobe, 2025) | audience | – | – | – | – | – | – | – |
| Pixie (2026) | ✅ | – | – | – | – | – | ✅ | – |
| InteRecAgent / RecMind (2023) | – | – | – | ✅ (CRS) | – | – | chat | – |
| CSales / CSI (2025) | – | ✅ (profiling) | – | ✅ | – (LLM persuasion) | – | chat | – |
| DISCO (ASOS, 2024) | – | – | – | – | ✅ (TS + IP) | budget | – | – |
| RetailSynth (2024) | – | – | – | – | ✅ (sim) | – | – | – |
| Splink / Ditto / Peeters (EM) | – | – | ✅ (batch) | – | – | – | – | – |
| NeMo Guardrails (2023) | – | – | – | – | – | safety rails | – | – |
| **This project** | ✅ stock-aware | ✅ | ✅ **real-time, token + FS** | ✅ pgvector kNN | ✅ LinUCB / TS | ✅ **margin, stock, facts** | ✅ FB + WhatsApp + email | ✅ Sri Lanka |

> Use the table as a figure in the literature review. Re-check each row after you read the full papers.

### Gap statement (draft wording)
> Existing research addresses LLM-based campaign generation (e.g. CRMAgent), conversational and agentic recommendation (e.g. InteRecAgent, CSales), and bandit-based discount allocation (e.g. DISCO) as isolated problems, and typically within a single channel. Identity resolution research (Fellegi–Sunter, Ditto, LLM matchers) focuses on batch, administrative data rather than real-time conversational linking across social and messaging channels. LLM guardrail research concentrates on safety (toxicity, jailbreaks) rather than commercial constraints such as profit margin, stock and price consistency, despite documented liability (Moffatt v. Air Canada, 2024). No prior work integrates these components into a single multi-agent pipeline evaluated on business outcomes, particularly for informal social-commerce markets such as Sri Lanka, where the Facebook-to-WhatsApp handover with cash on delivery is the dominant selling pattern.

### Candidate research questions
1. **RQ1:** How accurately can a hybrid deterministic + probabilistic (Fellegi–Sunter) matcher link customers across Facebook, WhatsApp and email in real time?
2. **RQ2:** Does similarity-based (pgvector kNN) recommendation from past buyers improve Hit@k / NDCG over popularity and item-kNN baselines?
3. **RQ3:** Does a contextual bandit (LinUCB / TS) for offer selection reduce cumulative regret and increase conversion and profit compared with a fixed-discount policy, under margin constraints?
4. **RQ4:** How much do business-rule guardrails reduce margin, stock and fact violations compared with an unguarded LLM agent, and at what latency and false-block cost?
5. **RQ5 (system):** Does the integrated multi-agent system outperform rule-based and plain-LLM chatbots on conversion and margin?
