# Lesson 4.2: Accountability, Algorithmic Auditing, AI Safety & ATE Case Studies (වගවීම, ඇල්ගොරිදම විගණනය, AI ආරක්ෂාව සහ සිද්ධි අධ්‍යයන)

**Module 04: Accountability, Transparency, Explainability (ATE) & AI Safety**  
**Course:** CI7522 — Ethics and Regulation of Artificial Intelligence (MSc in AI)  
**Mapped Lecture Sources:**
- `4_accountability_transparency_explainability.pdf` (Slides 2, 7–9: *Self-Driving Crash Responsibility Poll & ATE Case Studies A, T, E*)
- `4.ATE_Case_Studies.pdf` (Pages 1–3: *Case A: Self-Driving Car Accident, Case T: Social Media Algorithms, Case E: AI Credit Scoring*)
- `CI7522 Week2&3 - Ethical Landscape of AI.pdf` (Slides 14–16: *The Dutch Childcare Scandal, The Many-Hands Problem, Who Audits the Algorithms?*; Slides 24–27: *Issue 5 · Safety: Lessons from Engineering, Generative AI Risk Catalogue, Safety Standards ISO 42001 & NIST AI RMF, and Alan Turing Institute's 6 Harms & FAST Principles*)

---

## 1. හැඳින්වීම: AI පද්ධතියක් අසාර්ථක වූ විට වන්දි ගෙවන්නේ කවුද?

ස්වයංක්‍රීයව ධාවනය වන මෝටර් රථයක් (**Self-Driving Car**) පදිකයෙකුගේ ගැටී ජීවිත හානියක් සිදු වූ විට, හෝ රජයේ සුබසාධන දීමනා පරීක්ෂා කරන AI ඇල්ගොරිදමයක් විසින් අහිංසක පවුල් දස දහස් ගණනක් "වංචනිකයින්" ලෙස හංවඩු ගසා ඔවුන්ගේ නිවාස අහිමි කළ විට, නීතිය ඉදිරියේ වගකීම භාර ගන්නේ කවුද?

AI පද්ධතියක් සිරගත කළ නොහැක; AI පද්ධතියකට දඩ ගැසිය නොහැක. එහෙත් AI සැපයුම් දාමයේ (**AI Supply Chain**) සිටින දත්ත එකතු කරන්නන්, Model Builders, Integrators, සහ Deployers යන සියලු දෙනාම තමන් කළේ කුඩා කොටසක් පමණක් බව පවසමින් වගකීමෙන් කර හරින විට **"The Responsibility Gap (වගකීම් පරතරය)"** නිර්මාණය වේ. මෙම පාඩමෙන් අපි **The Many-Hands Problem**, **Algorithmic Auditing**, **AI Safety & Generative AI Risks**, **ISO/IEC 42001 & NIST AI RMF**, සහ **ATE Case Studies 4ක්** (Dutch Childcare Scandal, Uber Crash, Social Media Algorithms, AI Credit Scoring) සියලුම ආචාරධාර්මික ප්‍රශ්නවලට පිළිතුරු සහිතව ගැඹුරින් සාකච්ඡා කරමු.

![Module 04.2 Overview: Accountability Supply Chains, Dutch Scandal, AI Safety Standards & Turing Harms](images/lesson_4_2_accountability_audits_and_ai_safety.png)

---

## 2. Self-Driving Car Crash Poll & The Many-Hands Problem (`4_accountability...pdf` Slide 2 & Week 2&3 Slide 15)

### 2.1 CI7522 පන්ති කාමර මත විමසුම: "If a self-driving car crashes, who is MOST responsible?" (`4_accountability...pdf` Slide 2)

ස්වයංක්‍රීය මෝටර් රථයක් අනතුරකට ලක් වුවහොත් **වැඩිපුරම වගකිව යුත්තේ කවුද?** යන ප්‍රශ්නයට CI7522 පන්තියේ සිසුන් 18 දෙනෙකු ලබා දුන් ඡන්ද ප්‍රතිඵලය මෙසේය:

| පාර්ශ්වය (Stakeholder Party) | ලැබුණු ඡන්ද ගණන (Votes) | ප්‍රතිශතය (%) | ආචාරධාර්මික සහ නීතිමය තර්කය (Ethical & Legal Rationale) |
| :--- | :---: | :---: | :--- |
| **1. The AI Developer (AI මෘදුකාංග නිර්මාණකරු)** | **10** | **55.6%** | පදිකයා හඳුනා ගැනීමේ සහ තිරිංග ක්‍රියාත්මක කිරීමේ තීරණ ගැනීමේ තර්කනය (Perception & Decision Logic) නිර්මාණය කළේ AI ඉංජිනේරු කණ්ඩායමයි. |
| **2. The Car Manufacturer (මෝටර් රථ නිෂ්පාදකයා)** | **7** | **38.9%** | සංවේදක (Sensors/LiDAR), තිරිංග පද්ධති සහ මෘදුකාංගය එකලස් කර ආරක්ෂිත නිෂ්පාදනයක් ලෙස වෙළඳපොළට නිකුත් කිරීමේ **Product Liability** වගකීම ඇත්තේ නිෂ්පාදකයාටයි. |
| **3. The Car Owner / Human Driver (හිමිකරු / රියදුරු)** | **1** | **5.6%** | හදිසි අවස්ථාවකදී පාලනය අතට ගැනීමට (Human-in-the-loop oversight) බැඳී සිටියද, තත්පර ගණනකදී ස්වයංක්‍රීය දෝෂයක් නිවැරදි කිරීම මිනිසෙකුට අසීරුය. |
| **4. The Regulator (නියාමකයා)** | **0** | **0.0%** | පොදු මාර්ගවල පරීක්ෂණ කිරීමට අවසර දුන්නද, සෘජු ක්‍රියාකාරී වරද සිදු වූයේ පද්ධතිය තුළය. |
| **5. The AI Itself (AI පද්ධතියම)** | **0** | **0.0%** | **වැදගත්ම කරුණ:** AI පද්ධතියකට **Moral Agency (සදාචාරාත්මක කර්තෘත්වය)** හෝ **Legal Personhood (නීතිමය පුද්ගලභාවය)** නොමැත! AI වගකිව යුතු බව පැවසීම මිනිස් නිර්මාණකරුවන්ට ගැලවී යාමට කරන මුලාවකි. |

### 2.2 The Many-Hands Problem & The Responsibility Gap (Week 2&3 Slide 15)

දේශපාලන දාර්ශනික Dennis Thompson (1980) සහ AI ආචාරධර්ම පර්යේෂකයින් (Matthias, 2004; Bovens, 2007) පෙන්වා දෙන පරිදි, නවීන AI පද්ධති ගොඩනැගෙන්නේ ඉතා දිගු සැපයුම් දාමයක් (**Long Supply Chain**) හරහාය:

```mermaid
flowchart LR
    S1["1. Data Collectors<br/>(දත්ත එකතු කරන්නන්)<br/>Scraped/labelled datasets"] --> S2["2. Model Builders<br/>(ආකෘති නිර්මාණකරුවන්)<br/>Foundation / ML model"]
    S2 --> S3["3. Integrators<br/>(පද්ධති ඒකාබද්ධ කරන්නන්)<br/>APIs & enterprise software"]
    S3 --> S4["4. Deployers<br/>(භාවිතයේ යොදවන ආයතන)<br/>Banks, hospitals, police, gov"]
    S4 --> S5["5. Frontline Users<br/>(ඉදිරිපෙළ නිලධාරීන්)<br/>Caseworkers, drivers, clerks"]

    S1 -.-> Gap["⚠️ THE RESPONSIBILITY GAP<br/>(වගකීම් පරතරය)<br/>'Every hand holds a small piece —<br/>harm happens, everyone shrugs!'"]
    S2 -.-> Gap
    S3 -.-> Gap
    S4 -.-> Gap
    S5 -.-> Gap

    style Gap fill:#FEE2E2,stroke:#DC2626,stroke-width:2px,color:#7F1D1D
```

* **ඇයි මෙය ගැටලුවක් වන්නේ?** සෑම අතකම ඇත්තේ මුළු පද්ධතියෙන් ඉතා කුඩා කොටසක් පමණි (*Every hand holds a small piece*). එබැවින් කිසිදු තනි පුද්ගලයෙකුට හෝ ආයතනයකට සමස්ත වගකීම දැනෙන්නේ නැත. හානියක් සිදු වූ විට සියලු දෙනාම උරහිස් හකුළා වගකීමෙන් මග හරියි (*Harm happens, everyone shrugs*). වෘත්තීය වශයෙන් මෙයට **"The Responsibility Gap"** යැයි කියනු ලැබේ.

### 2.3 වගවීම තහවුරු කිරීමේ ව්‍යුහාත්මක විසඳුම් 3 (Three Structural Fixes — Slide 15)

1. **Fix 1 — A Named Owner (නම් කරන ලද වගකිවයුතු හිමිකරුවෙකු පත් කිරීම):**
   - සෑම AI පද්ධතියක් සඳහාම නිශ්චිතව හඳුනාගත හැකි එක් පුද්ගලයෙකු හෝ කාර්යාලයක් (**One identifiable person or office per system**) නීත්‍යානුකූලව වගකීම භාර ගැනීමට නම් කළ යුතුය.
2. **Fix 2 — An Audit Trail (වෙනස් කළ නොහැකි විගණන සටහන් පවත්වා ගැනීම):**
   - පද්ධතිය කුමක් කළේද, කවදාද, සහ කුමන හේතුවක්/ලකුණක් මතද යන්න පිළිබඳව ස්වයංක්‍රීය ලොග් සටහන් (**Logs of what the system did, when, and why**) තබා ගත යුතුය (EU AI Act Article 12 මගින්ද මෙය අනිවාර්ය කර ඇත).
3. **Fix 3 — Algorithmic Impact Assessments (AIAs - දියත් කිරීමට පෙර බලපෑම් තක්සේරු කිරීම):**
   - පද්ධතිය වෙළඳපොළට හෝ මහජනතාව වෙත නිකුත් කිරීමට **පෙර (BEFORE launch)** ඉන් සිදුවිය හැකි හානි පරීක්ෂා කිරීම.
   - **සැබෑ ලෝකයේ උදාහරණ:** කැනඩාවේ රජයේ **Directive on Automated Decision-Making (Canada)** සහ **US Federal Agencies** මගින් අනිවාර්ය කර ඇති Pre-launch Impact Assessments.

---

## 3. Who Audits the Algorithms? ඇල්ගොරිදම විගණනය කරන්නේ කවුද? (Week 2&3 Slide 16)

> [!TIP]
> **🔗 Prerequisite Deep-Dive (පූර්ව දැනුම සඳහා):**
> විගණනයකදී (Algorithmic Audit) භාවිතා වන **Confusion Matrix (FPR, FNR, PPV)** සහ **SHAP / Counterfactual** පරීක්ෂණ ගණිතමය වශයෙන් සිදු කරන ආකාරය සඳහා අපගේ Dependency පාඩම් බලන්න:  
> 👉 [`01_Conditional_Probability_and_Confusion_Matrices_in_AI.md`](../dependencies/Dep_02_Confusion_Matrix_and_Mathematical_Fairness_Metrics/01_Conditional_Probability_and_Confusion_Matrices_in_AI.md)  
> 👉 [`02_Local_Surrogate_Models_LIME_and_Game_Theory_SHAP.md`](../dependencies/Dep_03_Explainable_AI_LIME_SHAP_and_Counterfactuals/02_Local_Surrogate_Models_LIME_and_Game_Theory_SHAP.md)

| විගණන වර්ගය (Audit Type) | එය ක්‍රියාත්මක වන ආකාරය (How It Works) | වාසි (Strengths) | ප්‍රධාන දුර්වලතා (Critical Weaknesses) |
| :--- | :--- | :--- | :--- |
| **1. First-Party Audit (අභ්‍යන්තර ස්වයං-විගණනය)** | AI පද්ධතිය නිර්මාණය කළ සමාගමම තමන්ගේ පද්ධතිය පරීක්ෂා කර ගනී (*The builder checks itself*). | ලාභදායී වේ (Cheap), වේගවත් වේ (Fast), සහ අභ්‍යන්තර දත්ත/කේත සඳහා සම්පූර්ණ ප්‍රවේශය ඇත. | **Motivated Reasoning (පක්ෂග්‍රාහී සාධාරණීකරණය):** තමන්ගේම නිෂ්පාදනයේ බරපතල දෝෂ සැඟවීමට හෝ වාසිදායක Fairness Metric එකක් පමණක් තෝරා ගැනීමට වැඩි නැඹුරුවක් ඇත (උදා: COMPAS හි Northpointe සමාගම). |
| **2. Third-Party Audit (ස්වාධීන බාහිර විගණනය)** | සමාගමෙන් ස්වාධීන වූ බාහිර විශේෂඥයින් (Independent experts) විසින් පද්ධතියට සැබෑ ප්‍රවේශයක් සහිතව පරීක්ෂා කරයි. | **The Gold Standard (රන් ප්‍රමිතිය):** අපක්ෂපාතී සහ විශ්වාසදායක ප්‍රතිඵල ලබා දෙයි. | නීතියෙන් අනිවාර්ය කර ඇත්තේ ඉතා කලාතුරකිනි (*Rarely required*). එසේම **The Access Problem:** විගණනය සඳහා Models, Data සහ Logs අවශ්‍ය වුවද සමාගම් **Trade Secrets (වෙළඳ රහස්)** පවසමින් ප්‍රවේශය අවහිර කරයි. |
| **3. Regulatory Inspection (නියාමන පරීක්ෂාව — EU AI Act)** | රාජ්‍ය නියාමන ආයතන (Market Surveillance Authorities / AI Office) විසින් නීතිමය බලතල යටතේ සිදු කරන පරීක්ෂාව. | **Teeth (දත් සහිත නීතිමය බලය):** High-Risk පද්ධතිවල කේත, දත්ත සහ ලොග් සටහන් පරීක්ෂා කිරීමට සහ පරීක්ෂණ (Testing) කිරීමට නියාමකයින්ට නීතිමය බලය ඇත. | නියාමන ආයතනවලට තාක්ෂණික විශේෂඥතාව සහ මානව සම්පත් හිඟ වීම. |

* **රාජ්‍ය අංශයේ අනිවාර්ය වගකීම (Public Sector Duty — Slide 16):** රාජ්‍ය ආයතනයක් ගන්නා සෑම තීරණයක්ම අභියාචනයකට ඔරොත්තු දිය යුතුය (**Decisions must survive an appeal**) — එනම් තීරණයට අදාළ හේතු ලිඛිතව වාර්තා වී තිබිය යුතු අතර, ඒවා අධිකරණයකට හෝ පුරවැසියාට ඉදිරිපත් කළ හැකි නිලධාරියෙකු සිටිය යුතුය.

---

## 4. Issue 5 · AI Safety: Lessons from Engineering & Generative AI Risks (Week 2&3 Slides 24–27)

### 4.1 ඉංජිනේරු ක්ෂේත්‍රයෙන් උගත යුතු පාඩම් (Safety: Lessons from Engineering — Slide 24)

සාම්ප්‍රදායික අවදානම් සහිත කර්මාන්ත සහ වත්මන් AI කර්මාන්තය අතර ආරක්ෂණ සංස්කෘතියේ (Safety Culture) පවතින දැවැන්ත පරතරය Slide 24 මගින් මෙසේ සංසන්දනය කරයි:

* **Aviation (ගුවන් සේවා කර්මාන්තය):** සෑම ගුවන් අනතුරක්ම ස්වාධීනව විමර්ශනය කෙරේ (Every crash investigated), හේතු ප්‍රසිද්ධියට පත් කෙරේ (Causes published), සහ ලොව පුරා සියලුම ගුවන් සමාගම්වලට නිවැරදි කිරීම් අනිවාර්ය කෙරේ (Fixes mandated worldwide). අනාරක්ෂිත ගුවන් යානා මාදිලියක් (උදා: Boeing 737 MAX) වහාම ගොඩබැස්වීමට (**Ground a plane**) නියාමකයින්ට බලය ඇත.
* **Medical Devices (වෛද්‍ය උපකරණ සහ ඖෂධ):** වෙළඳපොළට නිකුත් කිරීමට පෙර වසර ගණනාවක සායනික පරීක්ෂණ (**Years of clinical trials before approval**) සහ අනුමැතියෙන් පසු අඛණ්ඩ පසු-වෙළඳපොළ නිරීක්ෂණය (**Monitoring after**) සිදු කෙරේ.
* **AI Today (වත්මන් AI කර්මාන්තය):** *"Released fast, patched later, incidents rarely investigated in public."* — ඉක්මනින් නිකුත් කර පසුව දෝෂ නිවැරදි කිරීමේ සංස්කෘතියක් පවතී. Self-driving මෝටර් රථ නිසි ලෙස සූදානම් වීමටත් පෙර පොදු මාර්ගවල මහජනතාව මැද පරීක්ෂා කරන ලදී.
  > **🚨 The Structural Question (Slide 24):** *"Who can ground an AI model the way aviation grounds a plane? Today, nobody."* (ගුවන් සේවා අධිකාරියක් අනාරක්ෂිත ගුවන් යානයක් ගොඩබස්වන්නා සේ, අනාරක්ෂිත AI ආකෘතියක් ක්‍රියා විරහිත කිරීමට අද බලය ඇත්තේ කාටද? අද වන විට කිසිවෙකුට එවැනි ගෝලීය බලයක් නැත).

### 4.2 The New Risk Catalogue: Generative AI & Frontier Risks (Slide 25)

Generative AI සහ Large Language Models (LLMs) සමඟ අලුතින්ම මතු වූ අවදානම් නාමාවලිය:

1. **Hallucination (මුළා සහගත අසත්‍ය තොරතුරු නිර්මාණය):**
   - ඉතා චතුර, විශ්වාසවන්ත බසින් ඉදිරිපත් කරන අසත්‍ය තොරතුරු (*Fluent, confident falsehoods*). නීතිඥයින් විසින් ChatGPT මගින් උත්පාදනය කළ **ව්‍යාජ නඩු තීන්දු උපුටා දැක්වීම් (Fake legal citations)** සැබෑ විනිසුරුවරුන් ඉදිරියට පවා ගෙන ගොස් දඬුවම් ලබා ඇත (උදා: *Mata v. Avianca, 2023*).
2. **Jailbreaks & Prompt Injection (ආරක්ෂක වැටවල් බිඳ දැමීම):**
   - පරිශීලකයින් විසින් සූක්ෂම උපදෙස් (Adversarial prompts) ලබා දෙමින් AI පද්ධතියේ ආරක්ෂක සීමාවන් (**Safety guardrails**) මග හැර හානිකර දේ ලබා ගැනීම.
3. **Misuse at Scale (මහා පරිමාණ අවභාවිතය):**
   - ස්වයංක්‍රීය වංචා පිටපත් (Fraud scripts), අසත්‍ය තොරතුරු කම්හල් (Disinformation factories), සහ හඬ/රූප අනුකරණය (Impersonation) දැන් ඕනෑම අයෙකුට ඉතා අඩු මුදලකට මහා පරිමාණයෙන් කළ හැකිය.
4. **Frontier Risks (Cyber & Bio Misuse):**
   - ස්වයංක්‍රීය සයිබර් ප්‍රහාර (Cyber-offence) හෝ ජৈව අවි නිර්මාණය (Biological misuse) වැනි ඉදිරිපෙළ අවදානම් — ප්‍රධාන AI විද්‍යාගාර දැන් ආකෘති නිකුත් කිරීමට පෙර මෙම භයානක හැකියාවන් පරීක්ෂා කරයි.
5. **Red-Teaming & Pre-Release Evaluations:**
   - ආකෘතියක් නිකුත් කිරීමට පෙර මුදල් ගෙවා යොදවන ලද ප්‍රහාරකයින් (**Paid attackers / Red-teamers**) ලවා එහි දුර්වලතා සෙවීම; එක්සත් රාජධානියේ **UK AI Security Institute (AISI)** විසින් Frontier Models ඇගයීමට ලක් කරයි.

### 4.3 The Standards Arriving Late: ISO/IEC 42001 & NIST AI RMF (Slide 26)

AI ආරක්ෂාව යනු හුදු පොරොන්දු නොව, ලේඛනගත කළ, නැවත නැවත පරීක්ෂා කළ හැකි ක්‍රියාවලීන්ය (**Safety = processes, not promises — documented, repeatable, checkable**):

```mermaid
flowchart LR
    subgraph NIST["🇺🇸 NIST AI Risk Management Framework (2023)"]
        G["1. GOVERN<br/>(පාලන සංස්කෘතිය සහ වගවීම)"] --> M1["2. MAP<br/>(සන්දර්භය සහ අවදානම් හඳුනාගැනීම)"]
        M1 --> M2["3. MEASURE<br/>(ප්‍රමාණාත්මකව අවදානම් මැනීම)"]
        M2 --> M3["4. MANAGE<br/>(අවදානම් පාලනය සහ ප්‍රතිචාර දැක්වීම)"]
        M3 --> G
    end

    ISO["🌐 ISO/IEC 42001 (2023)<br/>First AI Management System Standard<br/>('ISO 9001 for AI')"]
    EU["🇪🇺 EU AI Act High-Risk Duties<br/>Mandatory testing, logging,<br/>incident reports & human oversight"]

    style G fill:#DBEAFE,stroke:#1D4ED8
    style M1 fill:#FEF3C7,stroke:#B45309
    style M2 fill:#F3E8FF,stroke:#6D28D9
    style M3 fill:#DCFCE7,stroke:#15803D
```

* **ISO/IEC 42001 (2023):** AI සඳහා හඳුන්වා දුන් ලොව ප්‍රථම කළමනාකරණ පද්ධති ප්‍රමිතියයි (**"ISO 9001 for AI"**). ආයතනයක් තුළ AI පාලනය, අවදානම් තක්සේරුව සහ අඛණ්ඩ වැඩිදියුණු කිරීම සහතික කරයි.
* **NIST AI Risk Management Framework (US, 2023):** ප්‍රධාන කාර්යයන් 4කින් සමන්විත වේ: **Govern · Map · Measure · Manage**.
* **EU AI Act:** High-Risk පද්ධති සඳහා නීතිමය ආරක්ෂණ වගකීම් පනවයි — **Testing (පරීක්ෂා කිරීම)**, **Logging (ලොග් තබා ගැනීම)**, **Incident Reports (බරපතල සිදුවීම් වාර්තා කිරීම)**, සහ **Human Oversight (මිනිස් අධීක්ෂණය)**.

### 4.4 The Ethical Landscape on One Page: Alan Turing Institute's 6 Harms & FAST Principles (Slide 27)

Alan Turing Institute හි මූලික කියවීම් මගින් හඳුන්වා දෙන **හානි 6 (Six Harms)** සහ **FAST (+Safety) මූලධර්ම** සමස්ත CI7522 පාඨමාලාව සමඟ මෙසේ පෙළගැසේ:

1. **Bias & Discrimination (පක්ෂග්‍රාහීත්වය සහ වෙනස්කම් කිරීම)** — Week 2&3 Slides 4–9 (Module 02).
2. **Loss of Autonomy (ස්වාධීනත්වය අහිමි වීම)** — Week 2&3 Slides 10–13 (Module 04).
3. **Unexplainable Outcomes (පැහැදිලි කළ නොහැකි ප්‍රතිඵල)** — Week 2&3 Slides 10–13 (Module 04).
4. **Invasions of Privacy (පෞද්ගලිකත්වය ආක්‍රමණය කිරීම)** — Week 2&3 Slides 17–22 (Module 03).
5. **Unreliable, Unsafe Outcomes (අවිශ්වාසදායක සහ අනාරක්ෂිත ප්‍රතිඵල)** — Week 2&3 Slides 23–25 (Module 04).
6. **Fraying Social Connection (සමාජ සබඳතා බිඳ වැටීම)** — Generative AI, Week 9.

* **Turing Core Principles (FAST + Safety):** **F**airness · **A**ccountability · **S**ustainability · **T**ransparency (+ **Safety**).

---

## 5. Four Deep-Dive ATE Case Studies (සිද්ධි අධ්‍යයන 4 සහ සියලුම ආචාරධාර්මික ප්‍රශ්නවලට පිළිතුරු)

### Case Study 1: The Dutch Childcare Benefits Scandal (*Toeslagenaffaire*, 2004–2021) (Week 2&3 Slide 14)

* **පසුබිම (Context):** 2004 සිට 2019 දක්වා නෙදර්ලන්ත බදු සහ රේගු පරිපාලනය විසින් ළමා සුබසාධන දීමනා (Childcare-benefit claims) ඉල්ලුම්පත් අතරින් "සැක සහිත (Suspicious)" ඉල්ලුම්පත් හඳුනා ගැනීමට **Self-learning algorithm** එකක් භාවිතා කරන ලදී.
* **The Self-Reinforcing Feedback Loop (ස්වයං-ශක්තිමත් වන සැකයේ චක්‍රය):**
  $$\text{Algorithm Flags Claim} \longrightarrow \text{Aggressive Investigation} \longrightarrow \text{Minor Admin Error Found as 'Proof'} \longrightarrow \text{System Teaches Itself Deeper Suspicion}$$
* **මානුෂීය සහ දේශපාලනික ප්‍රතිවිපාක (Consequences):**
  - පවුල් දස දහස් ගණනකට (Tens of thousands of families) අසත්‍ය ලෙස වංචා චෝදනා එල්ල විය — විශේෂයෙන්ම **ද්විත්ව පුරවැසිභාවය හිමි (Dual-nationality)** සහ **සුළුතර ජන කොටස්වල (Minority families)** පවුල්වලට මෙය දරුණු ලෙස බලපෑවේය (ද්විත්ව පුරවැසිභාවය Risk Indicator එකක් ලෙස ඇල්ගොරිදමයට ලබා දී තිබුණි).
  - සුබසාධන දීමනා නතර කරන ලදී, යුරෝ දස දහස් ගණනක ආපසු ගෙවීමේ ණය උගුල්වලට පවුල් ඇද දමන ලදී, නිවාස අහිමි විය, සහ දරුවන් දහස් ගණනක් දෙමාපියන්ගෙන් වෙන් කර රාජ්‍ය භාරයට (Foster care) ගන්නා ලදී.
  - **2021 ජනවාරි:** පාර්ලිමේන්තු පරීක්ෂණ වාර්තාවෙන් පසු අගමැති Mark Rutte ඇතුළු **මුළු නෙදර්ලන්ත කැබිනට් මණ්ඩලයම ඉල්ලා අස්විය** — ඇල්ගොරිදමයක් නිසා ප්‍රජාතන්ත්‍රවාදී රජයක් බිඳ වැටුණි!
* **පාර්ලිමේන්තු පරීක්ෂණයේ නිගමනය සහ පාඩම (Slide 14):** වෙනස්කම් කිරීම (Discrimination) පද්ධතියේම කොටසක් බවට පත්ව තිබුණි; සාක්ෂි විමසීම (Evidence), අභියාචනා අයිතිය (Appeal), සහ සමානුපාතිකත්වය (Proportionality) සම්පූර්ණයෙන්ම මග හැර තිබුණි.
  > **📌 Core Lesson:** *"An accountability failure is a democracy failure — not a technical bug."* (වගවීම බිඳ වැටීම යනු හුදු තාක්ෂණික දෝෂයක් නොව, ප්‍රජාතන්ත්‍රවාදයේ බිඳ වැටීමකි).

---

### Case Study 2 (Case A): Self-Driving Car Accident — 2018 Uber Tempe Crash (`4.ATE_Case_Studies.pdf` Page 1)

* **සන්දර්භය (Context):** 2018 මාර්තු මාසයේදී ඇරිසෝනාහි Tempe නගරයේදී Uber සමාගමේ ස්වයංක්‍රීය පරීක්ෂණ මෝටර් රථයක් (Volvo XC90) රාත්‍රී කාලයේ බයිසිකලයක් තල්ලු කරමින් පාර මාරු වූ **Elaine Herzberg** නමැති පදික කාන්තාවගේ ගැටී ඇය ජීවිතක්ෂයට පත් විය.
* **ආචාරධාර්මික ප්‍රශ්න සහ ව්‍යුහගත පිළිතුරු (Ethical Questions & Answers):**
  1. ***Q1: Who should be held accountable when AI-driven cars cause harm: the human driver, the manufacturer, the AI developers, or regulators?***
     - **A1:** මෙහිදී සෑම පාර්ශ්වයකම අසාර්ථකත්වයක් දක්නට ලැබේ:
       - **AI Developers (Uber ATG):** ගැටීමට තත්පර 5.6කට පෙර සංවේදක මගින් ඇයව හඳුනා ගත්තද, පද්ධතිය ඇයව "Unknown object -> Vehicle -> Bicycle" ලෙස මාරුවෙන් මාරුවට වර්ගීකරණය කරමින් ගමන් පථය නැවත නැවත ගණනය කළ අතර, False Positives අඩු කිරීම සඳහා ස්වයංක්‍රීය හදිසි තිරිංග (Emergency braking) ක්‍රියා විරහිත කර තිබුණි!
       - **Car Manufacturer (Volvo):** මෝටර් රථයේ තිබූ ආරක්ෂිත කර්මාන්තශාලා තිරිංග පද්ධතිය (Factory collision avoidance) Uber පරීක්ෂණ මෘදුකාංගය ක්‍රියාත්මක වන විට අක්‍රිය වන ලෙස සකසා තිබුණි.
       - **Human Backup Driver (Rafaela Vasquez):** හදිසි අවස්ථාවකදී පාලනය ගැනීමට සිටි ආරක්ෂක රියදුරිය අනතුර සිදුවන මොහොතේ තම දුරකථනයෙන් රූපවාහිනී වැඩසටහනක් නරඹමින් සිටියාය (Automation Complacency).
       - **Regulators (Arizona State):** දැඩි ආරක්ෂණ ප්‍රමිතීන් හෝ පූර්ව පරීක්ෂාවකින් තොරව පොදු මාර්ගවල පරීක්ෂණ කිරීමට අවසර ලබා දී තිබුණි.
  2. ***Q2: Can accountability be shared, or must one party bear the primary responsibility?***
     - **A2:** සදාචාරාත්මක සහ නියාමන වශයෙන් වගකීම **බෙදා ගත හැකි (Shared / Distributed Accountability)** වුවද, වින්දිතයින්ට වන්දි ලබා ගැනීම සහ ආරක්ෂාව තහවුරු කිරීම සඳහා **ප්‍රාථමික නීතිමය වගකීම (Primary Strict Liability)** පද්ධතිය මහජන මාර්ගයට මුදා හරින **Deployer / Manufacturer (Uber)** විසින් දැරිය යුතුය. ආරක්ෂක රියදුරා "Moral Crumple Zone" එකක් (සමාගමේ මෘදුකාංග දෝෂවල වරද පැටවෙන දඩමීමෙකු) බවට පත් නොකළ යුතුය (UK *Automated Vehicles Act 2024* මගින්ද ස්වයංක්‍රීය මාදිලියේදී රියදුරා නිදහස් කර Authorised Self-Driving Entity වෙත වගකීම පවරයි).
  3. ***Q3: Should explainability (understanding why the system failed) be a legal requirement for AI deployed in safety-critical environments?***
     - **A3:** **ඔව්, අනිවාර්යයෙන්ම නීතිමය අවශ්‍යතාවයක් විය යුතුය.** ගුවන් යානයක Black Box Flight Recorder එකක් මෙන්, ජීවිත අවදානමක් සහිත (**Safety-critical**) පරිසරවල ක්‍රියාත්මක වන සෑම AI පද්ධතියකම සංවේදක ආදාන, වර්ගීකරණ සම්භාවිතාවන් සහ තීරණ ලොග් (Audit Trails) පශ්චාත්-අනතුරු විමර්ශන (Root-cause investigation) සඳහා පැහැදිලිව අර්ථකථනය කළ හැකි විය යුතුය.

---

### Case Study 3 (Case T): Social Media Recommendation Algorithms — Meta, YouTube, TikTok (`4.ATE_Case_Studies.pdf` Page 2)

* **සන්දර්භය (Context):** Meta (Facebook/Instagram), YouTube, සහ TikTok හි නිර්දේශ ඇල්ගොරිදම (**Recommendation Engines**) පරිශීලක අවධානය (Engagement / Watch-time) උපරිම කිරීම සඳහා අසත්‍ය තොරතුරු (Misinformation), වෛරී ප්‍රකාශ හෝ හානිකර අන්තර්ගතයන් (Harmful content — උදා: යොවුන් වියේ දරුවන්ට ස්වයං-හානි වීඩියෝ) ප්‍රවර්ධනය කරන බවට චෝදනා එල්ල වේ.
* **ආචාරධාර්මික ප්‍රශ්න සහ ව්‍යුහගත පිළිතුරු (Ethical Questions & Answers):**
  1. ***Q1: Should companies disclose how recommendation systems work?***
     - **A1:** සමාගම් විසින් තම නිර්දේශ පද්ධතිවල ප්‍රධාන සාධක, Ranking Parameters සහ Engagement Weights පිළිබඳව **අර්ථවත් විනිවිදභාවයක් (Systemic Transparency)** මහජනතාවට සහ ස්වාධීන පර්යේෂකයින්ට ලබා දිය යුතුය (EU Digital Services Act - DSA යටතේ මෙය අනිවාර්ය කර ඇත). කෙසේ වෙතත්, Spammers සහ Disinformation ජාවාරම්කරුවන් විසින් ඇල්ගොරිදමය **Gaming** කිරීම වැළැක්වීම සඳහා සම්පූර්ණ Source Code එක මහජනයාට විවෘත කරනවා වෙනුවට, **Vetted Independent Auditors** සහ **Regulators** වෙත සම්පූර්ණ තාක්ෂණික ප්‍රවේශය ලබා දිය යුතුය.
  2. ***Q2: Who is accountable for harm caused by misinformation spread (platforms, users, regulators)?***
     - **A2:** මෙහිදී **ස්තරගත වගවීමක් (Layered Accountability)** ක්‍රියාත්මක වේ:
       - **Users / Content Creators:** නීතිවිරෝධී හෝ ද්වේෂසහගත අසත්‍ය තොරතුරු නිර්මාණය කිරීමේ මූලික වගකීම දරයි.
       - **Platforms (Meta, YouTube, TikTok):** අන්තර්ගතය නිර්මාණය නොකළද, එය මිලියන ගණනක් වෙත **ඇල්ගොරිදම මගින් ප්‍රවර්ධනය කිරීමේ (Algorithmic Amplification)** සහ ඉන් වෙළඳ දැන්වීම් ආදායම් ඉපැයීමේ සෘජු වගකීම දරයි.
       - **Regulators:** ආරක්ෂණ ප්‍රමිතීන් (Duty of Care) පැනවීමේ සහ Algorithmic Risk Audits බලාත්මක කිරීමේ වගකීම දරයි.
  3. ***Q3: What level of explainability is meaningful for everyday users scrolling feeds?***
     - **A3:** සාමාන්‍ය පරිශීලකයෙකුට Neural Network Weights පෙන්වීම නිෂ්ඵලය (**Over-explaining**). ඒ වෙනුවට: (1) *"Why am I seeing this post?"* (උදා: ඔබ අනුගමනය කරන පිටු, ඔබේ වයස් කාණ්ඩය හෝ ඔබ පෙර නැරඹූ වීඩියෝ නිසා) යන්න සරල බසින් පෙන්වීම, සහ (2) **User Agency / Control:** පරිශීලකයාට නිශ්චිත මාතෘකා ඉවත් කිරීමට (Reset/Mute topics) හෝ ඇල්ගොරිදමික පෙරහන් රහිත කාලානුරූපී පෝෂණයක් (**Chronological Feed**) තෝරා ගැනීමට හැකියාව ලබා දීම අර්ථවත් Explainability වේ.

---

### Case Study 4 (Case E): AI Credit Scoring (`4.ATE_Case_Studies.pdf` Page 3)

* **සන්දර්භය (Context):** මූල්‍ය ආයතන විසින් පුද්ගලයින්ගේ ණය යෝග්‍යතාවය (**Creditworthiness**) තීරණය කිරීමට පාරදෘශ්‍ය නොවන (**Opaque / Black-Box**) AI ආකෘති භාවිතා කරයි. බොහෝ විට ණය ප්‍රතික්ෂේප කිරීම් සිදු වන්නේ කිසිදු අර්ථවත් පැහැදිලි කිරීමකින් තොරවය.
* **ආචාරධාර්මික ප්‍රශ්න සහ ව්‍යුහගත පිළිතුරු (Ethical Questions & Answers):**
  1. ***Q1: Is it ethical to deny a loan without providing reasons?***
     - **A1:** **නැත, එය ආචාරධාර්මිකව වැරදිය.**
       - **Deontological & Rights-Based Perspective:** නිවාස හෝ ව්‍යාපාර ණයක් වැනි ජීවිතයට තීරණාත්මක බලපෑමක් කරන තීරණයකදී හේතු නොදන්වා ප්‍රතික්ෂේප කිරීම පුද්ගලයාගේ ස්වාධීනත්වයට (**Autonomy**), ගරුත්වයට (**Dignity**) සහ අභියාචනා කිරීමේ අයිතියට (**Due Process**) කරන හානියකි.
       - **Justice as Fairness (Rawls):** හේතු නොදැක්වීම මගින් ඓතිහාසික හෝ Proxy වෙනස්කම් කිරීම් (උදා: Postcode bias) සැඟවී යාමට ඉඩ සැලසේ.
  2. ***Q2: Should regulators mandate "right to explanation" for automated financial decisions?***
     - **A2:** **ඔව්.** මූල්‍ය සේවා යනු ඉහළ අවදානම් ක්ෂේත්‍රයකි (**EU AI Act Annex III Point 5(b)** යටතේ AI Credit Scoring යනු **High-Risk AI** පද්ධතියකි; එසේම **GDPR Article 22** සහ **CJEU SCHUFA 2023** තීන්දුව මගින්ද එය ආවරණය වේ). එබැවින් ස්වයංක්‍රීය මූල්‍ය තීරණ සඳහා පැහැදිලි හේතු දැක්වීම, මිනිස් මැදිහත්වීමක් ඉල්ලා සිටීම සහ තීරණය අභියෝගයට ලක් කිරීම නීතියෙන් අනිවාර්ය කළ යුතුය.
  3. ***Q3: How can explainability be balanced with protecting proprietary trade secrets?***
     - **A3:** සමාගමේ මුළු Source Code එක හෝ Neural Network Weights ප්‍රසිද්ධ नොකර (**Protecting Trade Secrets**), පහත ක්‍රම මගින් මෙම සමතුලිතතාවය (Balance) ඇති කළ හැකිය:
       - **Counterfactual Explanations (ප්‍රති-සත්‍ය පැහැදිලි කිරීම්):** පරිශීලකයාට අභ්‍යන්තර සූත්‍රය නොපෙන්වා, *"ඔබේ ණය අනුමත වීමට නම් ඔබේ ආදායම 10%කින් වැඩි විය යුතුය හෝ පවතින ණය £1,200කින් අඩු කළ යුතුය"* වැනි **Actionable Recourse** ලබා දීම.
       - **Tiered Access (ස්තරගත ප්‍රවේශය):** මහජනතාවට Local Reasons / Counterfactuals ලබා දෙන අතරම, රහස්‍යභාවය ආරක්ෂා කිරීමේ ගිවිසුම් (NDAs / Statutory Confidentiality) යටතේ **නියාමකයින්ට (FCA/ICO) සහ ස්වාධීන විගණකවරුන්ට (3rd-Party Auditors)** සම්පූර්ණ ආකෘතිය පරීක්ෂා කිරීමට ඉඩ ලබා දීම.

---

## 🛠️ 6. Practical Task / Hands-On Exercise (ප්‍රායෝගික අභ්‍යාසය)

### අභ්‍යාසය: Dutch Childcare Scandal Feedback Loop Simulation & Pre-Launch Algorithmic Impact Assessment (AIA) Audit

පහත Python කේතය මගින් **Dutch Childcare Scandal (*Toeslagenaffaire*)** හි සිදු වූ **Self-Reinforcing Suspicion Feedback Loop** එක අනුකරණය (Simulate) කර, **Fix 2 (Audit Trail)** සහ **Fix 3 (Pre-Launch Algorithmic Impact Assessment)** මගින් එය වළක්වා ගන්නා ආකාරය පෙන්වයි.

```python
import numpy as np

np.random.seed(42)
n_families = 2000
# 20% minority/dual-nationality families (Group 1), 80% majority families (Group 0)
group = np.random.choice([0, 1], size=n_families, p=[0.80, 0.20])

# True fraud rate is identical (2%) across both groups!
true_fraud = np.random.binomial(1, 0.02, size=n_families)
# Minor innocent administrative paperwork errors occur equally (15%) in both groups
admin_error = np.random.binomial(1, 0.15, size=n_families)

# Initial historical bias weight against dual-nationality (Group 1)
w_group = 0.25

print("=== SIMULATION: SELF-REINFORCING FEEDBACK LOOP (Dutch Scandal Slide 14) ===")
for year in range(1, 6):
    # Risk score includes biased group indicator
    risk_score = 0.30 * admin_error + w_group * group + np.random.normal(0, 0.1, n_families)
    # Top 10% flagged for aggressive investigation
    threshold = np.percentile(risk_score, 90)
    flagged = (risk_score >= threshold)
    
    # Feedback loop: Investigators treat minor admin errors among flagged families as 'confirmed fraud'
    pseudo_proof = flagged & ((true_fraud == 1) | (admin_error == 1))
    flagged_minority_share = group[flagged].mean() * 100
    
    print(f"Year {year}: Minority Share of Flagged Families = {flagged_minority_share:5.1f}% (Population Share = 20.0%) | w_group = {w_group:.2f}")
    # Self-learning model increases weight on Group 1 based on biased 'proof'!
    w_group += 0.12 * (group[pseudo_proof].mean() - 0.20)

print("\n=== PRE-LAUNCH ALGORITHMIC IMPACT ASSESSMENT (AIA) CHECK ===")
disparate_impact_ratio = (flagged[group == 1].mean()) / (flagged[group == 0].mean())
print(f"Flag Rate (Minority Group 1): {flagged[group == 1].mean()*100:.1f}%")
print(f"Flag Rate (Majority Group 0): {flagged[group == 0].mean()*100:.1f}%")
print(f"Disparity Ratio: {disparate_impact_ratio:.2f}x -> CRITICAL FAIL! System BLOCKED from deployment before launch.")
```

---

## 📝 7. Exam Revision Cheat Sheet (විභාග පුනරීක්ෂණ කෙටි සටහන)

> [!IMPORTANT]
> **විභාගයට අනිවාර්යයෙන්ම මතක තබා ගත යුතු කරුණු (High-Yield Exam Takeaways):**
> 1. **Self-Driving Crash Poll (`4_accountability...pdf` Slide 2):** AI Developer (10 votes), Car Manufacturer (7 votes), Car Owner (1 vote), Regulator (0), AI Itself (0 — AI has no moral agency or legal personhood).
> 2. **The Many-Hands Problem & 3 Structural Fixes (Week 2&3 Slide 15):** Long supply chains (data collectors -> model builders -> integrators -> deployers -> frontline users) create the **Responsibility Gap**. Fixes: **(1) Named Owner**, **(2) Immutable Audit Trail**, **(3) Pre-launch Algorithmic Impact Assessments (AIAs)**.
> 3. **Algorithmic Auditing (Slide 16):** **First-Party Audit** (internal, cheap/fast, prone to motivated reasoning) vs. **Third-Party Audit** (independent gold standard, blocked by trade-secret claims) vs. **EU AI Act Regulatory Inspection** (legal teeth for high-risk systems).
> 4. **Dutch Childcare Scandal (*Toeslagenaffaire*, 2004–2021) (Slide 14):** Self-learning fraud algorithm + feedback loop (flags -> investigations -> "proof") ruined tens of thousands of dual-nationality/minority families -> Dutch Cabinet resigned in Jan 2021 (*"An accountability failure is a democracy failure — not a technical bug"*).
> 5. **AI Safety & Standards (Slides 24–27):** Aviation/Medical safety vs. AI ("nobody can ground an AI model"); GenAI risks (**Hallucinations**, **Jailbreaks**, **Misuse at scale**, **Frontier Bio/Cyber risks**, **Red-Teaming / UK AISI**); **ISO/IEC 42001 (2023)** ("ISO 9001 for AI"); **NIST AI RMF (2023)** (*Govern · Map · Measure · Manage*); **Alan Turing Institute's 6 Harms & FAST (+Safety) Principles**.
> 6. **ATE Case Studies (`4.ATE_Case_Studies.pdf`):** **Case A (Uber 2018 Crash)**, **Case T (Social Media Recommendation Amplification)**, and **Case E (Opaque AI Credit Scoring vs. Trade Secrets)**.
