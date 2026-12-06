> **සටහන:** මෙය `Project_Proposal.md` (English version) හි සම්පූර්ණ සිංහල පරිවර්තනයයි (References කොටස හැර අනෙකුත් සියලුම කොටස් අන්තර්ගත වේ). Submit කරන්නේ English version (`Project_Proposal.docx`) එකයි.

| | |
|---|---|
| **Project title** | A Constraint-Aware Multi-Agent AI System for Omnichannel Social Commerce: Cross-Channel Customer Matching, Delay-Aware Profit-Safe Offer Learning (SafeCOD-TS) and Deterministic Guardrails (SV-Guard) across Facebook, WhatsApp and Email |
| **Student** | Mahamada Kalapuwage Thisara Priyamal |
| **Kingston University ID** | K2703519 |
| **ESOFT ID** | E311976 |
| **Programme** | MSc in Artificial Intelligence, Kingston University London (delivered at ESOFT Metro Campus) |
| **Module** | CI7000 Individual Project: Project Definition and Research Proposal |
| **Supervisor** | Dr. Lochandaka Ranathunga |
| **Submission date** | 05 December 2026 |
| **Project period** | 07 December 2026 – 20 August 2027 (අවසන් භාරදීම: 2027 අගෝස්තු 3 වැනි සතිය) |
| **Word count** | ~3,920 words (title page, contents, diagrams සහ references හැර; ඉලක්කය වචන 3,000–4,000) |

---

# සාරාංශය (Abstract)

ශ්‍රී ලංකාවේ බොහෝ ක්ෂුද්‍ර, කුඩා හා මධ්‍ය පරිමාණ ව්‍යාපාර (MSMEs) ස්ථාවර වෙබ් අඩවි (static storefronts) වෙනුවට Facebook posts, WhatsApp chats සහ follow-up emails හරහා අතින් (manually) ගනුදෙනු කරයි. "price?" වැනි comment bursts පැමිණෙන විට විකුණුම්කරුවන්ට leads මගහැරෙන අතර, නාලිකා (channels) හරහා ගැනුම්කරුවන්ගේ පසුබිම් තොරතුරු (buyer context) නැති වේ. තවද, ඒකක ලාභය (unit margins) හෝ Cash-on-Delivery (COD) Return-to-Origin (RTO) පාඩු ගණනය නොකර සමාන වට්ටම් (flat discounts) ලබා දීම සිදු වේ. දැනට පවතින අලෙවිකරණ මෙවලම් එකිනෙකින් වෙන්ව (in silos) ක්‍රියාත්මක වන අතර, සීමා රහිත large language model (LLM) chatbots මගින් වැරදි මිල ගණන් නිර්මාණය කිරීම හෝ stock නැති භාණ්ඩ පොරොන්දු වීම වැනි අවදානම් ඇති කරයි — මෙය ශ්‍රී ලංකාවේ **2003 අංක 9 දරන පාරිභෝගික කටයුතු අධිකාරිය පනත (Consumer Affairs Authority Act No. 9 of 2003)** යටතේ නීතිමය වගකීමක් නිර්මාණය කරයි.

මෙම ව්‍යාපෘතිය මගින් Facebook, WhatsApp සහ email හරහා ගැනුම්කරුවන්ගේ අනන්‍යතා ඒකාබද්ධ කරන (unifies buyer identities), ප්‍රමාද වී ලැබෙන COD ප්‍රතිඵල යටතේ පුද්ගලීකරණය කළ offers ලබා දෙන, සහ පිටතට යවන පණිවිඩ නියත ලෙසම (deterministically) සත්‍යාපනය කරන **constraint-aware multi-agent AI system** එකක් LangGraph හි සැලසුම් කර, නිර්මාණය කර ඇගයීමට ලක් කරයි. පද්ධති ඒකාබද්ධ කිරීමට අමතරව, මෙමගින් algorithmic adaptations දෙකක් හඳුන්වා දෙයි: (1) **SafeCOD-TS** — ක්ෂණික conversion එක සහ ප්‍රමාද වන COD බෙදාහැරීම (delayed COD delivery) වෙන් කර, delay-inflated Lower Confidence Bound (LCB) safety mask එකක් භාවිතා කරන factorised, delay-aware contextual Thompson Sampling සැලසුමකි; සහ (2) **SV-Guard** — සත්‍යාපිත බහු-භාෂා template fallback එකක් සහිත structured-verification සහ bounded-repair guardrail එකකි. මෙමගින් parser මගින් උපුටා ගන්නා සියලුම වාණිජ ප්‍රකාශ (extracted commercial claims) සඳහා ශුන්‍ය උල්ලංඝනයන් (zero violations) සැලසුමෙන්ම තහවුරු කරන අතර, parser recall, false blocks සහ latency ප්‍රායෝගිකව (empirically) මනිනු ලැබේ. ඇගයීම component benchmarks, dual-variant simulators, blinded ත්‍රෛභාෂික මානව ඇගයීම් (blinded trilingual human ratings) සහ — ආචාරධර්ම අනුමැතියෙන් (ethics approval) පසු — කතුවරයාට අයත් `modo.lk` වෙබ් අඩවියේ සති දෙකක Shadow-to-Live නියමු ව්‍යාපෘතියක් (pilot) හරහා සිදු කෙරේ.

# පාරිභාෂික ශබ්ද මාලාව (Glossary of Terms)

ACID – Atomicity, Consistency, Isolation, Durability (දත්ත සමුදා ගනුදෙනු සහතික / database transaction guarantees)

CAA – Consumer Affairs Authority (පාරිභෝගික කටයුතු අධිකාරිය - ශ්‍රී ලංකාව)

COD – Cash on Delivery (භාණ්ඩ ලැබුණු පසු මුදල් ගෙවීම)

COI – Conflict of Interest (ලැදියාවන් අතර ගැටුම)

DPIA – Data Protection Impact Assessment (දත්ත ආරක්ෂණ බලපෑම් තක්සේරුව)

DSR – Design Science Research

EM – Expectation–Maximisation

HNSW – Hierarchical Navigable Small World (vector index)

IPS / DR – Inverse Propensity Scoring / Doubly Robust (off-policy estimators)

LCB – Lower Confidence Bound

LLM – Large Language Model

MAS – Multi-Agent System

MSME – Micro, Small and Medium-sized Enterprise (ක්ෂුද්‍ර, කුඩා හා මධ්‍ය පරිමාණ ව්‍යාපාර)

NDCG – Normalised Discounted Cumulative Gain

OPE – Off-Policy Evaluation

PDPA – Personal Data Protection Act No. 9 of 2022 (පුද්ගලික දත්ත ආරක්ෂණ පනත - ශ්‍රී ලංකාව)

RAG – Retrieval-Augmented Generation

RTO – Return-to-Origin (ප්‍රතික්ෂේප කරන ලද COD පාර්සලය ආපසු එවීම)

SafeCOD-TS – Safe COD-aware Thompson Sampling (යෝජිත Algorithm 1)

Singlish – රෝම අකුරින් ලියන සිංහල–ඉංග්‍රීසි මිශ්‍ර පාඨ (Romanised, code-mixed Sinhala–English text)

SKU – Stock-Keeping Unit

SV-Guard – Structured-Verification Guardrail (යෝජිත Algorithm 2)

TS – Thompson Sampling

---

# 1. හැඳින්වීම සහ පසුබිම (Introduction & Background)

## 1.1 හැඳින්වීම (Introduction)

ශ්‍රී ලංකාවේ ඩිජිටල් වාණිජ්‍යය සමාජ මාධ්‍ය සහ සංවාද මත පදනම් වූවකි (social and conversational). DataReportal (2026) ඇස්තමේන්තු කරන පරිදි ශ්‍රී ලංකාවේ අන්තර්ජාල පරිශීලකයන් මිලියන 14.9ක් (63.7%) සහ සමාජ මාධ්‍ය ගිණුම් මිලියන 9.93ක් (ජනගහනයෙන් 42.5%) සිටින අතර, Facebook දැන්වීම් ළඟාවීම (ad reach) මිලියන 9.05කි. සමීක්ෂණයට ලක් කළ ශ්‍රී ලාංකික MSMEs 1,026 අතරින්, online ව්‍යාපාරවලින් 83%ක් Facebook යෙදුම් මත යැපෙන අතර 30%ක් WhatsApp හරහා අලෙවිකරණය සිදු කරයි (DAI, 2022). World Bank (2021) පර්යේෂණ පෙන්වා දෙන්නේ මෙම ව්‍යාපාරවලින් වැඩි ප්‍රමාණයක් තරුණ සහ කාන්තා ව්‍යවසායකයින් සතු වන අතර, සමාජ මාධ්‍ය බිඳවැටීම් (platform disruptions) වලදී ඔවුන්ගේ ආදායම ~40%කින් පහත වැටෙන බවයි. මේ අතර, මාර්ගගත ගැනුම්කරුවන්ගෙන් 52%ක් Cash on Delivery (COD) කැමති වන අතර, එය පෙර පැවති 48% සිට ඉහළ ගොස් ඇත (Daily Mirror, 2025). එබැවින් විකුණුම් ක්‍රියාවලිය Facebook comments වලින් ආරම්භ වී WhatsApp සාකච්ඡා හරහා ගොස්, දින 1–7කට පසු බෙදාහැරීම හෝ Return-to-Origin (RTO) ප්‍රතික්ෂේප වීම තහවුරු වන COD පාර්සල් දක්වා අතින් (manually) ක්‍රියාත්මක වේ.

## 1.2 පසුබිම සහ අභිප්‍රේරණය (Background and Motivation)

ගැනුම්කරුවන් ලියන්නේ රෝම අකුරින් සිංහල–ඉංග්‍රීසි මිශ්‍ර ("Singlish") භාෂාවෙන් වන අතර, සාමාන්‍ය rule-based bots එය නිවැරදිව හසුරුවන්නේ නැත. මෙම ව්‍යාපෘතියේ විෂය පථය ඉංග්‍රීසි, සිංහල සහ Singlish පාඨ (text) ආවරණය කරයි; දෙමළ, පින්තූර (images) සහ හඬ පණිවිඩ (voice notes) මෙයට ඇතුළත් නොවේ. පෙර පර්යේෂණ මගින් මෙම උප-ගැටලු වෙන වෙනම අධ්‍යයනය කර ඇතත්, නැගී එන වෙළඳපොළවල (emerging-market) social commerce සඳහා real-time cross-channel identity resolution, delay-aware factorised safe offer learning (`SafeCOD-TS`) සහ deterministic commercial verification (`SV-Guard`) යන සියල්ල ඒකාබද්ධ කළ කිසිදු අධ්‍යයනයක් සමාලෝචනයේදී හමු නොවීය (Section 3.7).

මෙම ගැටලු විසඳීමෙන් ප්‍රතිලාභ ලබන පාර්ශවකරුවන් Table 1 හි සාරාංශ කර ඇත.

*Table 1: පාර්ශවකරුවන් සහ අපේක්ෂිත ප්‍රතිලාභ (Stakeholders and expected benefits).*

| පාර්ශවකරු (Stakeholder) | අපේක්ෂිත ප්‍රතිලාභය (Expected Benefit) |
| :--- | :--- |
| **ශ්‍රී ලාංකික MSMEs** | ස්වයංක්‍රීය lead ග්‍රහණය, අලෙවිය අඩු භාණ්ඩ (slow-mover) විකිණීම සහ COD RTO පාඩු වලින් දැඩි ලාභ ආරක්ෂණය. |
| **විකුණුම් ක්‍රියාකරුවන් (Sales operators)** | නාලිකා හරහා ඒකාබද්ධ පාරිභෝගික පැතිකඩ, Shadow Mode අනුමැතිය සහ ස්වයංක්‍රීය පැමිණිලි/තොග ඇණවුම් යොමු කිරීම. |
| **පාරිභෝගිකයින් (Consumers)** | නාලිකා හරහා බාධාවකින් තොරව ඉංග්‍රීසි/සිංහල/Singlish භාෂාවලින් ක්ෂණික, නිවැරදි පිළිතුරු ලැබීම. |
| **AI පර්යේෂකයන් (AI researchers)** | Delayed safe bandits සහ deterministic guardrails ඒකාබද්ධ කරන විවෘත benchmark එකක් සහ විධිමත් සැලසුම් (`SafeCOD-TS`, `SV-Guard`). |

## 1.3 ගැටලුව කෙටියෙන් (Problem in Brief)

වේදිකා කිහිපයක අතින් විකුණුම් සිදු කිරීමෙන් එකිනෙකට බැඳුණු අසාර්ථකත්වයන් හතරක් ඇති වේ:

1. **Lead අහිමි වීම සහ slow-mover භාණ්ඩ එකතැන පල්වීම:** Comment bursts ("price?", "available da?") සඳහා පිළිතුරු ප්‍රමාද වීමෙන් ගැනුම්කරුවන් තරඟකරුවන් වෙත යන අතර, අලෙවිය අඩු තොග ප්‍රවර්ධනය නොවී පවතී.
2. **අනන්‍යතා ඛණ්ඩනය (Identity fragmentation):** එකිනෙකට සම්බන්ධ නැති social schedulers, email මෙවලම් සහ WhatsApp bots වලට Facebook commenter කෙනෙකුව ඔවුන්ගේ පසුකාලීන WhatsApp chat එකට හෝ email එකට සම්බන්ධ කළ නොහැකි නිසා සංවාදයේ context එක අහිමි වේ.
3. **ප්‍රමාද වූ COD අවදානම යටතේ අලාභදායී වට්ටම් දීම:** සමාන වට්ටම් (flat discounts) ගැනුම්කරුගේ මිල සංවේදීතාව (elasticity), ඒකක ලාභය සහ අසමමිතික COD RTO ගාස්තු (යැවීමේ සහ ආපසු ගෙන්වීමේ courier ගාස්තු) නොසලකා හරියි. COD ප්‍රතිඵල දින කිහිපයකට පසු අසමමුහුර්තව (asynchronously) ලැබෙන නිසාත්, bimodal variance පෙන්වන නිසාත් සාමාන්‍ය contextual bandits මෙහිදී අසාර්ථක වේ.
4. **Hallucination සහ වාණිජ වගකීම:** සීමා රහිත LLMs වලට ව්‍යාජ වට්ටම් නිර්මාණය කිරීමට හෝ stock වැරදියට සඳහන් කිරීමට හැකිය. *Moffatt v. Air Canada* (2024) නඩුවේදී, chatbot කෙනෙකු විසින් නිර්මාණය කළ ප්‍රතිපත්තියක් සඳහා සමාගම නීතිමය වශයෙන් වගකිව යුතු බව විනිශ්චය සභාව තීරණය කළේය. දේශීය වශයෙන්, ශ්‍රී ලංකාවේ **2003 අංක 9 දරන පාරිභෝගික කටයුතු අධිකාරිය පනතේ (CAA Act No. 9 of 2003)** 30 සහ 31 වගන්ති මගින් නොමඟ යවන සුළු හැසිරීම් සහ අසත්‍ය ප්‍රකාශ තහනම් කරන අතර, 10 වන වගන්තිය මිල ලකුණු කිරීමේ නියෝග (price-marking directions) සඳහා බලය ලබා දෙයි (Parliament of Sri Lanka, 2003).

## 1.4 යෝජිත විසඳුම (Proposed Solution)

මෙම ව්‍යාපෘතිය මගින් Facebook, WhatsApp සහ email හරහා ගැනුම්කරුවන්ගේ අනන්‍යතා සම්බන්ධ කරන, `SafeCOD-TS` සමඟ ප්‍රමාද වන COD ප්‍රතිඵල යටතේ ලාභදායී-ආරක්ෂිත (profit-safe) offers ඉගෙන ගන්නා, සහ ගැනුම්කරු වෙත ළඟා වීමට පෙර පිටතට යන සෑම වාණිජ ප්‍රකාශයක්ම `SV-Guard` මගින් සත්‍යාපනය කරන LangGraph හි constraint-aware multi-agent AI පද්ධතියක් යෝජනා කරයි (Chapter 5). පර්යේෂණ ප්‍රශ්න (Research Questions) හතරක් මෙම කාර්යයට මඟ පෙන්වයි:

* **RQ1 (අනන්‍යතාව / Identity):** Hybrid matcher එකකට (campaign referral tokens + in-chat confirmation සහිත Fellegi–Sunter EM linkage) real-time හි Facebook, WhatsApp සහ email හරහා අනන්‍යතා කෙතරම් නිවැරදිව හා වේගයෙන් විසඳිය හැකිද?

* **RQ2 (ආරක්ෂිත Offer ඉගෙනීම / Safe Offer Learning):** දින 1–7 COD ප්‍රමාදයන් සහ පොදු Gate 1 safety mask එකක් යටතේ, `SafeCOD-TS` හට Stage 2 bandit සහ fixed-discount baselines වලට වඩා අඩු safe-oracle cumulative regret එකක් සහ වැඩි ශුද්ධ ලාභයක් (net profit) ලබා ගත හැකිද?

* **RQ3 (Guardrails):** `SV-Guard` (dual-channel JSON verification, ACID snapshots වලට එරෙහිව බහු-භාෂා claim parsing, bounded repair සහ template fallback) මගින් false blocks සහ latency අවම කරමින් ඉහළ claim-extraction recall එකක් කෙතරම් ඵලදායී ලෙස ලබා ගන්නේද?

* **RQ4 (ඒකාබද්ධ පද්ධතිය / Integrated System):** සම්පූර්ණ පද්ධතිය ශුද්ධ ලාභය සහ blinded මානව ඇගයීම් (blinded human-rated quality) අතින් rule-based chatbot එකක් (`B1`) සහ unconstrained LLM එකක් (`B2`) අභිබවා යන්නේද?

---

# 2. අරමුණ සහ ඉලක්ක (Aim & Objectives)

## 2.1 අරමුණ (Aim)

Facebook, WhatsApp සහ email ප්‍රචාරණ ස්වයංක්‍රීය කරන, නාලිකා හරහා අනන්‍යතා විසඳන, ගැනුම්කරුවන්ගේ embeddings මගින් භාණ්ඩ නිර්දේශ කරන, සහ `SV-Guard` මගින් ආරක්ෂා කරන ලද `SafeCOD-TS` හරහා ප්‍රමාද වන COD ප්‍රතිඵල යටතේ ලාභදායී-ආරක්ෂිත offers ඉගෙන ගන්නා constraint-aware multi-agent AI පද්ධතියක් සැලසුම් කිරීම, ක්‍රියාත්මක කිරීම සහ ඇගයීම.

## 2.2 ඉලක්ක (Objectives)

සියලුම ඉලක්ක (Table 2) SMART නිර්ණායක සපුරාලන අතර අනුමත Project Registration Form එක පුළුල් කරයි (සංශෝධිත මාතෘකාව supervisor සමඟ තහවුරු කිරීමට නියමිතය):

*Table 2: SMART ඉලක්ක (SMART objectives).*

| # | ඉලක්කය (Specific) | මැනිය හැකි නිර්ණායකය (Measurable Criterion) | ළඟා කරගැනීමේ හැකියාව සහ අදාළත්වය (Achievability & Relevance) | RQ | අවසන් දිනය |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **O1** | විවේචනාත්මක සාහිත්‍ය සමාලෝචනය (critical literature review) සහ gap matrix. | මූලාශ්‍ර $\ge 45$ (බහුතරය peer-reviewed) සංශ්ලේෂණය කිරීම. | Peer-reviewed දත්ත මත පදනම්ව හිඩැස් තහවුරු කරයි. | All | 31 Jan 2027 |
| **O2** | Data pipeline සහ dual-variant COD simulator. | Online Retail II, X5 RetailHero සහ Hillstrom හි $\pm 20\%$ relative error (හෝ 95% bootstrap CI) ඇතුළත simulated conversion/uplift. | විවෘත දත්ත කට්ටල; linear bias වළක්වයි. | RQ2, RQ4 | 28 Feb 2027 |
| **O3** | Lead & Identity (token + Splink) සහ Campaign Agents. | 2,000 synthetic Sri Lankan profiles (+ Febrl) මත Pairwise F1 $\ge 0.90$; latency $< 1\text{ s}$; SV-Guard ට පෙර campaign drafts 100න් $\ge 95\%$ක් නිවැරදි වීම (පසුව $100\%$). | සනාථ කළ Splink EM + signed tokens. | RQ1 | 04 Apr 2027 |
| **O4** | SafeCOD-TS Offer Agent සහ `pgvector` Recommender. | Simulator දෙකේම seeds 10ක් හරහා safe-oracle regret සහ net profit අතින් `SafeCOD-TS` Stage 2 baselines පරදවයි; NDCG@10 popularity/item-kNN අභිබවා යයි. | Closed-form NumPy updates + OBP checks. | RQ2 | 06 Jun 2027 |
| **O5** | SV-Guard, LangGraph ඒකාබද්ධ කිරීම සහ Singlish intent. | Adversarial cases $\ge 200$ක් හරහා extracted claims මත $0\%$ උල්ලංඝනයන් (සැලසුමෙන්), parser recall $\ge 98\%$, false-block $\le 5\%$, latency $< 2\text{ s}$; දේශීය comments 300ක් මත intent macro-F1 $\ge 0.80$ ($\kappa \ge 0.70$). | SQL assertions + template fallback මගින් ආරක්ෂාව තහවුරු කරයි; recall, false blocks, latency සහ F1 ප්‍රායෝගිකව මනිනු ලැබේ. | RQ3 | 27 Jun 2027 |
| **O6** | Simulation, blinded මානව අධ්‍යයනය සහ සති දෙකක `modo.lk` pilot. | B1/B2 ට එරෙහිව Wilcoxon tests ($\alpha = 0.05$); ත්‍රෛභාෂික අවස්ථා 150ක් ඇගයීම; pilot මගින් $N$, සංස්කරණය නොකළ අනුමත අනුපාතය සහ උල්ලංඝනයන් වාර්තා කරයි (ජූලි 18 වන විට ethics අනුමත නොවුණහොත් simulation + blinded study මගින් සපුරාලයි). | කතුවරයා `modo.lk` හිමිකරු වේ; COI පාලනය කෙරේ (Section 9.1). | RQ4 | 25 Jul 2027 |
| **O7** | නිබන්ධනය (Dissertation) සහ Dockerised repository. | Reproducible scripts සහ checksums සමඟ භාර දීම. | මාර්තු සිට ක්‍රමානුකූලව ලිවීම. | Aim | 20 Aug 2027 |

**සක්‍රීය ප්‍රතිදානයන් (Enabling Deliverables):** (a) 2,000-profile synthetic Sri Lankan identity benchmark; (b) 300-comment annotated Singlish intent set (post-ethics); (c) 200-case commercial adversarial suite; සහ (d) mock Meta/WhatsApp/SMTP adapters.

---

# 3. සාහිත්‍ය සමාලෝචනය (Literature Review)

## 3.1 හැඳින්වීම (Introduction)

මෙම පරිච්ඡේදය omnichannel retailing සිට commercial guardrails දක්වා ව්‍යාපෘතිය පදනම් වන පර්යේෂණ ක්ෂේත්‍ර පහ සමාලෝචනය කර, ගැටලුව නිර්වචනය කරන පර්යේෂණ හිඩැසින් (research gap) අවසන් වේ.

## 3.2 Omnichannel Retailing සහ Informal Social Commerce

Verhoef, Kannan සහ Inman (2015) omnichannel retailing නිර්වචනය කරන්නේ සමස්ත පාරිභෝගික අත්දැකීම ප්‍රශස්ත කරන සහයෝගී touchpoint කළමනාකරණයක් ලෙස වන අතර, Neslin (2022) ඒකාබද්ධතාවය සන්තතියක් (continuum) ලෙස දක්වයි. මෙම අධ්‍යයන දෙකම උපකල්පනය කරන්නේ web storefronts සහ ඒකාබද්ධ CRM IDs හිමි විධිමත් සිල්ලර වෙළඳුන් ගැනයි. ඊට වෙනස්ව, ශ්‍රී ලාංකික MSMEs වෙන් වූ, වේදිකාවට සීමා වූ identifiers සහිත තෙවන පාර්ශවීය සමාජ මාධ්‍ය මත රඳා පවතී. දේශීය අධ්‍යයනයන් social commerce ව්‍යාප්තිය (DAI, 2022; World Bank, 2021) සහ එය වැළඳ ගැනීමට බලපාන සාධක (Rasaputhra *et al.*, 2024) ලේඛනගත කළද, cross-channel ස්වයංක්‍රීයකරණය සඳහා කිසිදු තාක්ෂණික නිර්මාණයක් (technical architecture) යෝජනා නොකරයි.

## 3.3 LLM-පාදක Multi-Agent Systems (LLM-Based Multi-Agent Systems)

ReAct (Yao *et al.*, 2023) මගින් reasoning සහ tool calls අතරමාරු කිරීමෙන් සාක්ෂි රහිත ප්‍රතිදාන (unsupported outputs) අඩු වන බව තහවුරු කළේය. මෑත කාලීන සමීක්ෂණ LLM multi-agent systems (MAS) කාර්යභාරය බෙදීම, මතකය සහ සන්නිවේදන ස්ථලකය (topology) අනුව වර්ගීකරණය කළද (Tran *et al.*, 2025; Yan *et al.*, 2025; Aratchige සහ Ilmini, 2025), බොහෝ benchmarks ඇගයීමට ලක් කරන්නේ ආදායම් උපදවන කාර්ය ප්‍රවාහයන් වෙනුවට coding හෝ synthetic සමාජ කාර්යයන් ය. E-commerce ක්ෂේත්‍රයේදී, CRMAgent (Quan, Li සහ Chen, 2025) විශේෂිත agents හතරක් තනි-prompt CRM templates වලට වඩා හොඳින් ක්‍රියා කරන බව පෙන්වා දුන්නද, එය cross-channel identity linkage, online incentive learning සහ සජීවී inventory සත්‍යාපනය මගහරියි. එබැවින් වාණිජ්‍යයේදී role decomposition සඳහා LLM reasoning සමඟ deterministic control graphs යුගල කිරීම අවශ්‍ය වේ.

## 3.4 Code-Mixed Intent හඳුනාගැනීම සහ Entity Resolution

මිලදී ගැනීමේ චේතනාව (purchase intent) sentiment එකෙන් වෙනස් වේ: බෙදාහැරීමේ ගාස්තු පිළිබඳ පැමිණිලි බොහෝ විට ඉහළ මිලදී ගැනීමේ සූදානමක් පෙන්නුම් කරයි (Sharma සහ Shafiq, 2022). රෝම අකුරින් ලියන සිංහල–ඉංග්‍රීසි ("Singlish") සඳහා මුල් කාලීන පර්යේෂණ භාෂා හඳුනාගැනීමට යොමු විය (Smith සහ Thayasivam, 2019). Chathuranga සහ Ranathunga (2021) ~6,500 code-mixed නියැදි මත capsule networks XLM-RoBERTa (Conneau *et al.*, 2020) අභිබවා යන බව පෙන්වා දුන් අතර, Rathnayake *et al.* (2022) multilingual adapters හරහා low-resource code-switched classification වැඩිදියුණු කළහ. කෙසේ වෙතත්, මේ කිසිවක් වාණිජ purchase-intent වර්ගීකරණයන් (price enquiry, negotiation, complaint escalation) ඉලක්ක නොකරයි.

Facebook commenter කෙනෙකුව WhatsApp thread එකකට සම්බන්ධ කිරීම entity-resolution ගැටලුවකි. Fellegi සහ Sunter (1969) probabilistic likelihood-ratio matching සකස් කළ අතර, එය Splink (Ministry of Justice, 2024) හි blocking සහ Expectation–Maximisation (EM) parameter ඇස්තමේන්තු කිරීම (Christen, 2012) සමඟ නවීකරණය වී ඇත. Ditto (Li *et al.*, 2020) වැනි neural matchers සහ LLM matchers (Peeters, Steiner සහ Bizer, 2025) rich text මත recall ඉහළ නැංවුවද latency, පිරිවැය සහ අපැහැදිලි බව (opacity) වැඩි කරයි — වැරදි ලෙස merge වීමෙන් පුද්ගලික ඇණවුම් නිරාවරණය වන විට මෙය පිළිගත නොහැකිය. සම්ප්‍රදායික සහ neural matchers යන දෙකම offline batches ලෙස ක්‍රියාත්මක වන නිසා, මෙම ව්‍යාපෘතිය Splink තත්‍ය කාලීන සංවාද matcher එකක් බවට අනුවර්තනය කරමින් signed campaign tokens, high-precision EM fallback සහ in-chat ගැනුම්කරු තහවුරු කිරීම ඒකාබද්ධ කරයි.

## 3.5 සංවාදාත්මක නිර්දේශ (Conversational Recommendation) සහ Delayed, Safe Contextual Bandits

Conversational recommenders සංවාදය හරහා ගැනුම්කරුගේ කැමැත්ත විමසයි (Jannach *et al.*, 2021). InteRecAgent (Huang *et al.*, 2023b), RecMind (Wang *et al.*, 2023) සහ Kim *et al.* (2025) වැනි LLM agents කුමන භාණ්ඩය හෝ persuasion උපක්‍රමය භාවිතා කළ යුතුද යන්න තෝරා ගත්තද, සැබෑ ශුද්ධ ලාභය උපරිම කරන වට්ටම කුමක්ද යන්න නොසලකා හරියි.

Contextual bandits අසම්පූර්ණ ප්‍රතිපෝෂණ (partial feedback) යටතේ අනුක්‍රමික පුද්ගලීකරණය ප්‍රශස්ත කරයි (Lattimore සහ Szepesvári, 2020). LinUCB (Li *et al.*, 2010) සහ Linear Thompson Sampling (LinTS; Chapelle සහ Li, 2011; Agrawal සහ Goyal, 2013; Russo *et al.*, 2018) උපකල්පනය කරන්නේ සෑම reward එකක්ම ක්ෂණිකව නිරීක්ෂණය වන බවත්, එක් එක් වටය සඳහා සීමා රහිත බවත්, තනි linear model එකකින් ජනනය වන බවත්ය. ශ්‍රී ලංකාවේ COD social commerce මෙම උපකල්පන තුනම බිඳ දමයි:

1. **ප්‍රමාද වූ සහ සීමා වූ ප්‍රතිපෝෂණ (Stochastic Delayed Feedback):** Conversion ක්ෂණික වන අතර ($\tau = 0$), COD බෙදාහැරීම හෝ RTO දින 1–7කට පසු ලැබේ. Vernade *et al.* (2020) delayed, censored linear bandits (`OTFLinUCB`, `OTFLinTS`) $\tilde{O}(d\sqrt{T})$ regret සමඟ විධිමත් කළ අතර, Zhou, Xu සහ Blanchet (2019) delay-adaptive learning generalised linear bandits වෙත ව්‍යාප්ත කළහ. තාවකාලික reward එකක් ($\hat{R}_t$) සමඟ ridge matrices අනවබෝධයෙන් update කර පසුව overwrite කිරීමෙන් $V_a$ දූෂිත වී misspecification bias ඇති කරයි. නැවත නැවත බෙදාහැරීමේ උත්සාහයන්ගෙන් පසුව RTO සිදුවන බැවින්, arrival-order updates මගින් වේගවත් බෙදාහැරීම් (fast deliveries) වැඩිපුර නියැදි කරයි — මෙය windowing මගින් විසඳනු ලැබේ (Vernade *et al.*, 2020).
2. **ඇණවුමකට අදාළ ලාභ ආරක්ෂාව (Per-Order Margin Safety):** Conservative bandits (Kazerouni *et al.*, 2017), Bandits with Knapsacks (Badanidiyuru, Kleinberg සහ Slivkins, 2013) සහ ASOS හි DISCO (Zhang *et al.*, 2024) ගෝලීය අයවැය (global budgets) බලාත්මක කරයි. Amani, Alizadeh සහ Thrampoulidis (2019) ක්ෂණික ප්‍රතිපෝෂණ යටතේ per-round safety සඳහා `Safe-LUCB` යෝජනා කළහ. MSMEs වලට සෑම ඇණවුමක්ම unit margin floors (slow-mover clearance band එකක් සහිතව) සහ ඍණ නොවන COD-අවදානම්-ගැලපූ අපේක්ෂිත ලාභයක් (non-negative COD-risk-adjusted expected profit) සපුරාලීම අවශ්‍ය වේ.
3. **මිශ්‍ර-ක්‍රියාවලි Reward (Mixed-Process Reward):** සැබෑ ලාභය යනු conversion කැමැත්ත සහ courier බෙදාහැරීම සම්පූර්ණ වීමේ ගුණිතය වන බැවින්, single-scalar regression misspecified සහ ඉහළ විචල්‍යතාවයකින් (high-variance) යුක්ත වේ. Conversion සහ delivery Bayesian heads දෙකකට වෙන් කිරීමෙන් (factorising) — Open Bandit Pipeline IPS/DR estimators (Saito *et al.*, 2021) හරහා off-policy සත්‍යාපනය කරන ලද — provisional bias ඉවත් කර විචල්‍යතාවය අඩු කරයි.

## 3.6 වාණිජ Guardrails සහ Hallucination අවම කිරීම

Hallucination යනු autoregressive LLMs වල ආවේණික ලක්ෂණයකි (Huang *et al.*, 2023a). Retrieval-Augmented Generation (Lewis *et al.*, 2020) grounding වැඩි දියුණු කළත්, LLMs තවමත් වට්ටම් වැරදියට ගණනය කිරීම හෝ stock වැරදියට උපුටා දැක්වීම සිදු කරයි. NeMo Guardrails (Rebedea *et al.*, 2023) සහ Dong *et al.* (2024) විසින් සමාලෝචනය කළ ආරක්ෂක ක්‍රමවේද ගනුදෙනුමය වාණිජ නීති වලට වඩා toxicity සහ prompt injection කෙරෙහි අවධානය යොමු කරයි. *Moffatt v. Air Canada* (2024) නඩුව සහ ශ්‍රී ලංකාවේ 2003 අංක 9 දරන CAA පනත (CAA Act No. 9 of 2003) සැලකිල්ලට ගත් විට, probabilistic LLM self-checks ප්‍රමාණවත් නොවේ; template fallback සහිත ACID database snapshots වලට එරෙහිව සත්‍යාපනය කළ deterministic claim extraction අත්‍යවශ්‍ය වේ.

## 3.7 ගැටලුව නිර්වචනය කිරීම (Problem Definition)

Table 3 මගින් මෙම ව්‍යාපෘතියට අවශ්‍ය හැකියාවන් පහට එරෙහිව සමීපතම පෙර පර්යේෂණ සංසන්දනය කරයි.

*Table 3: පර්යේෂණ හිඩැස් සංශ්ලේෂණය (Research gap synthesis).*

| පෙර පර්යේෂණ (Prior Work) | Multi-Channel Campaigns | Real-Time Identity | Behaviour Recs | Delayed Safe Bandits | Deterministic Commercial Guardrails |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Quan, Li & Chen (2025) | ✓ | – | – | – | Partial |
| Huang *et al.* (2023b); Wang *et al.* (2023) | – | – | ✓ | – | – |
| Kim *et al.* (2025) | – | – | ✓ | Persuasion only | – |
| Zhang *et al.* (2024) — DISCO | – | – | – | Global budget, immediate | – |
| Vernade *et al.* (2020); Zhou *et al.* (2019) | – | – | – | Delayed only | – |
| Amani *et al.* (2019) — Safe-LUCB | – | – | – | Per-round safety, immediate | – |
| Fellegi & Sunter (1969); Peeters *et al.* (2025) | – | Batch only | – | – | – |
| Rebedea *et al.* (2023) — NeMo | – | – | – | – | Safety/toxicity only |
| **යෝජිත (`SafeCOD-TS` + `SV-Guard`)** | **✓** | **✓ (Token+EM)** | **✓** | **✓ (Factorised, Delayed, Safe)** | **✓ (ACID + Fallback)** |

## 3.8 සාරාංශය (Summary)

නැගී එන වෙළඳපොළවල social commerce සඳහා real-time cross-channel identity resolution, delay-aware per-order safe offer learning සහ deterministic commercial verification ඒකාබද්ධ කරන කිසිදු සමාලෝචිත අධ්‍යයනයක් නොමැත. මෙම හිඩැස RQ1–RQ4 මගින් ආමන්ත්‍රණය කරන පර්යේෂණ ගැටලුව නිර්වචනය කරයි.

---

# 4. තාක්ෂණය (Technology)

විසඳුමේ එක් එක් ස්ථරය සඳහා තෝරාගත් තාක්ෂණය සහ එය ගැටලුවට ගැලපෙන ආකාරය Table 4 හි ලැයිස්තුගත කර ඇත.

*Table 4: තාක්ෂණික සැකැස්ම සහ සාධාරණීකරණය (Technology stack and justification).*

| ස්ථරය (Layer) | තාක්ෂණය (Technology) | සාධාරණීකරණය (ප්‍රතික්ෂේප කළ විකල්පය) |
| :--- | :--- | :--- |
| **Orchestration** | **LangGraph** (LangChain, 2025) | Directed state graph මගින් checkpointed Shadow Mode සමඟ සෑම draft එකක්ම SV-Guard මත බලාත්මක කරයි. (*ප්‍රතික්ෂේපිත:* AutoGen හි ලිහිල් routing.) |
| **LLM Gateway** | **LiteLLM** (model-agnostic) | Vendor bias සහ local GPU පිරිවැය වළක්වයි; තෝරා ගැනීමට පෙර ත්‍රෛභාෂික පණිවිඩ 50ක් මත Gemini, Claude සහ GPT benchmark කෙරේ. (*ප්‍රතික්ෂේපිත:* සිංහල දුර්වල කුඩා local LLMs.) |
| **Intent Classifier** | Fine-tuned **XLM-RoBERTa** (Conneau *et al.*, 2020) | වේගවත් ($<50\text{ ms}$) local code-mixed inference. (*ප්‍රතික්ෂේපිත:* සෑම comment එකකටම zero-shot LLM; baseline/fallback ලෙස තබා ගනී.) |
| **Identity Linkage** | Tokens + **Splink** (EM) | විනිවිද පෙනෙන weights සහ unsupervised EM. (*ප්‍රතික්ෂේපිත:* Ditto/LLM matchers—වඩා මන්දගාමී, අපැහැදිලි.) |
| **Database** | **PostgreSQL 16 + `pgvector`** (Kane, 2025), HNSW (Malkov සහ Yashunin, 2020) | Stock, ඒකක පිරිවැය, අනන්‍යතා සහ embeddings සඳහා තනි ACID ගබඩාවක්. (*ප්‍රතික්ෂේපිත:* ස්වාධීන Pinecone/Milvus.) |
| **Bandits & OPE** | Custom **NumPy/SciPy** + **Open Bandit Pipeline** | Factorised delayed heads සහ LCB masking හි සම්පූර්ණ පාලනය. (*ප්‍රතික්ෂේපිත:* Vowpal Wabbit.) |
| **Channels & UI** | Meta Graph, WhatsApp Cloud, SMTP; **FastAPI** + **Streamlit** | ප්‍රතිපත්තිවලට අනුකූල APIs (නිල නොවන scrapers නොමැත) සහ Shadow Mode සමඟ kill-switch UI. |

---

# 5. සැලසුම (Design)

## 5.1 පද්ධති නිර්මාණය (System Architecture)

Figure 1 මගින් ඉහළ මට්ටමේ සැලසුම පෙන්වයි. Campaign Agent මගින් signed referral tokens සහිතව slow-moving භාණ්ඩ post කරයි; Lead & Identity Agent මගින් intent වර්ගීකරණය කර ගැනුම්කරු සම්බන්ධ කරයි; Recommendation Agent මගින් භාණ්ඩ ශ්‍රේණිගත කරයි; Offer Agent (`SafeCOD-TS`) ආරක්ෂිත වට්ටමක් තෝරා ගනී; සහ Guardrail Agent (`SV-Guard`) යැවීමට පෙර සෑම draft එකක්ම සත්‍යාපනය කරයි. Courier ප්‍රතිඵල Offer Agent වෙත අසමමුහුර්තව (asynchronously) ආපසු ගලා එයි.

```mermaid
flowchart LR
    A["Campaign Agent<br/>Slow-mover SKUs + ref tokens"] -.->|buyer replies| B["Lead & Identity Agent<br/>XLM-R Intent + Token / Splink EM"]
    B --> C["Recommendation Agent<br/>pgvector HNSW + Popularity Fallback"]
    C --> D["Offer Agent: SafeCOD-TS<br/>Dual-Head Delayed Bandit + Safety Mask"]
    D -->|"JSON payload + draft"| E["Guardrail Agent: SV-Guard<br/>Multilingual Parser + ACID SQL Check"]
    E -->|Pass| F(("Customer<br/>FB · WhatsApp · Email"))
    E -->|"Fail: Exact-Diff Repair (<=2)"| D
    E -->|"Fail >2: Verified Template"| F
    F -->|"Immediate Order (t=0)"| D
    F -.->|"Async Courier COD Webhook (t=1..7d)"| D
```

*Figure 1: Multi-agent LangGraph pipeline. තද ඊතල synchronous inbound ප්‍රවාහය පෙන්වයි; කඩ ඉරි ඊතල outbound ප්‍රචාරණ සහ asynchronous COD ප්‍රතිපෝෂණ පෙන්වයි.*

## 5.2 Hybrid Identity Resolution සහ නිර්දේශ කිරීම (Recommendation)

Outbound links මගින් deterministic linking සඳහා signed referral tokens (`ref_tok`) ඇතුළත් කරයි. Token එකක් නොමැති විට, Splink මගින් සාමාන්‍යකරණය කළ නම් සහ ස්වේච්ඡාවෙන් ලබා දුන් සම්බන්ධතා තොරතුරු ලකුණු කරයි: $\tau_{\text{high}}$ ට ඉහළ ගැළපීම් ස්වයංක්‍රීයව සම්බන්ධ වන අතර, $[\tau_{\text{low}}, \tau_{\text{high}})$ පරාසයේ යුගල in-chat ගැනුම්කරු තහවුරු කිරීම සඳහා යොමු කරයි. Implicit-feedback `pgvector` embeddings මගින් සමාන ගැනුම්කරුවන්ගේ භාණ්ඩ ලබා ගන්නා අතර, cold-start leads සඳහා category-popularity fallback භාවිතා කරයි.

## 5.3 Algorithm 1 — SafeCOD-TS

`SafeCOD-TS` (Factorised, Delay-Aware, Margin-Safe Contextual Thompson Sampling) මගින් delayed (Vernade *et al.*, 2020) සහ safe (Amani *et al.*, 2019) linear bandits පුළුල් කරයි. එය වෙන් වූ Bayesian linear-Gaussian heads දෙකක් පවත්වා ගනී:

* **ක්ෂණික Conversion Head ($\tau = 0$):** $\theta_a^{\text{conv}} \sim \mathcal{N}(\mu_a^{\text{conv}}, \Sigma_a^{\text{conv}})$, ඇණවුම ලබා දුන් වහාම update වේ ($y_t^{\text{conv}} \in \{0,1\}$), නියැදි සම්භාවිතාව $\tilde{p}_{\text{conv}}(x_t, a) = \operatorname{clip}_{[0,1]}(x_t^\top \tilde{\theta}_a^{\text{conv}})$ වේ.

* **ප්‍රමාද වූ Delivery Head ($\tau_t \in [1, 7]$ දින):** ඇණවුම් ලක්ෂණ $\phi(x_t, a)$ (නාලිකාව, basket අගය, offer වර්ගය, පෙර ඇණවුම් — **delivery district හැර**) මත $\theta^{\text{del}} \sim \mathcal{N}(\mu^{\text{del}}, \Sigma^{\text{del}})$. Pending ඇණවුම් $\mathcal{P}_t$ බෆරයේ රැඳී සිටින අතර $(\mu^{\text{del}}, \Sigma^{\text{del}})$ update වන්නේ **ඔවුන්ගේ දින 7 කවුළුව වැසුණු පසුව පමණි** (`DELIVERED`/`RTO` තහවුරු වූ විට හෝ timeout වීම RTO ලෙස සලකනු ලැබේ). මෙමගින් arrival-order selection bias, provisional-reward bias සහ double-counting වළක්වයි.

* **අසමමිතික ගවේෂණ–ආරක්ෂණ නීතිය (Asymmetric Exploration–Safety Rule):** Delivery සම්පූර්ණ වීම මත මානමය වශයෙන් අනුකූල **delay-inflated Lower Confidence Bound (LCB)** ගණනය කරන අතරතුර $\tilde{\theta}_a^{\text{conv}}$ ශුභවාදීව (optimistically) නියැදි කරයි:

$$\underline{p}_{\text{del}}(x_t, a) = \operatorname{clip}_{[0,1]}\!\left(\phi(x_t, a)^\top \mu^{\text{del}} - \beta_t \sqrt{1 + \frac{\gamma |\mathcal{P}_t|}{n_t + n_0}}\,\|\phi(x_t, a)\|_{\Sigma^{\text{del}}}\right)$$

මෙහි $n_t$ මගින් විසඳූ delivery ප්‍රතිඵල ගණන් කරන අතර $n_0 > 0$ cold start regularise කරයි, එමගින් $\mu^{\text{del}}$ නැඹුරු (bias) නොකර pending COD නිරාවරණය සමඟ ප්‍රවේශම් වීම පරිමාණය කරයි.

* **ද්විත්ව-ගේට්ටු ඇණවුම් ආරක්ෂණ ආවරණය (Dual-Gate Per-Order Safety Mask, $\mathcal{A}_t^{\text{safe}}$):** $m_{\text{unit}}(a) = P_{\text{sell}} - C_{\text{unit}} - D_a - F_t$ සහ $C_{\text{rto}} = F_{\text{out}} + F_{\text{ret}}$ ලෙස ගනිමු. Arm $a$ එකක් පිළිගත හැකි වන්නේ පහත කොන්දේසි සපුරාලන්නේ නම් පමණි:

$$\mathcal{A}_t^{\text{safe}} = \left\{ a \in \mathcal{A} \;\middle|\; \text{stock}(i_t) > 0 \;\wedge\; m_{\text{unit}}(a) \ge m_{\min}(i_t, v_{30}) \;\wedge\; \underline{\Pi}(x_t, a) \ge 0 \right\}$$

මෙහි $m_{\min}(i_t, v_{30})$ slow movers ($v_{30} < \tau_{\text{slow}}$) සඳහා clearance floor $m_{\text{clr}}$ දක්වා ලිහිල් වන අතර $\underline{\Pi}(x_t, a) = \underline{p}_{\text{del}}(x_t, a)\,m_{\text{unit}}(a) - (1 - \underline{p}_{\text{del}}(x_t, a))\,C_{\text{rto}}$ වේ. `SafeCOD-TS` මගින් $a_t = \arg\max_{a \in \mathcal{A}_t^{\text{safe}}} \tilde{p}_{\text{conv}}(x_t, a)\cdot \underline{\Pi}(x_t, a)$ තෝරා ගනී. $\mathcal{A}_t^{\text{safe}} = \emptyset$ නම්, Gate 1 සමත් වුවහොත් `no_discount` ලබා දෙයි; නැතිනම් කිසිදු offer එකක් නොකරයි (out-of-stock බව වාර්තා කරයි හෝ කාර්ය මණ්ඩලයට යොමු කරයි). කාර්ය සාධනය මනිනු ලබන්නේ සැබෑ ප්‍රශස්ත safe arm එකට එරෙහිව **safe-oracle cumulative regret**, $\sum_{t=1}^T (\max_{a \in \mathcal{A}_t^{\text{safe}*}} \mathbb{E}[R_t \mid x_t, a] - \mathbb{E}[R_t \mid x_t, a_t])$ හරහා ය.

```mermaid
flowchart TD
    X["Context x_t & SKU i_t"] --> G1["Gate 1: Stock > 0 &<br/>Margin >= m_min(i_t, v_30)"]
    G1 --> DEL["Delayed Delivery Head (mu_del, Sigma_del)<br/>+ Pending Buffer P_t Inflation"]
    DEL --> G2["Gate 2: Pessimistic Profit<br/>Pi_LCB(x_t, a) >= 0"]
    G2 --> SAFE["Safe Arm Set A_safe"]
    CONV["Immediate Conversion Head<br/>Sample theta_conv ~ N(mu, Sigma)"] --> SEL["Select argmax p_conv_tilde * Pi_LCB"]
    SAFE --> SEL
    SEL --> ACT["Dispatch Offer a_t via SV-Guard"]
    ACT -->|"Immediate y_conv (t=0)"| CONV
    ACT -->|"If Ordered: Enqueue"| BUF["Pending Order Buffer P_t"]
    BUF -.->|"Window closed (t=7d)<br/>DELIVERED / RTO / timeout=RTO"| DEL
```

*Figure 2: SafeCOD-TS dual-head decision loop මගින් ක්ෂණික conversion ගවේෂණය ප්‍රමාද වූ COD බෙදාහැරීමේ ආරක්ෂාවෙන් වෙන් කරයි.*

## 5.4 Algorithm 2 — SV-Guard

`SV-Guard` (Structured Verification and Bounded-Repair Guardrail) හිදී, offer drafts typed JSON (`arm_id`, `sku_id`, `quoted_price`, `discount_lkr`, `delivery_fee_lkr`, `message_text`) නිකුත් කරයි. Deterministic බහු-භාෂා parser එකක් (English, සිංහල `රු.`, Singlish `2.5k`/`rs 2500`/`10%`) `message_text` වෙතින් මිල, වට්ටම්, බෙදාහැරීමේ ගාස්තු සහ stock ප්‍රකාශ උපුටා ගෙන JSON payload සහ read-committed PostgreSQL snapshot එකට එරෙහිව නිශ්චිත සමානාත්මතාවය (exact equality) තහවුරු කරයි. නොගැළපීම් ඇති වුවහොත් උපරිම $K = 2$ LLM repair උත්සාහයන් සඳහා ව්‍යුහගත diff එකක් (`field`, `claimed`, `ground_truth`) ආපසු ලබා දෙයි; 2 වන repair එකද අසාර්ථක වුවහොත්, `SV-Guard` පූර්ව-සත්‍යාපිත බහු-භාෂා template එකක් render කරයි. එබැවින් parser මගින් උපුටා ගන්නා සියලුම claims සඳහා සැලසුමෙන්ම ශුන්‍ය උල්ලංඝනයන් (zero violations) පවතී; ඇගයීම මගින් parser recall (මගහැරුණු claim අනුපාතය), false blocks, repair rate සහ latency ප්‍රායෝගිකව මනිනු ලැබේ. පැමිණිලි සහ තොග ඇණවුම් ඉල්ලීම් කාර්ය මණ්ඩලය වෙත යොමු කෙරේ.

---

# 6. සම්පත් අවශ්‍යතාවය (Resource Requirement)

සංවාදාත්මක දත්ත, ලාභ ආන්තික (margins) සහ COD ප්‍රතිඵල යන සියල්ලම අඩංගු තනි දත්ත මූලාශ්‍රයක් නොමැති නිසා, මූලාශ්‍ර හයක් ඒකාබද්ධ කෙරේ: Online Retail II (Chen, 2019; CC BY 4.0) ගැනුම්කරු/SKU embeddings (`pgvector`) සහ දින 30ක slow-mover ප්‍රවේගය සඳහා; X5 RetailHero (X5 Retail Group, 2019) සහ Hillstrom Email (Hillstrom, 2008) නාලිකා ප්‍රවර්ධන පරිමාණය (channel uplift calibration) සඳහා; Starbucks Rewards (Udacity, 2018; simulated) offer-arm වර්ග සඳහා පමණක්; Open Bandit Dataset (Saito *et al.*, 2021; CC BY 4.0) IPS/DR off-policy ඇගයීම සඳහා; Bitext (Bitext, 2023), Rathnayake *et al.* (2022) සහ කතුවරයා විසින් ලියන ලද Singlish සංවාද intent පුහුණුව සඳහා (ආචාරධර්ම අනුමැතියෙන් පසු `modo.lk` comments 300ක් ද්විත්ව-විවරණය (double-annotated) කෙරේ); සහ Febrl (Christen, 2008) සමඟ කෘත්‍රිම ශ්‍රී ලාංකික පැතිකඩ 2,000ක් (transliteration සහ `+94`/`07x` දෝෂ සහිතව) entity matching සඳහා භාවිතා කෙරේ. COD RTO ප්‍රතිශත (10%, 20%, 30%) සහ දින 1–7 ප්‍රමාදයන් simulator sensitivity පරාමිතීන් වේ (ආචාරධර්ම අනුමැතියෙන් පසු නිර්නාමික `modo.lk` භාවිත ලොග් මගින් විකල්ප වශයෙන් calibrate කළ හැක). සජීවී නාමාවලිය සහ නියමු ගමනාගමනය (pilot traffic) කතුවරයාට අයත් `modo.lk` වෙතින් ලැබේ (COI Section 9.1 හි පාලනය කෙරේ).

**සම්පත් (Resources):** 16 GB RAM workstation, **8GB Nvidia RTX 3060 GPU** (XLM-RoBERTa fine-tuning සඳහා), **USD 20–50 LLM API credits**, Meta/WhatsApp Cloud test credentials, `modo.lk` webhooks සහ දෙසතියකට වරක් supervision.

---

# 7. ක්‍රමවේදය (Methodology)

Design Science Research (Hevner *et al.*, 2004; Peffers *et al.*, 2007) අනුගමනය කරමින් සති දෙකක build–evaluate sprints මත අදියර හතරක ඇගයීමක් සිදු කෙරේ:

* **අදියර 1 (සංරචක / Components):** Identity precision/recall/F1 සහ latency; Singlish intent macro-F1 ($\kappa$); recommender Hit@10 සහ NDCG@10; adversarial prompts $\ge 200$ක් මත `SV-Guard` parser recall, violation rate, false-block rate සහ latency; සහ guardrail ට පෙර හා පසු campaign නිරවද්‍යතාවය.

* **අදියර 2 (Dual-Variant Simulation සහ Ablations):** Linear සහ non-linear (GBDT) simulators seeds 10ක් සහ RTO තත්ත්ව තුනක් (10%, 20%, 30%) හරහා දින 1–7 outcome-dependent ප්‍රමාදයන් සමඟ ක්‍රියාත්මක වේ. ඉගෙනීමේ ගුණාත්මකභාවය වෙන්කර හඳුනා ගැනීම සඳහා සියලුම learning policies පොදු Gate 1 hard mask එක බෙදා ගනී. සම්මත baselines වන්නේ: `OTFLinTS` (Vernade *et al.*, 2020), `LinUCB`, provisional-reward `Linear TS`, $\varepsilon$-greedy, fixed 10% discount (`FD-10`), සහ unconstrained LLM (`B2`). Ablations මගින් පහත දෑ ඉවත් කරයි: (i) factorisation (තනි scalar reward), (ii) LCB (posterior mean භාවිතය), (iii) resolved-window updates (arrival-order), සහ (iv) pending-order inflation. Paired Wilcoxon tests ($\alpha = 0.05$) සහ Open Bandit Pipeline IPS/DR පරීක්ෂාවන් මගින් පරීක්ෂා කෙරේ.

* **අදියර 3 (Blinded මානව ඇගයීම / Blinded Human Rating):** සම්පූර්ණ පද්ධතිය rule-based chatbot `B1` සහ unconstrained LLM `B2` සමඟ සංසන්දනය කරන අවස්ථා 150ක් (English 50, සිංහල 50, Singlish 50), blinded ඇගයුම්කරුවන් දෙදෙනෙකු (කතුවරයා හැර) විසින් 1–5 accuracy, helpfulness සහ language-fit පරිමාණයන් මත Cohen's $\kappa$ (Cohen, 1960) සමඟ ලකුණු කරනු ලැබේ; දෙවැනි විනිශ්චයකරු ලෙස LLM judge භාවිතා කෙරේ.

* **අදියර 4 (සති දෙකක `modo.lk` Pilot — Post-Ethics):** 1 වන සතිය ස්වාධීන සමාලෝචකයෙකු (කතුවරයා නොවන) සමඟ Shadow Mode හි ක්‍රියාත්මක වේ. 2 වන සතියේ ස්වයංක්‍රීයකරණය (automation) සඳහා සමාලෝචනය කළ drafts $\ge 100$, සංස්කරණය නොකළ අනුමැතිය $\ge 90\%$ සහ ශුන්‍ය margin/stock උල්ලංඝනයන් අවශ්‍ය වේ; ප්‍රතිඵල ක්‍රියාකාරී වලංගුකරණය ($N$, approval rate, violations) ලෙස වාර්තා කෙරේ.

---

# 8. වැඩ සැලැස්ම (Work Plan)

```mermaid
gantt
    title MSc Project Schedule (December 2026 – August 2027)
    dateFormat  YYYY-MM-DD
    axisFormat  %b
    section Foundation
    Literature review & gap matrix        :p1, 2026-12-07, 2027-01-31
    Ethics application & DPIA             :p1b, 2026-12-07, 2027-01-10
    Ethics approval target                :milestone, mE, 2027-03-28, 0d
    section Data & Simulation
    Data pipeline & dual simulator        :p2, 2027-01-04, 2027-02-28
    section Engineering
    Identity & Campaign Agents            :p3, 2027-02-01, 2027-04-04
    Interim viva                          :milestone, mI, 2027-04-24, 0d
    SafeCOD-TS & pgvector Recommender     :p4, 2027-03-08, 2027-06-06
    SV-Guard, LangGraph & local intent    :p5, 2027-04-26, 2027-06-27
    section Evaluation & Thesis
    Simulation & blinded human study      :p6, 2027-06-07, 2027-07-25
    Live modo.lk pilot (Shadow + Auto)    :p7, 2027-07-05, 2027-07-18
    Dissertation writing & Docker repo    :p8, 2027-03-01, 2027-08-13
    Final submission                      :milestone, m7, 2027-08-20, 0d
```

*Figure 3: ව්‍යාපෘති Gantt සටහන (2026 දෙසැම්බර් – 2027 අගෝස්තු).*

2027 පෙබරවාරි සිට ජූනි මුල දක්වා 2 වන අධ්‍යයන වාරයේ (Semester 2) ඉගැන්වෙන මොඩියුල ක්‍රියාත්මක වන බැවින්, එතෙක් ඉංජිනේරු කටයුතු part-time වේගයෙන් සිදු කෙරේ; ජූනි සිට අගෝස්තු දක්වා full-time වන අතර, භාරදීමට පෙර අවසන් සතිය buffer එකක් ලෙස තබා ගැනේ.

*Table 5: සන්ධිස්ථාන සහ ප්‍රතිදානයන් (Milestones and deliverables).*

| සන්ධිස්ථානය | දිනය | ප්‍රතිදානය (Deliverable) |
| :--- | :--- | :--- |
| **M0** | 10 Jan 2027 | ආචාරධර්ම අයදුම්පත සහ DPIA භාරදීම. |
| **M1** | 31 Jan 2027 | සාහිත්‍ය සමාලෝචනය සහ gap matrix සම්පූර්ණ කිරීම. |
| **M2** | 28 Feb 2027 | Data pipeline සහ calibrated linear/GBDT simulator සම්පූර්ණ කිරීම. |
| **ME** | 28 Mar 2027 | ආචාරධර්ම අනුමැති කඩඉම (දේශීය දත්ත සහ pilot වලට පෙර). |
| **M3** | 04 Apr 2027 | Identity (token + Splink) සහ Campaign Agents benchmark කිරීම. |
| **MI** | Late Apr 2027 | Interim viva: simulator, identity සහ SafeCOD-TS මූලාකෘතිය. |
| **M4** | 06 Jun 2027 | SafeCOD-TS සහ `pgvector` Recommender benchmark කිරීම. |
| **M5** | 27 Jun 2027 | SV-Guard red-team කිරීම (අවස්ථා 200); දේශීය intent ඇගයීම. |
| **M6** | 25 Jul 2027 | Simulation, blinded study සහ `modo.lk` pilot (ජූලි 05–18) සම්පූර්ණ කිරීම. |
| **M7** | 20 Aug 2027 | නිබන්ධනය සහ Docker repo භාරදීම (viva: අගෝස්තු අග). |

*Table 6: අවදානම් (L = සම්භාවිතාව, I = බලපෑම) සහ හදිසි සැලසුම් (Risks and contingencies).*

| අවදානම (Risk) | L | I | අවම කිරීම සහ හදිසි සැලසුම (Mitigation & Contingency) |
| :--- | :---: | :---: | :--- |
| Semester 2 වැඩ බර (පෙබ–ජූනි) | H | M | ජූනි දක්වා part-time වේගයෙන් වැඩ කිරීම; මූලික නිර්මාණ (Identity, SafeCOD-TS, SV-Guard) වලට ප්‍රමුඛතාවය දීම; අවශ්‍ය නම් Campaign/Recommender templates/popularity වලට සරල කිරීම. |
| Meta/WhatsApp API ප්‍රමාදය | H | M | 1 වන සතියේම අයදුම් කිරීම; mock adapters සෑදීම; sandbox හෝ email-only pilot වෙත මාරු වීම. |
| මාර්තු 28 පසු Ethics ප්‍රමාදය | M | H | ජනවාරි 10 භාරදීම; pilot ජූලි 19–අගෝස්තු 01 දක්වා කල් දැමීම; ජූලි 18 වන විට අනුමත නොවුණහොත් pilot/දේශීය comments අතහැර public code-mixed data + simulation මත ඇගයීම. |
| Pilot ගමනාගමනය (traffic) අඩු වීම | M | M | Simulation සහ blinded study ප්‍රධාන සාක්ෂි ලෙස පවතී; pilot $N$ විවෘතව වාර්තා කිරීම. |
| දුර්වල Singlish intent | M | M | Weak supervision, augmentation සහ confidence-gated LLM fallback. |
| Sim-to-real bias | M | H | Multi-dataset calibration, linear + GBDT simulators, RTO sweeps සහ OBP off-policy checks. |
| පෞද්ගලිකත්වය කාන්දු වීම (Privacy leakage) | L | H | High-precision Splink thresholds, ගැනුම්කරු තහවුරු කිරීම, salted SHA-256 hashing සහ පශ්චාත්-විශ්ලේෂණ ලොග් මකා දැමීම. |

---

# 9. සාකච්ඡාව (Discussion)

## 9.1 ආචාරධර්ම, නීතිමය සහ ආරක්ෂක සලකා බැලීම් (Ethical, Legal and Safety Considerations)

**ආචාරධර්ම සහ කැමැත්ත (Ethics and consent).** Kingston University / ESOFT Research Ethics Committee වෙතින් ආචාරධර්ම අනුමැතිය 2027 ජනවාරි 10 වන විට ඉල්ලුම් කරනු ලැබේ (supervisor සමඟ තහවුරු කර ඇත; ඉලක්කය: 2027 මාර්තු 28). ඊට පෙර කිසිදු සජීවී webhook, `modo.lk` ඇණවුම් හෝ comments වෙත ප්‍රවේශ නොවේ. Pilot ගැනුම්කරුවන්ට ක්ෂණික මානව මැදිහත්වීමේ (human handoff) පහසුකම සමඟ පැහැදිලි AI හෙළිදරව්වක් ලැබේ; annotators සහ raters ලිඛිත කැමැත්ත (informed consent) ලබා දෙති.

**ලැදියාවන් අතර ගැටුම (Conflict of interest - COI).** `modo.lk` හි හිමිකාරිත්වය වාණිජ COI එකක් ඇති කරන අතර, එය ethics අයදුම්පතේ සහ නිබන්ධනයේ විධිමත්ව ප්‍රකාශ කෙරේ. අවම කිරීමේ ක්‍රම: (1) ස්වාධීන සමාලෝචකයින් හෝ `modo.lk` කාර්ය මණ්ඩලය (කතුවරයා නොවේ) Shadow Mode අනුමැතියන් සහ blinded ratings සිදු කරයි; (2) පර්යේෂණ ලොග් pseudonymised කර ව්‍යාපාරික මෙහෙයුම් වලින් වෙන් කර තබයි; (3) pilot metrics පෙර-අගුළු දැමූ (pre-locked) script එකක් හරහා ක්‍රියාත්මක වේ; සහ (4) ශුන්‍ය හෝ ඍණාත්මක ප්‍රතිඵල සම්පූර්ණයෙන්ම වාර්තා කෙරේ.

**ශ්‍රී ලංකා PDPA අනුකූලතාවය (Sri Lanka PDPA compliance).** 2025 අංක 22 දරන සංශෝධන පනතින් සංශෝධිත **2022 අංක 9 දරන පුද්ගලික දත්ත ආරක්ෂණ පනත (PDPA)** අදියර වශයෙන් බලාත්මක වේ: 2027 ජනවාරි 1 සිට අතිවිශේෂ ගැසට් පත්‍ර අංක 2498/16 මගින් 2–3 වගන්ති, I වන කොටස සහ III වන කොටස බලාත්මක කරන අතර, II, IV සහ VII කොටස් පසු නියෝග මගින් බලාත්මක වීමට නියමිතය (Parliament of Sri Lanka, 2022, 2025; Government of Sri Lanka, 2026). සැහැල්ලු Data Protection Impact Assessment (DPIA) එකක් හරහා පද්ධතිය සම්පූර්ණ පනතට අනාගතාපේක්ෂිතව අනුකූල වේ: data minimisation, ක්ෂණික ඉවත් වීමේ පහසුකම සහිත opt-in outreach, ප්‍රවේශ/මැකීමේ සහාය, `modo.lk` හි පෞද්ගලිකත්ව නිවේදනයේ profiling හෙළිදරව් කිරීම, ගැනුම්කරු-තහවුරු කළ සම්බන්ධ කිරීම (buyer-confirmed linkage) සහ සත්‍යාපනයෙන් පසු salted SHA-256 ලොග් මකා දැමීම.

**පාරිභෝගික ආරක්ෂාව, සාධාරණත්වය සහ හැසිරීම (Consumer protection, fairness and conduct).** ශ්‍රී ලංකාවේ 2003 අංක 9 දරන පාරිභෝගික කටයුතු අධිකාරිය පනතේ 30, 31 සහ 10 වගන්තිවලට අනුකූලව (Parliament of Sri Lanka, 2003), `SV-Guard` උපුටා ගත් මිල/තොග ප්‍රකාශ සජීවී database snapshots වලට එරෙහිව සත්‍යාපනය කරයි, කෘත්‍රිම හිඟයන් (artificial scarcity) තහනම් කරයි, සහ Streamlit ක්‍රියාකරු kill-switch එකක් ඇතුළත් කරයි. ස්ත්‍රී පුරුෂ භාවය, ජනවාර්ගිකත්වය, ආගම සහ delivery district `SafeCOD-TS` වෙතින් බැහැර කර ඇති අතර post-hoc සමානාත්මතා විගණන (equity audits) සිදු කෙරේ. නිල Meta/WhatsApp APIs (පැය 24 කවුළුව) සහ දත්ත කට්ටල බලපත්‍ර පිළිපදිනු ලැබේ. කාර්යය BCS Code of Conduct (BCS, 2022) අනුගමනය කරන අතර, ඕනෑම AI භාෂා සංස්කරණයක් විශ්වවිද්‍යාල නීති යටතේ ප්‍රකාශ කෙරේ.

---

# උපග්‍රන්ථ (Appendices)

**Appendix A — ව්‍යාපෘති ලියාපදිංචි කිරීමේ පෝරමය (Project Registration Form).** අත්සන් කරන ලද CI7000 Project Registration Form එක වෙනම PDF ගොනුවක් ලෙස මෙම යෝජනාව සමඟ භාර දෙනු ලැබේ.
