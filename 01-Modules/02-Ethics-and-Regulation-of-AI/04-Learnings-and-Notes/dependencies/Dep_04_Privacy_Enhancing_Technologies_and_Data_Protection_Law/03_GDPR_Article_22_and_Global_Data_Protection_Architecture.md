# Dep 04 - Lesson 03: GDPR Article 22 & Global Data Protection Architecture (GDPR 22 වන වගන්තිය, ශ්‍රී ලංකාවේ PDPA පනත සහ ස්වයංක්‍රීය තීරණ ගැනීමේ නීතිය)

> [!TIP]
> **🔗 Bidirectional Module Link (ආපසු ප්‍රධාන පාඩමට):**
> මෙම Zero-to-Hero Dependency පාඩම **CI7522: Ethics and Regulation of AI** පාඨමාලාවේ **Module 03**, **Module 04**, සහ **Module 06 (Ofqual 2020 Case Study)** සඳහා අත්‍යවශ්‍ය නීතිමය සහ තාක්ෂණික පදනම සපයයි:
> - [Lesson 3.1: Privacy Foundations, Data Ethics & Data Protection Laws](../../Module_03_Privacy_and_Data_Protection_in_AI/Lesson_3.1_Privacy_Foundations_Data_Ethics_and_Data_Protection_Laws.md)
> - [Lesson 3.2: Privacy Tensions, PETs & Surveillance Case Studies](../../Module_03_Privacy_and_Data_Protection_in_AI/Lesson_3.2_Privacy_Tensions_PETs_and_Surveillance_Case_Studies.md)
> - [Lesson 4.1: Transparency, Explainable AI (XAI) & The Right to Explanation](../../Module_04_Accountability_Transparency_Explainability_and_Safety/Lesson_4.1_Transparency_Explainable_AI_and_Right_to_Explanation.md)
> - [Lesson 6.3: Capstone Case Study — The Exam Nobody Took (Ofqual 2020)](../../Module_06_Sectoral_International_Regulation_and_Ofqual_Case_Study/Lesson_6.3_Capstone_Case_Study_The_Exam_Nobody_Took_Ofqual_2020.md)
> - [01_Anonymisation_Failures_Reidentification_and_k_Anonymity.md](./01_Anonymisation_Failures_Reidentification_and_k_Anonymity.md)
> - [02_Differential_Privacy_and_Federated_Learning_From_Scratch.md](./02_Differential_Privacy_and_Federated_Learning_From_Scratch.md)

---

## 1. හැඳින්වීම: AI ඉංජිනේරුවෙකු Data Protection Law ඉගෙන ගත යුත්තේ ඇයි?

AI ආකෘතියක් පුහුණු කිරීමට පෙර හෝ ස්වයංක්‍රීයව තීරණ ගන්නා පද්ධතියක් (Automated Decision-Making System) ක්‍රියාත්මක කිරීමට පෙර, එය පුද්ගලික දත්ත (**Personal Data**) භාවිතා කරන්නේ නම් ලෝකයේ ප්‍රබලතම දත්ත ආරක්ෂණ නීතිවලට යටත් වේ. 
- යුරෝපා සංගමයේ **EU GDPR (General Data Protection Regulation 2016/679 — enforced May 2018)** සහ එක්සත් රාජධානියේ **UK GDPR & Data Protection Act 2018** උල්ලංඝනය කළහොත් **යුරෝ මිලියන 20ක් (€20 Million / £17.5M) හෝ සමාගමේ ගෝලීය වාර්ෂික පිරිවැටුමෙන් 4%ක්** (වැඩි අගය) දක්වා දඩ නියම කළ හැකිය! (උදා: 2023 දී Meta සමාගමට **€1.2 Billion** දඩයක් නියම විය).
- ශ්‍රී ලංකාව තුළ **Personal Data Protection Act (PDPA), No. 9 of 2022** මගින් මෙම නීතිමය රාමුව හඳුන්වා දී ඇත.

මෙම පාඩමේදී අපි නීති ශිෂ්‍යයෙකුටත් AI ඉංජිනේරුවෙකුටත් එකසේ වැදගත් වන **GDPR Architecture**, **Article 22 (Automated Decision-Making)**, **"Rubber-Stamping" Doctrine**, සහ **Sri Lanka PDPA** පිළිබඳ මුල සිට සරලව ඉගෙන ගනිමු.

![Data Protection and PETs Overview](images/dep_04_pets_kanonymity_dp_federated.png)

---

## 2. දත්ත ආරක්ෂණ නීතියේ ප්‍රධාන චරිත 4 (The 4 Core Legal Actors)

ඕනෑම AI පද්ධතියක් විගණනය (Audit) කරන විට පළමුවෙන්ම හඳුනාගත යුතු නීතිමය පාර්ශව 4 මෙසේය:

```mermaid
flowchart LR
    DS["1. Data Subject<br/>(දත්ත හිමිකරු / පුරවැසියා)<br/>e.g., Patient, Student, Loan Applicant"] -->|"Personal Data"| DC["2. Data Controller<br/>(දත්ත පාලක)<br/>Determines 'Why' & 'How'<br/>e.g., Bank, NHS, Ofqual"]
    DC -->|"Contracts Processing"| DP["3. Data Processor<br/>(දත්ත සකසන්නා)<br/>Processes on behalf of Controller<br/>e.g., AWS Cloud, Third-party AI Vendor"]
    DPA["4. Data Protection Authority<br/>(නියාමන අධිකාරිය)<br/>UK ICO / EU DPAs / Sri Lanka DPA"] -.->|"Audits, Fines & Enforces"| DC
    DPA -.->|"Enforces Security Duties"| DP
```

1. **Data Subject (දත්ත හිමිකරු):** දත්තවලින් හඳුනාගත හැකි ජීවත්ව සිටින ස්වභාවික පුද්ගලයා (උදා: බැංකු ණය ඉල්ලුම්කරු, රෝගියා, හෝ Ofqual 2020 විභාගයට මුහුණ දුන් A-Level ශිෂ්‍යයා).
2. **Data Controller (දත්ත පාලක — GDPR Art. 4(7)):** පුද්ගලික දත්ත එකතු කරන්නේ **"ඇයි" (Purposes)** සහ ඒවා සකසන්නේ **"කෙසේද" (Means)** යන්න තීරණය කරන ආයතනය (උදා: බැංකුව, රෝහල, හෝ Ofqual ආයතනය). **නීතිමය වගකීමෙන් 90%ක්ම පැවරෙන්නේ Data Controller වෙතය!**
3. **Data Processor (දත්ත සකසන්නා — GDPR Art. 4(8)):** Data Controller ගේ උපදෙස් මත පමණක් දත්ත ගබඩා කරන හෝ AI Model එක Run කරන තෙවන පාර්ශවීය ආයතනය (උදා: Cloud Provider හෝ SaaS AI Vendor).
4. **Supervisory Authority / Data Protection Authority (DPA):** නීතිය ක්‍රියාත්මක කරන රජයේ නියාමන ආයතනය — එක්සත් රාජධානියේ **ICO (Information Commissioner's Office)**, සහ ශ්‍රී ලංකාවේ **Data Protection Authority of Sri Lanka (DPA)**.

---

## 3. GDPR හි මූලික කුළුණු 3: Article 5, Article 6, සහ Article 9

### 3.1 Article 5 — දත්ත ආරක්ෂණ මූලධර්ම 7 (The 7 Core Principles)
1. **Lawfulness, Fairness, and Transparency (නීත්‍යානුකූලභාවය, සාධාරණත්වය සහ විනිවිදභාවය):** රහසින් හෝ වෙනස්කම් වන ලෙස AI පුහුණු කිරීම තහනම්ය.
2. **Purpose Limitation (අරමුණු සීමා කිරීම):** එක් නිශ්චිත කාර්යයකට (උදා: COVID Contact Tracing) එකතු කළ දත්ත වෙනත් නොගැළපෙන කාර්යයකට (උදා: වෙළඳ දැන්වීම් හෝ පොලිස් විමර්ශන) භාවිතා කළ නොහැක (**Function Creep තහනම්ය**).
3. **Data Minimisation (දත්ත අවම කිරීම):** අදාළ කාර්යයට අත්‍යවශ්‍යම අවම දත්ත ප්‍රමාණය පමණක් එකතු කළ යුතුය ("පසුව AI එකකට ඕන වෙයි" කියා සියලු දත්ත රැස් කිරීම නීතිවිරෝධීය).
4. **Accuracy (නිරවද්‍යතාවය):** වැරදි හෝ යල් පැන ගිය දත්ත නිවැරදි කිරීමට හෝ මකා දැමීමට පියවර ගත යුතුය.
5. **Storage Limitation (ගබඩා කාලසීමාව සීමා කිරීම):** අරමුණ ඉටු වූ පසු දත්ත සදහටම තබා නොගෙන මකා දැමිය යුතුය.
6. **Integrity and Confidentiality / Security (ආරක්ෂාව):** සයිබර් ප්‍රහාර සහ දත්ත කාන්දුවීම් වැළැක්වීමට Encryption සහ PETs භාවිතා කළ යුතුය.
7. **Accountability (වගවීම — Art. 5(2)):** ඉහත මූලධර්ම 6 පිළිපදින බව ලේඛනගත සාක්ෂි (**DPIA — Data Protection Impact Assessment**) මගින් ඔප්පු කිරීමට Data Controller බැඳී සිටී.

### 3.2 Article 6 — දත්ත සැකසීමට අවශ්‍ය නීත්‍යානුකූල පදනම් 6 (The 6 Lawful Bases)
ඕනෑම AI පද්ධතියකට පුද්ගලික දත්ත භාවිතා කිරීමට නම් පහත නීතිමය පදනම් 6න් අවම වශයෙන් **එකක්වත්** තිබිය යුතුය:
1. **Consent (කැමැත්ත):** නිදහසේ ලබා දුන්, නිශ්චිත, දැනුවත් සහ පැහැදිලි කැමැත්ත (Freely given, specific, informed, unambiguous).
2. **Contract (ගිවිසුමක් ඉටු කිරීම):** පුද්ගලයා ඉල්ලූ සේවාවක් හෝ ගිවිසුමක් ඉටු කිරීමට අත්‍යවශ්‍ය වීම.
3. **Legal Obligation (නීතිමය බැඳීමක්):** බැංකුවක් AML (Anti-Money Laundering) නීතිය යටතේ ගනුදෙනු පරීක්ෂා කිරීම.
4. **Vital Interests (ජීවිතයක් බේරා ගැනීම):** හදිසි වෛද්‍ය ප්‍රතිකාර.
5. **Public Task (මහජන කාර්යයක්):** රජයේ අධිකාරියක් (උදා: විභාග දෙපාර්තමේන්තුව හෝ Ofqual) තම නිල රාජකාරිය ඉටු කිරීම.
6. **Legitimate Interests (යුක්ති සහගත ව්‍යාපාරික අවශ්‍යතාවය):** පුරවැසියාගේ මූලික අයිතිවාසිකම්වලට හානි නොවන ව්‍යාපාරික අවශ්‍යතා (උදා: ජාල ආරක්ෂාව / Fraud prevention).

### 3.3 Article 9 — Special Category Data (විශේෂ කාණ්ඩයේ අධි-සංවේදී දත්ත)
පහත දැක්වෙන අධි-සංවේදී දත්ත සැකසීම **සාමාන්‍යයෙන් තහනම්** වන අතර, ඒ සඳහා **Explicit Consent (පැහැදිලි ප්‍රකාශිත කැමැත්ත)** හෝ විශේෂ වෛද්‍ය/නීතිමය අවසරයක් අත්‍යවශ්‍ය වේ:
- **Biometric Data for unique identification (Facial Recognition / ඇඟිලි සලකුණු)**
- **Health & Genetic Data (සෞඛ්‍ය සහ ජානමය දත්ත)**
- **Racial or Ethnic Origin (ජනවර්ගය)**, **Political Opinions (දේශපාලන මත)**, **Religious Beliefs (ආගම)**, **Trade Union Membership**, සහ **Sexual Orientation**.

---

## 4. Deep Dive: GDPR Article 22 — Automated Individual Decision-Making, Including Profiling

AI Ethics සහ Regulation විභාගයේදී **වැඩියෙන්ම ප්‍රශ්න අසන වගන්තිය** වන්නේ **GDPR Article 22** යි! (විශේෂයෙන්ම Module 04 Credit Scoring සහ Module 06 Ofqual 2020 Grading Algorithm විශ්ලේෂණයේදී මෙය සෘජුවම යෙදේ).

```mermaid
flowchart TD
    Start["AI System Makes a Decision About a Person"] --> Q1{"1. Is it based SOLELY on<br/>Automated Processing?<br/>(Nominal Rubber-Stamping = YES!)"}
    Q1 -->|"No (Genuine Human Review<br/>with authority & capacity)"| Outside["Outside Article 22 Prohibition<br/>(Still subject to Art. 5, 6, 13–15)"]
    Q1 -->|"Yes"| Q2{"2. Does it produce Legal Effects<br/>or Similarly Significant Effects?<br/>(Loan, Hiring, Welfare, Exam Grades)"}
    Q2 -->|"No (e.g., Banner Ad)"| Outside
    Q2 -->|"Yes"| Art22["Triggers Article 22(1) Prohibition!<br/>(PROHIBITED unless Art. 22(2) Exception applies)"]
    Art22 --> Ex["Article 22(2) Exceptions:<br/>(a) Contract Necessity<br/>(b) Authorised by Statutory Law<br/>(c) Explicit Consent"]
    Ex --> Safe["Article 22(3) MANDATORY SAFEGUARDS:<br/>1. Right to Meaningful Human Intervention<br/>2. Right to Express Point of View<br/>3. Right to Contest the Decision<br/>+ Art. 13–15 Meaningful Info about Logic!"]
```

### 4.1 Article 22(1) — මූලික තහනම / අයිතිවාසිකම
> *"The data subject shall have the right not to be subject to a decision based **solely on automated processing**, including profiling, which produces **legal effects** concerning him or her or **similarly significantly affects** him or her."*

මෙම වගන්තිය ක්‍රියාත්මක වීමට කොන්දේසි 2ක් සම්පූර්ණ විය යුතුය:
1. **Based Solely on Automated Processing (සම්පූර්ණයෙන්ම ස්වයංක්‍රීය ක්‍රියාවලියක් මත පමණක් පදනම් වීම):** තීරණය ගැනීමේදී අර්ථවත් මිනිස් මැදිහත්වීමක් නොමැති වීම.
2. **Produces Legal or Similarly Significant Effects (නීතිමය හෝ ඊට සමාන බරපතල බලපෑමක් ඇති කිරීම):**
   - *Legal Effects:* සමාජ සුබසාධන දීමනාවක් අහිමි වීම, වීසා ප්‍රතික්ෂේප වීම, පොලිස් අත්අඩංගුවට පත්වීම.
   - *Similarly Significant Effects:* බැංකු ණයක් (Loan/Mortgage) ප්‍රතික්ෂේප වීම, රැකියා අයදුම්පතක් (E-recruiting CV) ප්‍රතික්ෂේප වීම, හෝ විශ්වවිද්‍යාල ප්‍රවේශය තීරණය කරන **A-Level විභාග ලකුණු (Ofqual 2020)** අඩු කිරීම!

### 4.2 Article 22(2) & 22(3) — ව්‍යතිරේක 3 සහ අනිවාර්ය ආරක්ෂණ (Mandatory Safeguards)
Article 22(1) යටතේ එවැනි ස්වයංක්‍රීය තීරණ ගැනීම තහනම් වුවද, **Article 22(2)** යටතේ අවස්ථා 3කදී පමණක් එයට අවසර ලැබේ:
- **(a) Contract:** ගිවිසුමකට එළඹීමට හෝ ඉටු කිරීමට අත්‍යවශ්‍ය විට,
- **(b) Authorised by Law:** පාර්ලිමේන්තු පනතකින් විශේෂයෙන් බලය පවරා ඇති විට,
- **(c) Explicit Consent:** පුද්ගලයාගේ පැහැදිලි ප්‍රකාශිත කැමැත්ත ඇති විට.

**නමුත් (Article 22(3) Mandatory Safeguards):** ඉහත අවසරය මත ස්වයංක්‍රීය තීරණ ගත්තද, Data Controller විසින් පුරවැසියාට අනිවාර්යයෙන්ම පහත අයිතිවාසිකම් 3 ලබා දිය යුතුය:
1. **Right to obtain human intervention (මිනිස් මැදිහත්වීමක්/සමාලෝචනයක් ලබා ගැනීමේ අයිතිය)**,
2. **Right to express his or her point of view (තම පාර්ශවයේ කරුණු ඉදිරිපත් කිරීමේ අයිතිය)**,
3. **Right to contest the decision (තීරණයට එරෙහිව අභියාචනා කිරීමේ/අභියෝග කිරීමේ අයිතිය)**,
4. *(ඊට අමතරව Articles 13(2)(f), 14(2)(g), 15(1)(h) සහ Recital 71 යටතේ)*: **"Meaningful information about the logic involved" (තීරණයට පාදක වූ තර්කනය පිළිබඳ අර්ථවත් පැහැදිලි කිරීමක් ලබා ගැනීමේ අයිතිය / Right to Explanation)**.

---

## 5. The "Rubber-Stamping" Doctrine & The Landmark CJEU *SCHUFA* Case (C-634/21)

ආයතන බොහොමයක් Article 22 මඟ හැරීමට කරන කපටි වැඩක් තමයි: AI එකෙන් තීරණය ගත්තට පස්සේ, අවසානයට මිනිස් නිලධාරියෙකු ලවා තත්පර 5කින් `"Approve / Reject"` බොත්තම ඔබවා *"අපේ තීරණය Solely Automated නැහැ, මිනිසෙක් සම්බන්ධ වුණා!"* කියා තර්ක කිරීම!

### 5.1 WP29 / EDPB Guidelines on "Meaningful Human Involvement"
යුරෝපීය දත්ත ආරක්ෂණ මණ්ඩලය (**Article 29 Working Party / EDPB Guidelines**) පැහැදිලිවම තීන්දු කර ඇත්තේ නාමිකව මිනිසෙකු ලවා මුද්‍රාවක් තැබීම (**Token Gesture / Rubber-Stamping**) මගින් Article 22 වගකීමෙන් ගැලවිය නොහැකි බවයි! මිනිස් මැදිහත්වීමක් "Meaningful" වීමට නම්:
1. එම මිනිස් නිලධාරියාට AI තීරණය වෙනස් කිරීමට **සැබෑ නිල බලයක් (Authority and Competence)** තිබිය යුතුය.
2. AI එක භාවිතා කළ දත්තවලට අමතරව පුද්ගලයාගේ අනෙකුත් සාධක පරීක්ෂා කිරීමට ඔහුට **කාලය සහ තොරතුරු** තිබිය යුතුය (Automation Bias නිසා අන්ධව AI එක පිළිගැනීම Rubber-stamping වේ).

### 5.2 Ofqual 2020 Grading Algorithm සහ *SCHUFA* (2023) නඩු තීන්දුව
- **Ofqual 2020 "Teacher Rank" Excuse:** 2020 දී UK Ofqual ආයතනය තර්ක කළේ ගුරුවරුන් විසින් ශිෂ්‍යයන්ගේ ඇස්තමේන්තුගත ලකුණු (CAGs) සහ Rank Order එක මාස කිහිපයකට පෙර ලබා දුන් නිසා එය "Solely Automated" නොවන බවයි. නමුත් මෙය සම්පූර්ණයෙන්ම වැරදිය! මන්ද ගුරුවරුන් ලබා දුන්නේ ඇල්ගොරිදමයේ **Input Data** එකක් පමණි; අවසානයේ ශිෂ්‍යයන් 280,800කගේ ලකුණු කපා හැරීමේ තීරණය ගනු ලැබුවේ කිසිදු මිනිසෙකු විසින් තනි තනිව පරීක්ෂා නොකළ ස්වයංක්‍රීය සංඛ්‍යාන සූත්‍රයක් මගිනි!
- **CJEU *SCHUFA* Ruling (Case C-634/21, Dec 2023):** යුරෝපීය අධිකරණය තීන්දු කළේ තෙවන පාර්ශවීය Credit Scoring ආයතනයක් (SCHUFA) විසින් ස්වයංක්‍රීයව Probability Score එකක් ගණනය කර බැංකුවකට යවන විට, බැංකුවේ නිලධාරියා එම Score එක මතම පදනම්ව ණය ප්‍රතික්ෂේප කරන්නේ නම්, **එම Score එක ගණනය කිරීමම Article 22 යටතේ Automated Decision එකක්** වන බවයි!

---

## 6. UK Data (Use and Access) Act 2025 vs. Sri Lanka PDPA No. 9 of 2022

| Feature / Legal Provision | EU GDPR (2016/679) | UK GDPR & Data (Use and Access) Act 2025 | Sri Lanka PDPA (No. 9 of 2022) |
| :--- | :--- | :--- | :--- |
| **Regulator (නියාමන ආයතනය)** | National DPAs + European Data Protection Board (EDPB). | **Information Commissioner's Office (ICO)** (reformed into Information Commission). | **Data Protection Authority of Sri Lanka (DPA)**. |
| **Automated Decisions Provision** | **Article 22** — Strict prohibition on solely automated decisions unless 3 narrow exceptions apply. | **UK Art. 22 + 2025 Reforms:** Relaxes Solely Automated Decision-Making for non-special data (allows reliance on *Legitimate Interests*), **PROVIDED** strict safeguards (transparency, human review, contestability) are given. | **Section 18 (Automated Individual Decision-Making):** Grants data subjects the right to request review of solely automated decisions creating irreversible/significant impact. |
| **Maximum Penalty (උපරිම දඩය)** | **€20 Million** or **4%** of global annual turnover. | **£17.5 Million** or **4%** of global annual turnover. | **LKR 10 Million (රු. මිලියන 10)** per violation (doubles on repeat non-compliance). |

---

## 7. Python මගින් GDPR Article 22 Automated Compliance Auditor කේතනය කිරීම

```python
def audit_gdpr_article_22(system_profile):
    """
    Audits an AI decision system against GDPR Article 22 requirements.
    """
    print(f"=== GDPR Article 22 Legal-Technical Audit: {system_profile['name']} ===")
    
    # Step 1: Is it 'solely automated'? (Check for rubber-stamping!)
    human_has_authority = system_profile["human_can_override"]
    human_reviews_context = system_profile["human_reviews_additional_data"]
    meaningful_human_in_loop = human_has_authority and human_reviews_context
    
    solely_automated = not meaningful_human_in_loop
    significant_effect = system_profile["legal_or_significant_effect"]
    
    print(f"1. Meaningful Human-in-the-Loop Present? : {meaningful_human_in_loop} "
          f"{'(Nominal Rubber-Stamping Rejected!)' if system_profile['nominal_human_click'] and not meaningful_human_in_loop else ''}")
    print(f"2. Triggers Article 22(1) Scope?         : {solely_automated and significant_effect}")
    
    if not (solely_automated and significant_effect):
        print("-> VERDICT: Outside Article 22(1) scope (Standard GDPR Art. 5 & 6 still apply).\n")
        return
    
    # Step 2: Check Article 22(2) Exception + Article 22(3) Safeguards
    valid_exception = system_profile["lawful_exception"] in ["Contract", "Statutory_Law", "Explicit_Consent"]
    safeguards = (
        system_profile["provides_explanation"] and
        system_profile["allows_human_intervention_appeal"] and
        system_profile["allows_contesting_decision"]
    )
    
    print(f"3. Valid Art. 22(2) Exception ({system_profile['lawful_exception']}) : {valid_exception}")
    print(f"4. Mandatory Art. 22(3) Safeguards Met?  : {safeguards}")
    
    if valid_exception and safeguards:
        print("-> VERDICT: COMPLIANT with GDPR Article 22.\n")
    else:
        print("-> VERDICT: ILLEGAL / NON-COMPLIANT under GDPR Article 22! High risk of Regulatory Fine.\n")

# Audit Case 1: UK Ofqual 2020 A-Level Grading Algorithm
ofqual_2020 = {
    "name": "Ofqual 2020 A-Level Standardisation Algorithm",
    "nominal_human_click": True,          # Claimed teacher rank order = human involvement
    "human_can_override": False,          # Exam boards could not manually override statistical formula per pupil
    "human_reviews_additional_data": False,
    "legal_or_significant_effect": True,  # University admissions & life prospects
    "lawful_exception": "Statutory_Law",  # Public task / statutory authority claimed
    "provides_explanation": False,        # Individual students could not see full local calculation before results
    "allows_human_intervention_appeal": False, # Individual merit appeals barred
    "allows_contesting_decision": False   # Appeal rules pulled within hours
}

audit_gdpr_article_22(ofqual_2020)
```

---

## 🛠️ Practical Task / Hands-On Exercise (ප්‍රායෝගික අභ්‍යාසය)

### Scenario / Goal
කොළඹ සහ ලන්ඩන් නගරවල ක්‍රියාත්මක වන **FinTech AI** සමාගමක් ජංගම දුරකථන යෙදුමක් හරහා පුද්ගලික ණය (Personal Loans) ලබා දෙයි.
- යෙදුම පාරිභෝගිකයාගේ දුරකථනයේ ඇති **සියලුම Contacts, GPS Location History, සහ Call Logs** එකතු කරයි.
- AI ආකෘතිය ලකුණු ගණනය කළ පසු, කාර්යාලයේ සිටින ලිපිකරුවෙකුට දිනකට ඉල්ලුම්පත් 2,000ක් ලැබෙන අතර, ඔහු එක් ඉල්ලුම්පතකට තත්පර 3ක් වැය කරමින් AI තීරණය වෙනස් නොකර `"Confirm"` බොත්තම ඔබයි.
- ණය ප්‍රතික්ෂේප වූ විට පාරිභෝගිකයාට *"System Decision Final - No Appeals"* යන පණිවිඩය පමණක් ලැබේ.

### Step-by-Step Tasks
1. මෙම යෙදුම **GDPR Article 5(1)(c) (Data Minimisation)** සහ **Article 5(1)(b) (Purpose Limitation)** උල්ලංඝනය කරන්නේ කෙසේදැයි පැහැදිලි කරන්න.
2. ලිපිකරුවා `"Confirm"` බොත්තම එබීම නිසා මෙම පද්ධතිය **Article 22(1)** වගන්තියෙන් නිදහස් වේද? **WP29 Rubber-Stamping Doctrine** සහ **CJEU *SCHUFA* (C-634/21)** තීන්දුව ඇසුරින් විශ්ලේෂණය කරන්න.
3. **Article 22(3)** සහ **Sri Lanka PDPA Section 18** යටතේ සමාගම අනිවාර්යයෙන්ම ලබා දිය යුතු Safeguards 3 මොනවාද?

### Starter Code
```python
fintech_app = {
    "name": "Colombo-London FinTech Loan AI",
    "nominal_human_click": True,
    "human_can_override": False,          # 3 seconds per file, 0% override rate
    "human_reviews_additional_data": False,
    "legal_or_significant_effect": True,
    "lawful_exception": "Contract",
    "provides_explanation": False,
    "allows_human_intervention_appeal": False,
    "allows_contesting_decision": False
}
# Run audit_gdpr_article_22(fintech_app) and print the 3 required fixes!
```

### Expected Output / Reference Solution
```python
# Solution Summary:
# 1. Art 5(1)(c) Violation: Scraping GPS, Contacts & Call Logs is excessive for creditworthiness (Violates Data Minimisation).
# 2. Art 22(1) Applies: 3-second clerk click on 2,000 files/day is classic 'Rubber-Stamping' without authority or review capacity.
# 3. Art 22(3) Fixes Required:
#    (a) Meaningful explanation of rejection logic (e.g., Counterfactual / SHAP reasons),
#    (b) Genuine human review mechanism with authority to overturn the AI,
#    (c) Formal contestability / appeal channel for the applicant to submit updated evidence.
print("Audit Complete: All 3 violations identified and mapped to GDPR Art. 5, Art. 22(1)-(3), and SL PDPA Sec. 18.")
```

---

## 📝 Summary & Exam Revision Cheat Sheet (විභාග කෙටි සටහන)

| Legal Provision / Case | Core Rule / Principle (මූලික නීතිමය රීතිය) | Application to AI Systems (AI සඳහා අදාළ වන ආකාරය) |
| :--- | :--- | :--- |
| **GDPR Article 5 (7 Principles)** | Lawfulness/Fairness/Transparency, Purpose Limitation, Data Minimisation, Accuracy, Storage Limitation, Security, Accountability. | අනවශ්‍ය දත්ත එකතු කිරීම (Mental Health App GPS/Contacts) සහ Function Creep නීතිවිරෝධී වේ. |
| **GDPR Article 9 (Special Data)** | Biometrics (Facial Recognition), Health, Race, Politics, Religion. | මහජන ස්ථානවල අවසරයකින් තොරව Facial Recognition භාවිතා කිරීම Art. 9 උල්ලංඝනයකි. |
| **GDPR Article 22(1)–(3)** | Right not to be subject to **solely automated decisions** with legal/significant effects; requires **human intervention, point of view, and right to contest**. | Credit Scoring, Recruiting AI, සහ **Ofqual 2020 Grading Algorithm** සඳහා සෘජුවම අදාළ වේ. |
| **Rubber-Stamping & *SCHUFA* (C-634/21)** | නාමිකව මිනිසෙකු ලවා බොත්තමක් එබවීම හෝ Input Rank ලබා දීම "Meaningful Human Involvement" නොවේ. | මිනිස් නිලධාරියාට තීරණය වෙනස් කිරීමට සැබෑ බලයක්, කාලයක් සහ අමතර තොරතුරු තිබිය යුතුය. |
