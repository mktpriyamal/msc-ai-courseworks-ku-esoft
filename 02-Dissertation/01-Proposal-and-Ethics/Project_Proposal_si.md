---
title: "A Multi-Agent AI System for Omnichannel E-Commerce: Automating Social Media, Email and WhatsApp Campaigns with Customer Matching, Behaviour-Based Recommendations and Contextual Bandits"
subtitle: "Individual Project Definition and Research Proposal (සරල සිංහල පරිවර්තනය)"
author: "Thisara Priyamal"
date: "December 2026"
---

# Title Page (මුල් පිටුව)

| | |
|---|---|
| **Project title** | A Multi-Agent AI System for Omnichannel E-Commerce: Automating Social Media, Email and WhatsApp Campaigns with Customer Matching, Behaviour-Based Recommendations and Contextual Bandits |
| **Student** | Thisara Priyamal |
| **Student ID** | *[insert]* |
| **Programme** | MSc in Artificial Intelligence, Kingston University (ESOFT Metro Campus) |
| **Module** | Individual Project: Project Definition and Research Proposal |
| **Supervisor** | Dr. Lochandaka Ranathunga |
| **Submission date** | *[insert]* |
| **Word count** | *[අවසන් සංස්කරණයෙන් පසු ඇතුළත් කරන්න; ඉලක්කය වචන 3,000–4,000, title page, contents සහ references හැර]* |

---

# Abstract (සාරාංශය)

ශ්‍රී ලංකාවේ කුඩා හා මධ්‍ය පරිමාණ වෙළෙන්දන් (SMEs) බොහෝ විට තමන්ගේම වෙබ් අඩවි හරහා නොව, Facebook, WhatsApp සහ Email හරහා භාණ්ඩ අලෙවි කරයි. Campaign posts දැමීම, "price?" වැනි comments වලට reply කිරීම, WhatsApp වෙත customer ලා යොමු කිරීම සහ follow-up emails යැවීම වැනි සියලුම දේ දැනට සිදු කරන්නේ අතින් (manually) ය. මේ නිසා ගැනුම්කරුවන් (leads) මගහැරෙන අතර, customer කෙනෙක් එක් channel එකකින් තවත් channel එකකට මාරු වන විට ඔවුන්ගේ පෙර තොරතුරු (customer context) නැති වී යයි. එමෙන්ම ලාභ ආන්තිකය (profit margin) ගැන නොසිතා හෝ නිසි දත්තයක් නොමැතිව discounts ලබා දීම සිදුවේ. දැනට පවතින AI tools (content generators, simple chatbots, offer engines) වැඩ කරන්නේ වෙන වෙනම නිසා ඒවා අතර customer ගේ තොරතුරු හුවමාරු වන්නේ නැත. එමෙන්ම සාමාන්‍ය LLM chatbots භාවිතයේදී වැරදි මිල ගණන් පැවසීම හෝ ව්‍යාපාරික නීති කඩවන offers දීම වැනි අවදානම් ද ඇති වේ.

මෙම project එක මගින් Facebook, WhatsApp සහ Email හරහා සිදුවන සම්පූර්ණ social-commerce ක්‍රියාවලිය automate කරන **Multi-Agent AI System** එකක් නිර්මාණය කර, ක්‍රියාත්මක කර, එහි සාර්ථකත්වය පරීක්ෂා කරනු ලැබේ. මෙහි එකිනෙකා සමඟ සම්බන්ධ වී වැඩ කරන AI agents 5 දෙනෙකු සිටී:

1. **Campaign Agent:** Stock එක අනුව (stock-aware) campaign posts හදන අතර, customer ව track කළ හැකි reference tokens ද ඊට ඇතුළත් කරයි.
2. **Lead and Identity Agent:** Customer ගේ මිලදී ගැනීමේ අදහස (purchase intent) හඳුනාගෙන, deterministic tokens සහ Fellegi–Sunter probabilistic method එක භාවිතයෙන් විවිධ channels හරහා එන එකම customer ව නිවැරදිව හඳුනා ගනී.
3. **Recommendation Agent:** PostgreSQL/pgvector හි vector search භාවිතා කර, මීට පෙර සමාන දේවල් මිලදී ගත් customers ලා සොයා ඒ අනුව භාණ්ඩ නිර්දේශ කරයි.
4. **Offer Agent:** Contextual bandit (LinUCB හෝ Thompson Sampling) ක්‍රමය භාවිතයෙන් එක් එක් customer ට ගැලපෙන හොඳම discount/offer එක තෝරා ගනී.
5. **Guardrail Agent:** Profit margin, stock හෝ සත්‍ය තොරතුරු (factual constraints) උල්ලංඝනය කරන ඕනෑම පණිවිඩයක් customer වෙත යැවීමට පෙර නවත්වයි.

මෙම පද්ධතිය මුලින්ම public datasets ඇසුරෙන් සෑදූ buyer simulator එකක් තුළ පරීක්ෂා කර, පසුව සැබෑ e-commerce වෙබ් අඩවියක (live site) පරීක්ෂා කරනු ලැබේ. එහිදී matching F1, NDCG@k, cumulative regret, conversion rate සහ margin-violation rate යන මිනුම් භාවිතයෙන් rule-based chatbot එකක් සහ සාමාන්‍ය LLM chatbot එකක් සමඟ සංසන්දනය කරනු ඇත.

---

# 1. Introduction and Background (හැඳින්වීම සහ පසුබිම)

## 1.1 Motivation and context (පෙළඹවීම සහ පසුබිම)

Social media සහ messaging apps හරහා සෘජුවම භාණ්ඩ විකිණීම (Social commerce), ශ්‍රී ලංකාවේ කුඩා හා මධ්‍ය පරිමාණ ව්‍යාපාර (MSMEs) අතර ප්‍රධානතම online වෙළඳ ක්‍රමයයි. DataReportal (2026) අනුව 2026 ඔක්තෝබර් වන විට ශ්‍රී ලංකාවේ social media ගිණුම් මිලියන 9.93 ක් (ජනගහනයෙන් 42.5% ක්) පවතී. 2022 දී MSME හිමිකරුවන් 1,026 දෙනෙකු යොදාගෙන කළ සමීක්ෂණයකින් හෙළි වූයේ ඔවුන්ගෙන් 83% කට COVID-19 කාලයේදී ව්‍යාපාර කරගෙන යාමට Facebook උදව් වූ බවත්, customers ලා සහ suppliers ලා සමඟ සම්බන්ධ වීමට WhatsApp බහුලව භාවිතා කළ බවත්ය (DAI, 2022). ලෝක බැංකු වාර්තාවකට (World Bank, 2021) අනුව මෙම ව්‍යාපාරවලින් බහුතරයක් තරුණ සහ කාන්තා ව්‍යවසායකයින් විසින් මෙහෙයවනු ලබන අතර, social media අවහිර වීම් නිසා ඔවුන්ගේ විකුණුම් 40% කින් පමණ අඩු වී ඇත. එමෙන්ම ශ්‍රී ලංකාවේ online ගැනුම්කරුවන්ගෙන් 52% ක් තවමත් කැමති Cash on Delivery (COD) ක්‍රමයට ගෙවීමටයි (Daily Mirror, 2025).

මේ නිසා සාමාන්‍ය ගනුදෙනුවක් සිදුවන්නේ මේ ආකාරයටයි: *Facebook post → comment ("price?") → WhatsApp වෙත යාම → මිල ගණන් කතා කිරීම → Cash-on-delivery order*. මෙහි සෑම පියවරක්ම අතින් සිදු කරයි.

## 1.2 Research problem (පර්යේෂණ ගැටලුව)

මෙම අතින් සිදු කරන ක්‍රියාවලිය නිසා ප්‍රධාන ගැටලු 5 ක් ඇති වේ:

1. **Lost and delayed leads:** මිල හෝ stock ගැන අසන comments වලට reply කිරීම ප්‍රමාද වීම හෝ මගහැරීම.
2. **Broken customer journeys:** Facebook හි comment කළ customer කෙනෙක් පසුව WhatsApp හෝ Email හරහා සම්බන්ධ වූ විට, ඒ එකම පුද්ගලයා බව හඳුනාගැනීමට නොහැකි වීම නිසා පෙර කතා කළ තොරතුරු නැති වී යාම.
3. **Disconnected tools:** Post හදන tools, email tools සහ chatbots අතර customer ගේ profile එක share නොවීම.
4. **No learning:** කුමන customer ට කුමන discount එක දුන් විටද මිලදී ගන්නේ යන්න දත්ත මත ඉගෙන නොගෙන, නිකන්ම පුරුද්දට discounts දීම.
5. **Risky automation:** LLM chatbots මගින් වැරදි මිල ගණන් කීම (hallucinate), stock නැති භාණ්ඩ විකිණීමට යාම හෝ අධික discounts දීම. *Moffatt v. Air Canada* (2024) නඩුවේදී chatbot එකක් දුන් වැරදි තොරතුරකට අදාළ සමාගම වගකිව යුතු බව අධිකරණය තීරණය කළේය.

මීට පෙර පර්යේෂණවලදී LLM content generation, recommendation, record linkage සහ bandits වෙන වෙනම අධ්‍යයනය කර ඇතත්, **ශ්‍රී ලංකාව වැනි social-commerce වෙළඳපොළක් සඳහා ව්‍යාපාරික නීති (business constraints) රකිමින් මේ සියල්ල එකට සම්බන්ධ කරන integrated system එකක් මෙතෙක් නිර්මාණය වී නොමැත** (Section 3.7).

## 1.3 Stakeholders and benefits (පාර්ශවකරුවන් සහ ප්‍රතිලාභ)

| Stakeholder | ප්‍රතිලාභය (Benefit) |
|---|---|
| MSME වෙළෙන්දන් සහ හිමිකරුවන් | අතින් කරන වැඩ අඩු වීම, ඉක්මන් replies, වැඩි conversion rate, සහ profit margin එක ආරක්ෂා වීම |
| Sales සහ customer-service කාර්ය මණ්ඩලය | Customer ගේ සම්පූර්ණ ඉතිහාසය සහ සූදානම් කළ පිළිතුරු (drafts) එකම තැනකින් ලැබීම |
| Customers (පාරිභෝගිකයින්) | වේගවත් හා නිවැරදි පිළිතුරු, තමන්ට ගැලපෙන recommendations, channels මාරු වන විට එකම දේ නැවත කීමට සිදු නොවීම |
| Researchers (පර්යේෂකයින්) | Multi-agent commerce systems සඳහා නැවත භාවිතා කළ හැකි architecture එකක් සහ evaluation framework එකක් ලැබීම |
| නියාමකයින් සහ සමාජය | PDPA නීතිවලට අනුකූලව සහ ආරක්ෂිතව AI භාවිතා කරන ආකාරය පිළිබඳ ප්‍රායෝගික උදාහරණයක් |

## 1.4 Research questions (පර්යේෂණ ප්‍රශ්න)

- **RQ1:** Hybrid deterministic සහ probabilistic matcher එකකට Facebook, WhatsApp සහ Email හරහා එන customers ලාව කොතරම් නිවැරදිව සහ ඉක්මනින් හඳුනාගෙන සම්බන්ධ කළ හැකිද?
- **RQ2:** පෙර ගැනුම්කරුවන්ගේ හැසිරීම් සමානතාවය (similarity-based) මත දෙන recommendations, සාමාන්‍ය popularity සහ item-based ක්‍රමවලට වඩා හොඳද?
- **RQ3:** Margin constraints යටතේ, fixed-discount ක්‍රමයකට වඩා contextual bandit එකකට cumulative regret අඩු කර conversion සහ profit වැඩි කළ හැකිද?
- **RQ4:** Business-rule guardrails මගින් margin, stock සහ factual වැරදි කොතරම් දුරට නවත්වයිද? ඒ සඳහා false blocks සහ latency වලින් කොපමණ බලපෑමක් වේද?
- **RQ5:** මෙම integrated multi-agent system එක, rule-based සහ plain-LLM chatbots වලට වඩා conversion සහ margin අතින් ඉදිරියෙන් සිටීද?

---

# 2. Aims and Objectives (අරමුණු සහ පරමාර්ථ)

**Aim (ප්‍රධාන අරමුණ):** Omnichannel social-commerce campaigns සහ chats automate කරන, channels හරහා එකම customer identity එකක් පවත්වා ගන්නා, සහ profit margin හා stock සීමාවන් කඩ නොකර conversion වැඩි කරන offers ඉගෙන ගන්නා constraint-aware multi-agent AI system එකක් සැලසුම් කිරීම, ගොඩනැගීම සහ ඇගයීම.

| # | Objective (SMART) | සාර්ථකත්වය මනින ආකාරය | අවසන් දිනය | Deliverable |
|---|---|---|---|---|
| O1 | LLM multi-agent systems, record linkage, conversational recommendation, contextual bandits සහ guardrails ගැන literature review එකක් කිරීම | අවම වශයෙන් peer-reviewed sources 40 ක් වත් review කර gap analysis එක අවසන් කිරීම | 3 Jan 2027 | Literature review chapter |
| O2 | Online Retail II, Starbucks offer dataset සහ X5 RetailHero භාවිතයෙන් data pipeline එක සහ buyer simulator එක සෑදීම | Simulated offer-completion rates සැබෑ අගයන්ගෙන් ±5% ඇතුළත තිබීම | 24 Jan 2027 | Cleaned datasets, simulator module, data report |
| O3 | Campaign Agent සහ Lead & Identity Agent නිර්මාණය කිරීම | Local comment set එකක Intent macro-F1 ≥ 0.80; synthetic cross-channel set එකක identity-matching F1 ≥ 0.90 | 7 Feb 2027 | Agents 1–2 සහ evaluation report |
| O4 | Recommendation Agent (pgvector) සහ Offer Agent (LinUCB / Thompson Sampling) නිර්මාණය කිරීම | Popularity baseline එකට වඩා ඉහළ NDCG@10; fixed-discount සහ ε-greedy වලට වඩා අඩු cumulative regret | 7 Mar 2027 | Agents 3–4, regret සහ accuracy results |
| O5 | Guardrail Agent නිර්මාණය කර සම්පූර්ණ LangGraph pipeline එක integrate කිරීම | Red-team test cases ≥ 200 කදී margin හෝ stock violations 0 ක් වීම; false-block rate ≤ 5%; median latency < 2 s | 21 Mar 2027 | Agent 5, integrated system |
| O6 | Simulation එකේදී සහ live site එකක baselines දෙකක් සමඟ system එක compare කර evaluate කිරීම | Statistical test (p < 0.05) මගින් conversion, profit සහ violations සංසන්දනය; අවම වශයෙන් සති 2 ක live pilot එකක් | 11 Apr 2027 | Evaluation chapter |
| O7 | Dissertation එක සහ source code එක සම්පූර්ණ කර submit කිරීම | Reproducible repository එකක් සමඟ submission එක භාරදීම | 30 Apr 2027 | Dissertation, code, demo |

**Enabling deliverables:** Synthetic Sri Lankan cross-channel identity dataset එකක්, labelled local purchase-intent dataset එකක්, red-team guardrail test set එකක්, සහ mock channel adapters.

---

# 3. Literature Review (සාහිත්‍ය විමර්ශනය)

## 3.1 Omnichannel retailing and social commerce
Verhoef, Kannan සහ Inman (2015) පවසන පරිදි omnichannel retailing යනු customer අත්දැකීම උපරිම වන ලෙස සියලු channels එකට කළමනාකරණය කිරීමයි. Neslin (2022) මෙය *omnichannel continuum* එකක් ලෙස හඳුන්වයි. නමුත් බොහෝ පර්යේෂණ අවධානය යොමු කරන්නේ තමන්ගේම website සහ physical stores ඇති සමාගම් ගැනය. ශ්‍රී ලංකාවේ තත්ත්වය වෙනස් වන්නේ Facebook සහ WhatsApp වැනි third-party platforms මත ව්‍යාපාර රඳා පවතින නිසාත්, ඒවා අතර customer IDs share නොවන නිසාත්ය.

## 3.2 LLM-based multi-agent systems
ReAct (Yao *et al.*, 2023) වැනි ක්‍රම මගින් LLM agents ලට reasoning සහ tool use එකට කිරීමට ඉඩ සලසයි. CRMAgent (Quan, Li and Chen, 2025) e-commerce CRM messages හැදීමට agents 4 දෙනෙකු භාවිතා කළත්, එය customer ලා හඳුනා ගැනීම හෝ offers තේරීම සිදු නොකරයි. මෙම project එකේදී pure LLM pipelines වෙනුවට LLM agents සමඟ deterministic tools (record linkage, vector search, bandit, rule checks) ඒකාබද්ධ කරයි.

## 3.3 Purchase-intent detection and identity resolution
Purchase intent යනු sentiment වලට වඩා වෙනස් දෙයකි; මිල ගැන පැමිණිලි කිරීම පවා මිලදී ගැනීමේ අදහසක් විය හැක (Sharma and Shafiq, 2022). "Singlish" (සිංහල–ඉංග්‍රීසි මිශ්‍ර) comments සඳහා datasets අඩු බැවින් අපි දේශීය dataset එකක් සාදමු. Customers ලා channels හරහා සම්බන්ධ කිරීම (record linkage) සඳහා Fellegi සහ Sunter (1969) ගේ probabilistic ක්‍රමය (Splink library හරහා) සහ campaign reference tokens භාවිතා කෙරේ.

## 3.4 Embeddings and conversational recommendation
Sentence-BERT (Reimers and Gurevych, 2019) සහ pgvector මගින් database එක ඇතුළතම ඉක්මනින් similarity search කළ හැක. InteRecAgent (Huang *et al.*, 2023) සහ RecMind (Wang *et al.*, 2023) LLM එක controller එකක් ලෙස භාවිතා කර recommenders ක්‍රියාත්මක කරයි. නමුත් ඒවා stock හෝ margin check කරන්නේ නැත.

## 3.5 Contextual bandits for offer optimisation
Contextual bandits (LinUCB - Li *et al.*, 2010; Thompson Sampling - Agrawal and Goyal, 2013) මගින් customer ගේ context එක අනුව හොඳම offer එක තෝරාගෙන, එහි ප්‍රතිඵලයෙන් ඉගෙන ගනී. Zhang *et al.* (2024) ASOS හි personalized discounts සඳහා Thompson Sampling භාවිතා කර සාර්ථක ප්‍රතිඵල ලබාගෙන ඇත. මෙම project එකේදී margin floor එකට පහළ offers guardrail එක මගින් කලින්ම ඉවත් කර (masking), profit-weighted rewards භාවිතා කරයි.

## 3.6 Guardrails and hallucination
LLMs වල hallucinations ඇතිවීම සාමාන්‍ය දෙයකි (Huang *et al.*, 2023). NeMo Guardrails (Rebedea *et al.*, 2023) වැනි tools බොහෝ විට safety සහ toxicity පමණක් පරීක්ෂා කරයි. *Moffatt v. Air Canada* (2024) නඩුවෙන් පෙනෙන පරිදි ව්‍යාපාරික නීති කඩවීම නීතිමය ගැටලුවකි. එබැවින් මෙහිදී price, stock සහ margin යන කරුණු deterministic rules මගින් තදින්ම පරීක්ෂා කෙරේ.

## 3.7 Synthesis and research gap
ඉහත සියලු අංග වෙන වෙනම දියුණු වී ඇතත්, **channels හරහා customers ලා සම්බන්ධ කරමින්, business constraints රකිමින්, offers ඉගෙන ගන්නා integrated multi-agent system එකක්** තවමත් නොමැත.

---

# 4. Technologies and Resources (තාක්ෂණයන් සහ සම්පත්)

## 4.1 Technologies and justification

| Layer | තෝරාගත් Technology | හේතුව (Reason) | සලකා බැලූ විකල්ප (Alternatives) |
|---|---|---|---|
| Agent orchestration | **LangGraph** (Python) | Message එක යැවීමට පෙර guardrail එක අනිවාර්යයෙන්ම run වන බව state graph එකෙන් සහතික කළ හැක | AutoGen, CrewAI |
| LLM | Generation සඳහා Hosted API (Claude/GPT); Intent classification සඳහා කුඩා local model එකක් | සිංහල/Singlish generation සඳහා API models ශක්තිමත් වීම සහ local model මගින් cost/latency අඩු වීම | Fully local LLM |
| Intent classifier | Fine-tuned multilingual transformer (XLM-R / MiniLM) | Code-mixed (Singlish) text හොඳින් හඳුනාගනී | Zero-shot LLM classification |
| Identity resolution | Custom Fellegi–Sunter + **Splink** | තේරුම් ගැනීමට පහසු සහ label නොමැතිව train කළ හැකි වීම | Ditto / LLM matcher |
| Database & vectors | **PostgreSQL + pgvector** (HNSW index) | සාමාන්‍ය data සහ vector embeddings එකම database එකේ තබා ගැනීමට හැකි වීම | Pinecone, Milvus |
| Embeddings | sentence-transformers (multilingual) | වේගවත් සහ ලාභදායී cosine-similarity embeddings | LLM API embeddings |
| Bandit | Custom NumPy LinUCB / Thompson Sampling; Open Bandit Pipeline | Action masking සහ reward design සම්පූර්ණයෙන්ම පාලනය කළ හැකි වීම | Vowpal Wabbit |
| Channels | Meta Graph API, WhatsApp Business Cloud API, SMTP | නිල (Official) APIs පමණක් භාවිතා කිරීම | Unofficial WhatsApp libraries |
| Backend & UI | FastAPI; Streamlit admin dashboard | සරල සහ Python-native වීම | Django, React |

## 4.2 Data sources
- **UCI Online Retail II** (transactions ~1.07M): Recommendation සහ stock velocity සඳහා.
- **Starbucks Rewards offer dataset:** Offer-response model එක calibrate කිරීමට.
- **X5 RetailHero** සහ **Hillstrom:** Channel-effect calibration සඳහා.
- **Open Bandit Dataset:** Real logged data මත bandit එක off-policy validate කිරීමට.
- **Bitext dataset** + **500–1,000 locally labelled Singlish comments:** Intent classification සඳහා.
- **Febrl** සහ **Synthetic Sri Lankan cross-channel identity dataset:** Identity matching සඳහා.
- **Live e-commerce site:** අවසාන validation එක සඳහා.

## 4.3 Other resources
16 GB RAM laptop එකක්, Cloud GPU credits (අවශ්‍ය නම්), USD 50–100 ක LLM API budget එකක්, Meta developer account එකක්, WhatsApp Business test number එකක්, සහ live site access.

---

# 5. Method and Workplan (ක්‍රමවේදය සහ වැඩ සැලැස්ම)

## 5.1 Research method
මෙය **Design Science Research** ක්‍රමයට අනුව සති 2 ක agile iterations වලින් සිදු කෙරේ. Agents ලා 1 සිට 5 දක්වා පිළිවෙලින් ගොඩනගනු ලැබේ.

```mermaid
flowchart LR
    A[Campaign Agent<br/>stock-aware posts + tokens] --> B[Lead & Identity Agent<br/>intent + FS matching]
    B --> C[Recommendation Agent<br/>pgvector kNN]
    C --> D[Offer Agent<br/>LinUCB / Thompson Sampling + LLM reply]
    D --> E[Guardrail Agent<br/>margin · stock · facts]
    E -->|pass| F((Customer<br/>FB / WhatsApp / Email))
    E -->|fail| D
    F -->|purchase / no purchase| D
```

*Figure 1: Proposed multi-agent pipeline.*

**Evaluation design:**
1. **Component evaluation:** එක් එක් agent වෙන වෙනම මැනීම (macro-F1, F1, Hit@k, NDCG@k, cumulative regret, violation rate, latency).
2. **Simulation study:** Buyer simulator එක තුළ **(B1) rule-based chatbot (fixed discount)** සහ **(B2) plain LLM chatbot** සමඟ 10 random seeds යටතේ සංසන්දනය කිරීම (Wilcoxon signed-rank tests).
3. **Live validation:** Partner site එකේ අවම වශයෙන් සති 2 ක pilot test එකක්.

## 5.2 Work plan

```mermaid
gantt
    title Project schedule (Dec 2026 – Apr 2027)
    dateFormat  YYYY-MM-DD
    axisFormat  %d %b
    section Research
    Literature review & requirements      :p1, 2026-12-07, 2027-01-03
    Ethics approval & data access         :p1b, 2026-12-07, 2026-12-31
    section Data
    Data pipeline & buyer simulator       :p2, 2026-12-21, 2027-01-24
    section Development
    Agents 1-2 (Campaign, Lead/Identity)  :p3, 2027-01-04, 2027-02-07
    Agents 3-4 (Recommender, Bandit)      :p4, 2027-01-25, 2027-03-07
    Agent 5 & integration                 :p5, 2027-02-22, 2027-03-21
    section Evaluation
    Simulation experiments                :p6, 2027-03-08, 2027-04-04
    Live validation pilot                 :p7, 2027-03-22, 2027-04-11
    section Write-up
    Dissertation writing                  :p8, 2027-03-01, 2027-04-25
    Submission                            :milestone, m7, 2027-04-30, 0d
```

*Figure 2: Gantt chart.*

| Milestone | Date | Deliverable |
|---|---|---|
| M1 | 3 Jan 2027 | Literature review chapter; ethics approval submitted |
| M2 | 24 Jan 2027 | Datasets prepared; simulator calibrated |
| M3 | 7 Feb 2027 | Agents 1–2 with evaluation results |
| M4 | 7 Mar 2027 | Agents 3–4 with regret and accuracy results |
| M5 | 21 Mar 2027 | Integrated pipeline with guardrails |
| M6 | 11 Apr 2027 | Simulation and live evaluation complete |
| M7 | 30 Apr 2027 | Dissertation and code submitted |

## 5.3 Risk analysis and contingencies

| Risk | Likelihood | Impact | විසඳුම / Contingency |
|---|---|---|---|
| Meta / WhatsApp API approval ප්‍රමාද වීම | High | Medium | 1 වන සතියේම apply කිරීම; mock adapters භාවිතය; email-only pilot එකක් කිරීම |
| Live data / traffic මදි වීම | Medium | Medium | Simulator එක ප්‍රධාන evaluation එක ලෙස භාවිතා කිරීම |
| Singlish මත intent accuracy අඩු වීම | Medium | Medium | LLM-assisted labelling සහ LLM zero-shot classifier වෙත මාරු වීම |
| LLM API cost / latency | Medium | Low | Response caching සහ කුඩා local models භාවිතය |
| Scope එක විශාල වැඩි වීම | Medium | High | 1 → 5 පිළිවෙලට සෑදීම; අත්‍යවශ්‍ය නොවන දේ (Ditto, conservative bandits) පසුවට තැබීම |
| Simulator bias | Medium | High | Datasets කිහිපයකින් calibrate කිරීම සහ Open Bandit Dataset මත පරීක්ෂා කිරීම |
| Privacy breach | Low | High | Pseudonymisation, encryption සහ access control |
| අසනීප / කාලය මදි වීම | Low | Medium | Writing phase එකේ සති 2 ක buffer එකක් තබා ගැනීම |

---

# 6. Ethical, Legal, Data Protection and Safety Considerations

- **Ethics approval:** Live pilot එකේදී සැබෑ customer data භාවිතා වන බැවින්, ඊට පෙර විශ්වවිද්‍යාලයේ ethics committee එකෙන් අනුමැතිය ලබා ගැනේ. Simulation එකට ගන්නේ public හෝ synthetic data පමණි.
- **Data protection (Sri Lanka PDPA):** 2027 ජනවාරි 1 සිට බලාත්මක වන Personal Data Protection Act (PDPA) නීතිවලට අනුකූලව, marketing messages සඳහා customer ගේ කැමැත්ත (consent) සහ opt-out පහසුකම ලබා දේ. සියලුම research data pseudonymise කර encrypt කර තබා, project එක අවසානයේ මකා දමනු ලැබේ.
- **Platform terms:** නිල Meta සහ WhatsApp APIs පමණක් භාවිතා කරන අතර, WhatsApp messages යවන්නේ opt-in වූ users ලට පමණි.
- **AI safety and consumer protection:** Guardrail Agent මගින් වැරදි මිල ගණන් සහ out-of-stock offers නවත්වයි. Customer ට තමන් කතා කරන්නේ automated assistant කෙනෙකු සමඟ බව දන්වන අතර, ඕනෑම වේලාවක මිනිසෙකු (human) ඉල්ලා සිටිය හැක. Bandit එකේදී gender, religion හෝ ethnicity වැනි sensitive attributes භාවිතා නොකරයි.
- **Safety and professional conduct:** BCS Code of Conduct සහ විශ්වවිද්‍යාලයේ research integrity නීති අනුගමනය කෙරේ.

---

# References
*(මුල් ඉංග්‍රීසි ලේඛනයේ ඇති සියලුම references ඒ ආකාරයෙන්ම අදාළ වේ.)*
