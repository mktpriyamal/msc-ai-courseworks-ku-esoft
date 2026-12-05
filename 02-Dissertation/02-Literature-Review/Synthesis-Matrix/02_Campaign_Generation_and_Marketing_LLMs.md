# 02: Campaign Generation with LLMs (Agent 1)

**Relevance:** Agent 1 writes Facebook posts, emails and WhatsApp broadcasts. It prioritises slow-moving stock and adds a trackable reference token to each campaign.

---

## 1. Key ideas

- LLMs can write marketing copy that performs **about as well as human copywriters** in live tests, and they do it faster and more cheaply.
- Quality improves with **retrieval of past high-performing examples** and **contrastive prompting** (showing good and bad examples).
- Generated content still needs **evaluation and review** because of brand voice, factual accuracy and compliance. This is the motivation for Agent 5.
- **Inventory-aware promotion:** the recommendation and promotion decision should account for stock levels, perishability or age, and the product's relative profit.

## 2. Core sources

### Evidence that LLM marketing copy works
| Source | Finding | Status |
|---|---|---|
| Dubé, J.-P. & Xu, ... (2026) LLM email copy field experiments with Wine Access, *Quantitative Marketing and Economics* (Jan 2026). Summary: Chicago Booth Review, *Is Email Marketing About to Be Automated?* https://www.chicagobooth.edu/review/is-email-marketing-about-be-automated | Three randomised trials, about 27,500 subscribers. LLM-written (direct and hybrid) newsletters were **about as profitable as human-written ones**. All treatment arms beat the control. | ✅ (via Booth Review; get the full paper) |
| *Using item recommendations and LLMs in marketing email titles* (Mercari, 2025). arXiv:2508.20024; RecSys 2025 GenAI-eCommerce workshop | Industrial deployment: LLM subject lines built from recommended items. The local model gave "bland" titles, so they used GPT-4o-mini with contrastive examples. | ✅ |
| MarketingFM (2025). arXiv:2506.17863 | Keyword-focused LLM ad copy beat templates: up to **+9% CTR**, +12% impressions, −0.38% CPC. Human review is still costly. | ✅ (snippet) |
| Deloitte Digital, *GenAI + human marketing operations* (consumer panel, n = 1,000). https://www.deloittedigital.com/us/en/insights/research/genai-human-marketing-operations.html | Consumers rated GenAI emails mostly on par with professional writers. Human copy produced stronger (both positive and negative) reactions. | ✅ (industry, not peer-reviewed) |

### Multi-agent message generation
| Source | Notes | Status |
|---|---|---|
| Quan, Li & Chen (2025) **CRMAgent**, arXiv:2507.08325 | ContentAgent, RetrievalAgent (finds high-performing templates), TemplateAgent, EvaluateAgent. The closest design to Agent 1. Cite it and say how yours differs (multi-channel, stock-aware, token-tracked). | ✅ |
| Vichare et al. (2026) **Pixie**, arXiv:2611.10016 | Orchestrator + specialised marketing agents. | ✅ |

### Slow-moving stock / inventory-aware promotion
| Source | Notes | Status |
|---|---|---|
| *Closing the Loop: Coordinating Inventory and Recommendation via Deep Reinforcement Learning on Multiple Timescales* (2025). arXiv:2510.04272 | Promotion happens only when relative marginal profit is positive. More profitable items get higher promotion intensity. Supports **stock-aware + margin-aware** campaign priority. | ✅ |
| *Making smart recommendations for perishable and stockout products* (RecSys 2022 MORS workshop). CEUR-WS Vol-3268, paper 2. https://ceur-ws.org/Vol-3268/paper2.pdf | Multi-stakeholder recommendation (user and retailer) with perishability and stockout constraints, using MIP allocation. | ✅ |
| Wix eCommerce skill docs, *Goal: Clear Slow-Moving Inventory*. https://dev.wix.com/docs/api-reference/business-solutions/e-commerce/skills/goal-clear-inventory | Practitioner heuristic: clearance candidate if `velocity_ratio < 0.3`, and discount depth scales with overstock. You can reuse it as a **baseline priority rule**. | ✅ (practitioner) |

## 3. How it applies to this project

**Slow-stock priority score (proposed):**

```
priority(p) = w1 · norm(inventory_age_days(p))
            + w2 · (1 − norm(sales_velocity_30d(p)))
            + w3 · norm(stock_on_hand(p))
            + w4 · norm(unit_margin(p))          # avoid promoting loss-makers
```

- Pick the top-N products and have the LLM write channel-specific variants: FB post (short, emoji, CTA "comment PRICE"), email (subject + body), WhatsApp template (must be a pre-approved marketing template, see file 09).
- **Reference token:** a short code (e.g. `#SL24A7`) or a UTM-tagged / shortened link per campaign × channel. It gives the deterministic match key for Agent 2.
- **Evaluation for Agent 1:** human rating (fluency, brand fit), factual accuracy against the product DB, and (live) CTR / comment rate per campaign.

## 4. Gaps / notes

- Prior work measures *copy quality* or *CTR* in isolation. None links generated campaigns to **downstream identity-matched conversions** across channels.
- Little work exists on **Sinhala / Tamil / code-mixed ("Singlish")** marketing generation. This is worth mentioning as a local challenge.
