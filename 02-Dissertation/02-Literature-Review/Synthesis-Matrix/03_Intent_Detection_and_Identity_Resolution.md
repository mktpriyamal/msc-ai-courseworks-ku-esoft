# 03: Intent Detection and Cross-Channel Identity Resolution (Agent 2)

**Relevance:** Agent 2 (a) classifies comments and messages ("price?", "available?", "just browsing") and (b) links the same person across Facebook, WhatsApp and email into one profile, using deterministic token matching with a probabilistic (Fellegi–Sunter style) fallback.

---

## Part A: Purchase-intent detection

### Key ideas
- **Purchase intent ≠ sentiment.** A positive comment may have no buying intent, and a complaint ("why so expensive?") may show strong intent.
- Fine-tuned transformers (BERT / RoBERTa / DistilBERT) clearly beat classical models. Zero/few-shot LLMs are a cheap alternative for a small labelled set.
- The labels should be **actionable**: `price_enquiry`, `availability`, `purchase_ready`, `browsing`, `complaint`, `spam`, `other`.

### Sources
| Source | Notes | Status |
|---|---|---|
| *Transformer-based Purchase Intention Mining: A Comparative Study Using a Novel Dataset* (MDPI Sciforum, Dec 2024). https://sciforum.net/index.php/paper/view/20798 | RoBERTa / ALBERT / DistilBERT outperform traditional methods on a new purchase-intention dataset. | ✅ (abstract) |
| Sharma, A. & Shafiq, M.O. (2022) *A Comprehensive Artificial Intelligence Based User Intention Assessment Model from Online Reviews and Social Media*. *Applied Artificial Intelligence*. doi:10.1080/08839514.2021.2014193 | Shows sentiment ≠ intent. Uses three binary classifiers (positive / negative / unknown intent). | ✅ |
| Gupta, V. et al. *Identifying Purchase Intent from Social Posts*. ICWSM. https://ojs.aaai.org/index.php/ICWSM/article/view/14505 | Early definition: "expressed desire to buy in future". Built its own annotated corpus. | ✅ |
| Adfluence-AI purchase-intent classifier (Hugging Face model card). https://huggingface.co/YosefA/adfluence-intent-model | Multilingual, 5 intent levels on ad comments. Trained on simulated data. Possible baseline. | ✅ (not peer-reviewed) |

### Application
- Start with **LLM zero-shot** labelling, then hand-correct about 500–1,000 local comments and fine-tune **XLM-R / multilingual MiniLM**, because comments mix Sinhala, Tamil and English.
- Report macro-F1 per intent class.

---

## Part B: Identity resolution / record linkage

### Key ideas
- **Record linkage / entity resolution / data matching** means deciding whether two records refer to the same real-world entity when there is no shared key.
- **Pipeline (Christen, 2012):** pre-processing/standardisation → **blocking/indexing** (cut candidate pairs) → field comparison (string similarity: Jaro-Winkler, Levenshtein, phone normalisation) → **classification** (match / non-match / possible) → evaluation.
- **Fellegi–Sunter (1969) model:** for a comparison vector γ over fields, compute the likelihood ratio
  `R = P(γ | M) / P(γ | U)`.
  Per field, the **m-probability** is P(agree | match) and the **u-probability** is P(agree | non-match).
  Match weight = Σ log₂(m/u) for agreeing fields + Σ log₂((1−m)/(1−u)) for disagreeing fields.
  Two thresholds give **match / clerical review / non-match**. Parameters can be estimated **unsupervised with EM**.
- **Known weakness:** it assumes the fields are conditionally independent, which is often violated (e.g. name and email are correlated).
- **Modern alternatives:** PLM-based matchers (Ditto) and **LLM matchers** (few-shot, more robust to unseen entities, and they can explain their decisions).

### Sources
| Source | Notes | Status |
|---|---|---|
| Fellegi, I.P. & Sunter, A.B. (1969) *A Theory for Record Linkage*. *JASA*, 64(328), pp. 1183–1210. doi:10.1080/01621459.1969.10501049 | **Foundational.** Cite it for the probabilistic fallback. | ⚠️ verify page numbers |
| Christen, P. (2012) *Data Matching: Concepts and Techniques for Record Linkage, Entity Resolution, and Duplicate Detection*. Springer. doi:10.1007/978-3-642-31164-2 | Standard textbook. Covers the pipeline steps, privacy and **real-time matching**. | ✅ |
| **Splink** (UK Ministry of Justice), Python library. https://moj-analytical-services.github.io/splink ; GitHub: moj-analytical-services/splink | Implements Fellegi–Sunter with EM, unsupervised, DuckDB/Spark backends, and match-weight "waterfall" explanations. **Use it directly or as a reference implementation.** Not designed for a single bag-of-words column. | ✅ |
| UK Gov Data blog (2022) *Splink: fast, accurate and scalable record linkage*. https://dataingovernment.blog.gov.uk/2022/09/23/splink-fast-accurate-and-scalable-record-linkage/ | Accessible explanation. | ✅ |
| Li, Y., Li, J., Suhara, Y., Doan, A. & Tan, W.-C. (2021) *Deep Entity Matching with Pre-Trained Language Models* (**Ditto**). PVLDB 14(1), pp. 50–60. arXiv:2004.00584 | BERT/RoBERTa sequence-pair matcher, up to +29% F1 over the previous SOTA. | ✅ |
| Peeters, R., Steiner, A. & Bizer, C. (2025) *Entity Matching using Large Language Models*. EDBT 2025. arXiv:2310.11244 | GPT-4-class LLMs match fine-tuned PLMs with zero or few examples, are more robust to unseen entities, and can generate explanations. | ✅ |
| Wikipedia, *Record linkage*. https://en.wikipedia.org/wiki/Record_linkage | Overview, Newcombe → Fellegi–Sunter history. Background only, don't cite in the thesis. | ✅ |

### Application: hybrid matcher design

```
Incoming event (FB comment / WhatsApp msg / email reply)
   │
   ├─ 1. Deterministic: contains campaign token / tracked link / known phone / known email?
   │        → exact match (confidence = 1.0)
   │
   └─ 2. Probabilistic fallback (Fellegi–Sunter):
          fields: normalised name (Jaro-Winkler), phone (E.164 exact/last-7),
                  email (exact / local-part similarity), time gap since campaign
                  interaction, product mentioned (same / different)
          blocking: same campaign window ±N days OR same phone prefix
          score → match (≥ T_high) | ask-to-confirm (T_low..T_high) | new profile
```

- The **"ask-to-confirm"** band maps to Fellegi–Sunter's clerical-review zone. In a chat it can be an agent question, e.g. "Are you the person who asked about the blue saree on Facebook?"
- **Evaluation:** build a synthetic cross-channel dataset with known ground truth (the same simulated customer appears on 2–3 channels with typos, nicknames and different phone formats). Report precision / recall / F1 and compare **token-only vs FS vs FS + LLM tie-breaker**.

### Gaps / notes
- Classic record linkage is batch and administrative (census, health). **Real-time conversational identity linking across social channels** is under-studied.
- Sri Lankan name variation (initials-first naming like "W.M.K. Perera", Sinhala/Tamil transliteration) is a domain-specific challenge, and a good thing to discuss.
