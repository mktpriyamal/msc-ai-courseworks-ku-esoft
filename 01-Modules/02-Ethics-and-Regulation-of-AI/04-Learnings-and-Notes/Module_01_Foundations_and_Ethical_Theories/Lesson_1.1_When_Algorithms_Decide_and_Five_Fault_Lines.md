# Lesson 1.1: When Algorithms Decide & The Five Fault Lines of AI Ethics

> **Module 01:** Foundations of AI Ethics & Normative Ethical Theories (`CI7522: Ethics and Regulation of Artificial Intelligence`)  
> **Source Lectures Covered:** `CI7522 - Module Introduction.pdf` (Pages 1–9) & `CI7522 Week1 - Lecture When Algorithms Decide.pdf` (Pages 1–18)  
> **Lecturer:** Malaka Pathirana (Department of Computer Science, University of Ruhuna / Kingston University London)

---

> [!TIP]
> **📚 Prerequisite Dependency Guide (මූලික පදනම් පාඩම් මාලාව):**
> මෙම පාඩමේදී සාකච්ඡා වන **Algorithmic Bias (ඇල්ගොරිතමික පක්ෂග්‍රාහීත්වය)**, **False Positive Rate (ව්‍යාජ ධනාත්මක අනුපාතය)** සහ **Normative Ethical Theories (සම්මත ආචාර ධර්ම න්‍යායන්)** පිළිබඳ ගැඹුරු ගණිතමය සහ දාර්ශනික පදනම ඔබට අවශ්‍ය නම්, අපගේ මධ්‍යගත Dependency පාඩම් මාලාවන් පරිශීලනය කරන්න:
> - [01_Normative_Ethics_Consequentialism_and_Utilitarianism.md](../dependencies/Dep_01_Philosophical_Foundations_and_Normative_Ethics/01_Normative_Ethics_Consequentialism_and_Utilitarianism.md)
> - [02_Kantian_Deontology_and_Rights_Based_Ethics.md](../dependencies/Dep_01_Philosophical_Foundations_and_Normative_Ethics/02_Kantian_Deontology_and_Rights_Based_Ethics.md)
> - [01_Conditional_Probability_and_Confusion_Matrices_in_AI.md](../dependencies/Dep_02_Confusion_Matrix_and_Mathematical_Fairness_Metrics/01_Conditional_Probability_and_Confusion_Matrices_in_AI.md)

---

## 1. Module Introduction: Overview, Learning Outcomes & 12-Week Architecture

අද ලෝකයේ **Artificial Intelligence (කෘත්‍රිම බුද්ධිය - AI)** කියන්නේ තවදුරටත් විද්‍යා ප්‍රබන්ධවල (science fiction) හෝ පර්යේෂණාගාරවල (research labs) පමණක් තියෙන තාක්ෂණයක් නෙවෙයි. ඔබට රැකියාවක් ලැබෙනවාද නැද්ද, බැංකු ණයක් (bank loan) අනුමත වෙනවාද නැද්ද, විශ්වවිද්‍යාලයට තේරෙනවාද නැද්ද, සහ පොලීසියෙන් ඔබව සැකකරුවෙකු ලෙස අත්අඩංගුවට ගන්නවාද නැද්ද යන තීරණ පවා අද ගන්නේ **Algorithms (ඇල්ගොරිතම)** මගිනුයි.

**CI7522: Ethics and Regulation of Artificial Intelligence** මොඩියුලයේ ප්‍රධාන අරමුණ වන්නේ AI පද්ධති සැබෑ ලෝකයේ භාවිතා වන සන්දර්භය (context of use) තුළ පැනනගින ආචාර ධර්මීය ගැටලු (**Ethical Issues**) සහ නීතිමය නියාමනයන් (**Regulations**) පිළිබඳව ගැඹුරින් විශ්ලේෂණය කිරීමයි. විශේෂයෙන්ම තවමත් ප්‍රමාණවත් නීති පද්ධති නොමැති ක්ෂේත්‍රවල ආචාර ධර්ම න්‍යායන් (**Ethical Theory**) සහ ආයතනික ප්‍රොටෝකෝල (**Protocols**) යොදාගන්නා ආකාරය මෙහිදී අපි අධ්‍යයනය කරනවා.

### 1.1 Official Module Learning Outcomes (LO1 – LO3)

මෙම මොඩියුලය සාර්ථකව අවසන් කරන විට (සහ ඔබේ Assessment එක සමත් වීමට — *"It is a requirement that the element of assessment is passed in order to achieve an overall pass for the module"*), ඔබට පහත හැකියාවන් තිබිය යුතුයි:

| Learning Outcome | Official Description (English) | සරල සිංහල පැහැදිලි කිරීම (What It Means for Your Exam/Assignment) |
| :--- | :--- | :--- |
| **LO1** | **Analyse and evaluate contrasting AI legislation approaches across a minimum of 2 countries and create recommendations for regulations to be improved.** | අවම වශයෙන් රටවල් 2ක (උදා: EU, UK, US, China, හෝ Sri Lanka) එකිනෙකට වෙනස් AI නීති සම්පාදන ප්‍රවේශයන් විශ්ලේෂණය කර, ඒවායේ අඩුපාඩු පෙන්වා දී නියාමනයන් වැඩිදියුණු කිරීමට නිර්දේශ (recommendations) ඉදිරිපත් කිරීම. |
| **LO2** | **Critically apply ethical theory to examples of the use of AI in different countries (e.g. in their governmental, societal, public services and/or industrial contexts), recognising that these countries may have different ethical positions.** | විවිධ රටවල රාජ්‍ය, සමාජීය, මහජන සේවා හෝ කාර්මික ක්ෂේත්‍රවල AI භාවිතා වන උදාහරණවලට **Normative Ethical Theories (සම්මත ආචාර ධර්ම න්‍යායන්)** විවේචනාත්මකව අදාළ කිරීම සහ රටින් රටට සංස්කෘතික හා ආචාර ධර්මීය ස්ථාවරයන් වෙනස් විය හැකි බව හඳුනා ගැනීම. |
| **LO3** | **Evaluate some current ethical and legal boundaries between human and AI decision-making.** | මිනිස් තීරණ ගැනීම (**Human Decision-Making**) සහ AI තීරණ ගැනීම අතර පවතින වත්මන් ආචාර ධර්මීය සහ නීතිමය සීමාවන් (උදා: **Automation Bias**, **Meaningful Human Control**, **Responsibility Gaps**) ඇගයීම. |

---

### 1.2 The 12-Week Session Plan & Roadmap

මුළු පාඨමාලාවම සති 12ක තාර්කික සැලැස්මක් ඔස්සේ ගොඩනැගී තිබෙනවා:

```mermaid
flowchart TD
    W1["Week 1: Introduction — When Algorithms Decide (All LOs)"] --> W2["Week 2: The Ethical Landscape of AI — Bias, Transparency, Accountability, Privacy, Safety (LO2, LO3)"]
    W2 --> W3["Week 3: Ethical Theory I — Utilitarianism & Kantian Deontology (LO2)"]
    W3 --> W4["Week 4: Ethical Theory II — Rawls' Justice as Fairness & Cultural Relativism (LO2)"]
    W4 --> W5["Week 5: AI Regulation I — The EU AI Act Risk-Based Framework & 2026 Updates (LO1, LO3)"]
    W5 --> W6["Week 6: AI Regulation II — Global Approaches: US, China, UK, Sri Lanka (LO1)"]
    W6 --> W7["Week 7: Mid-Module Synthesis & Reading Week — Connecting Theory to Regulation (LO1, LO2)"]
    W7 --> W8["Week 8: Case Studies: Government & Public Services — Welfare, Healthcare, Justice, Elections (LO1, LO2)"]
    W8 --> W9["Week 9: Case Studies: Industry & Society — Corporate Ethics Protocols vs Legislation (LO1, LO2)"]
    W9 --> W10["Week 10: The Human–AI Decision Boundary — Automation Bias & Responsibility Gaps (LO3)"]
    W10 --> W11["Week 11: Comparative Analysis Masterclass — Structuring Country Comparisons (LO1, LO2, LO3)"]
    W11 --> W12["Week 12: Student Presentations & Module Wrap-Up (LO1, LO2, LO3)"]
```

### 1.3 Essential Academic & Regulatory Resources (Slide 6)

ඔබේ පර්යේෂණ සහ පැවරුම් (Assignments) සඳහා දේශන මාලාවේ නිර්දේශ කර ඇති ප්‍රධාන මූලාශ්‍ර 7 මෙන්න:
1. **Legal 500 Country Comparative Guides:** *‘Artificial Intelligence – Country Comparative Guides’* (`https://www.legal500.com/guides/guide/artificial-intelligence/`) — විවිධ රටවල AI නීති සංසන්දනය කිරීමට ඉතාම වටිනා නීතිමය මූලාශ්‍රයක්.
2. **Michael J. Quinn:** *‘Ethics for the Information Age, Global Edition’* (Pearson) — Utilitarianism, Kantianism, Social Contract Theory වැනි ආචාර ධර්ම න්‍යායන් තොරතුරු තාක්ෂණයට යොදන ආකාරය පැහැදිලි කරන ප්‍රධාන පෙළපොත.
3. **UNESCO Recommendation on the Ethics of AI:** *‘Ethics of Artificial Intelligence | UNESCO’* (`https://www.unesco.org/en/artificialintelligence/recommendation-ethics`) — 2021 දී සාමාජික රටවල් 193ක් එකඟ වූ ලොව පළමු ගෝලීය AI ආචාර ධර්ම රාමුව.
4. **Corrêa et al. (2023):** *‘Worldwide AI Ethics: A Review of 200 Guidelines and Recommendations for AI Governance’*, *Patterns* 4, no. 10: 100857 (`https://doi.org/10.1016/j.patter.2023.100857`) — ලොව පුරා ඇති AI මාර්ගෝපදේශ 200ක් විශ්ලේෂණය කළ පර්යේෂණ පත්‍රිකාව.
5. **UNESCO Global AI Ethics and Governance Observatory:** (`https://www.unesco.org/ethics-ai/en`) — විවිධ රටවල AI සූදානම සහ නියාමන ප්‍රතිපත්ති නිරීක්ෂණය කරන ගෝලීය දත්ත පද්ධතිය.
6. **European Parliament (2023):** *‘EU AI Act: First Regulation on Artificial Intelligence’* — ලොව පළමු පූර්ණ AI නීතිය පිළිබඳ නිල යුරෝපා පාර්ලිමේන්තු සාරාංශය.
7. **David Leslie / The Alan Turing Institute:** *‘Understanding Artificial Intelligence Ethics and Safety’* — UK හි ප්‍රමුඛතම ජාතික AI ආයතනය විසින් ඉදිරිපත් කළ **FAST Track Principles** (**F**airness, **A**ccountability, **S**ustainability, **T**ransparency) ඇතුළත් මාර්ගෝපදේශය.

---

## 2. Hook Case File: United Kingdom, August 2020 — The Exam Algorithm

සතියක කාලයක් ඇතුළත මුළු රටකම මහජන විශ්වාසය බිඳ දැමූ සැබෑ සිදුවීමකින් (Hook Case) අපි පාඩම ආරම්භ කරමු. (මෙම සිදුවීම පිළිබඳ සම්පූර්ණ ගණිතමය සහ නීතිමය විශ්ලේෂණය අපි **Module 06 — Lesson 6.3** හිදී *The Exam Nobody Took* යටතේ ගැඹුරින් ඉගෙන ගන්නවා).

### 2.1 What Happened in August 2020? (Slide 3)
- **The Crisis (අර්බුදය):** 2020 වසරේ COVID-19 වසංගතය නිසා එංගලන්තයේ A-Level (උසස් පෙළ) විභාග සම්පූර්ණයෙන්ම අවලංගු කිරීමට සිදු වුණා. නමුත් සිසුන්ව විශ්වවිද්‍යාලවලට බඳවා ගැනීම සඳහා ඔවුන්ට ලකුණු (grades) ලබා දීම අත්‍යවශ්‍ය වුණා.
- **Ofqual's Algorithmic Solution (Ofqual ආයතනයේ ඇල්ගොරිතමික විසඳුම):** විභාග නියාමන ආයතනය වන **Ofqual (Office of Qualifications and Examinations Regulation)** විසින් ගුරුවරුන්ගේ අනුමාන ලකුණු (**Centre Assessment Grades - CAGs**) නිවැරදි කිරීමට statistical standardization model එකක් නිර්මාණය කළා. මෙහිදී එක් එක් ශිෂ්‍යයාගේ ලකුණ ඔවුන්ගේ පාසලේ පසුගිය වසරවල (2017–2019) ඓතිහාසික ප්‍රතිඵලවලට (**School's Historical Distribution**) ගැටගසනු (anchored) ලැබුවා.
- **Results Day Shock (ප්‍රතිඵල දිනයේ කම්පනය):** 2020 අගෝස්තු 13 වන දින ප්‍රතිඵල නිකුත් වූ විට, ගුරුවරුන් විසින් ලබා දුන් අනුමාන ලකුණුවලින් **සෑම 5 දෙනෙකුගෙන් 2 දෙනෙකුගේම පාහේ — එනම් 39% ක (නිශ්චිතව 39.1% ක් හෙවත් ලකුණු ~280,800 ක්) — ලකුණු ඇල්ගොරිතමය විසින් පහත හෙළා (downgraded)** තිබුණා!
- **Inequality, Automated (අසමානතාවය ස්වයංක්‍රීයකරණය වීම):** මෙහි දරුණුතම පහර වැදුණේ ඓතිහාසිකව දුර්වල ප්‍රතිඵල පෙන්වූ දුප්පත් රජයේ පාසල්වල (**State Schools**) සිටි දක්ෂ සිසුන්ටයි. දුප්පත් පාසලක ඉගෙන ගත් අතිදක්ෂ ශිෂ්‍යයෙකුට A* එකක් ලැබිය යුතු වුවත්, එම පාසලේ පසුගිය වසර 3 තුළ කිසිවෙකු A* ලබාගෙන නොතිබුණි නම්, ඇල්ගොරිතමය විසින් එම ශිෂ්‍යයාගේ ලකුණ B හෝ C දක්වා කපා හැරියා.
- **Privilege Protected (වරප්‍රසාද ආරක්ෂා වීම):** අනෙක් අතට, ධනවත් පෞද්ගලික පාසල්වල (**Prestigious Private / Independent Schools**) පැවති ඉහළ ඓතිහාසික ප්‍රතිඵල සහ කුඩා පන්ති ප්‍රමාණයන් ($n < 5$ cohort rules) නිසා ඔවුන්ගේ ගුරුවරුන් දුන් ඉහළ ලකුණු ඇල්ගොරිතමයෙන් ආරක්ෂා වුණා.
- **Public Uprising & Full U-Turn:** සිසුන් වීදි බැස *"Fuck the Algorithm"* යනුවෙන් උද්ඝෝෂණය කළ අතර, දින කිහිපයක් ඇතුළත බ්‍රිතාන්‍ය රජයට සම්පූර්ණ **U-turn** එකක් ගෙන ඇල්ගොරිතමය ඉවත් කර නැවත ගුරුවරුන් ලබා දුන් ලකුණු (Teacher-Assessed Grades) ලබා දීමට සිදු වුණා.

> [!IMPORTANT]
> **Critical Thinking Question (Slide 3):**  
> *"Hold the question: Was the algorithm wrong — or was using it wrong?"*  
> ගණිතමය වශයෙන් බැලුවොත් Ofqual ඇල්ගොරිතමය කළේ එයට ලබා දුන් ඉලක්කය (ජාතික මට්ටමින් ලකුණු උද්ධමනය හෙවත් grade inflation වැළැක්වීම) ඉතා නිවැරදිව ඉටු කිරීමයි. වරද තිබුණේ **සමස්ත ජනගහන මට්ටමේ සංඛ්‍යානමය ආකෘතියක් (population-level statistical distribution control model) තනි තනි සිසුන්ගේ ජීවිත තීරණය කරන පුද්ගල මට්ටමේ තීරණ ගැනීමකට (individual high-stakes grading) යොදා ගැනීම** තුළයි!

---

## 3. Class Activities: Invisible & Ambient AI in Everyday Life

### 3.1 Activity 1: "Has an Algorithm Ever Judged You?" (Slide 4)
ඔබේ ජීවිතයේ පහත අවස්ථාවලින් කීයකට ඔබ මුහුණ දී තිබෙනවාද?
1. **CV / Application Screening:** ඔබ යැවූ රැකියා අයදුම්පතක් (Job Application) මනුෂ්‍යයෙකු දැකීමටත් පෙර **Applicant Tracking System (ATS)** එකක් මගින් පෙරා ඉවත් කිරීම.
2. **Financial Pricing:** ඔබේ බැංකු ණය (Loan), ක්‍රෙඩිට් කාඩ්පත (Credit Card) හෝ රක්ෂණ වාරිකය (Insurance Quote) මොඩලයක් මගින් මිල නියම කිරීම.
3. **Information Filtering:** ඔබ අද දවසේ දැකිය යුතු පුවත් සහ වීඩියෝ මොනවාදැයි ඔබේ Social Media Feed එක විසින් තීරණය කිරීම.
4. **Academic Flagging:** ඔබේ විභාගයක් හෝ පැවරුමක් AI මගින් ලකුණු කිරීම හෝ Turnitin/AI Detector එකකින් flag කිරීම.
5. **Dynamic Pricing & Routing:** ඔබ යන ගමන් මාර්ගය (Google Maps) හෝ Uber/PickMe ගමන් ගාස්තුව (**Surge Pricing**) ඇල්ගොරිතමයක් මගින් තීරණය කිරීම.

### 3.2 Activity 2: "Your Last 24 Hours — Ambient AI" (Slide 8)
පසුගිය පැය 24 ඇතුළත ඔබ ඇල්ගොරිතමයක් සමඟ ගනුදෙනු කළ සෑම අවස්ථාවක්ම ලැයිස්තුගත කළොත් (Email spam filters, Face ID phone unlock, keyboard autocorrect, YouTube/TikTok recommendations, dynamic e-commerce prices, navigation apps), එය කොතරම් දිගු ලැයිස්තුවක් වේවිද?

- **Key Takeaway:** **"AI decisions are ambient — they are the water we swim in."**  
  ඒ කියන්නේ AI තීරණ කියන්නේ අපි අවට පරිසරයේ නොපෙනී පවතින (ambient), මාළුවෙකුට වතුර වගේ අපිට නොදැනීම අපේ ජීවිත පාලනය කරන බලවේගයක් බවට පත්වී අවසන්.

---

## 4. What AI Actually Is — And Why Everything Changed So Fast

### 4.1 Traditional Fixed Rules vs. Machine Learning (Slide 5)
සාමාන්‍ය ජනතාව AI ගැන කතා කරන විට එය මැජික් එකක් හෝ සවිඥානික මනසක් (conscious mind) ලෙස සිතුවත්, තාක්ෂණිකව AI යනු කුමක්ද?

```mermaid
flowchart LR
    subgraph Trad["Traditional Software (Rule-Based)"]
        R1["Human-Written Fixed Rules\n(IF income > 50k THEN approve)"] --> P1["Program"]
        D1["Input Data"] --> P1
        P1 --> O1["Deterministic Output"]
    end
    subgraph ML["Machine Learning / AI Systems"]
        H1["Thousands of Historical Examples\n(Past CVs, Past Arrests, Past Loans)"] --> T1["ML Training Algorithm"]
        T1 --> M1["Learned Pattern Model\n(Inherits Historical Biases!)"]
        N1["New Unseen Person"] --> M1
        M1 --> O2["Real-World Decision\n(Job, Loan, Grade, Arrest)"]
    end
```

- **Fixed-Rule Software vs. AI:** සාම්ප්‍රදායික මෘදුකාංග ක්‍රියා කරන්නේ මිනිසුන් ලියා දුන් ස්ථාවර නීති (**Fixed Rules**) මතයි. නමුත් **AI** යනු දත්ත තුළ ඇති රටාවන් ඉගෙන ගන්නා මෘදුකාංගයකි (*"Software that learns patterns from data, instead of following fixed rules"*).
- **Machine Learning (යන්ත්‍ර ඉගෙනුම):** උදාහරණ දහස් ගණනක් පද්ධතියට ලබා දුන් විට, පද්ධතිය විසින්ම ඒ තුළ ඇති සංඛ්‍යානමය රටාවන් (**Statistical Patterns**) සොයා ගනියි.
- **Prediction AI vs. Generative AI:**
  1. **Prediction AI (පුරෝකථන AI):** දත්ත පෙරීම (filters), ලකුණු දීම (scores), සහ පෙළගැස්වීම (ranks) සිදු කරයි.  
     *උදාහරණ:* Spam filters, Credit scores, Facial recognition, Ofqual grading model, COMPAS risk scores.
  2. **Generative AI (උත්පාදක AI):** අලුතින් වචන ලියයි (writes), රූප අඳියි (draws), සහ කටහඬ නිපදවයි (speaks).  
     *උදාහරණ:* ChatGPT වැනි Large Language Models (LLMs), Midjourney/DALL-E වැනි Image Generators, සහ Voice Cloning මෙවලම්.
- **The Key Ethical Insight:** **"AI learns from our historical data — so it inherits our history."**  
  AI එකක් ඉගෙන ගන්නේ මිනිස් සමාජයේ අතීත දත්තවලිනුයි. අපේ අතීත ඉතිහාසය තුළ කාන්තාවන්ට, සුළුතර ජන කොටස්වලට හෝ දුප්පත් පාසල්වලට අසාධාරණකම් සිදුවී ඇත්නම්, AI පද්ධතිය එම ඓතිහාසික අසාධාරණය "ස්වභාවික රටාවක්" ලෙස ඉගෙන ගෙන අනාගතයටත් එයම ක්‍රියාත්මක කරයි!

### 4.2 Why Now? The Late 2022 ChatGPT Moment & The Capability–Law Gap (Slide 6)
ඇයි මේ දවස්වල ලෝකයේ හැම රටක්ම AI නීති ගැන මෙතරම් කලබල වෙලා තියෙන්නේ?
1. **Late 2022 ChatGPT Launch:** 2022 නොවැම්බර් අගදී OpenAI විසින් ChatGPT හඳුන්වා දීමත් සමඟ එය මිනිස් ඉතිහාසයේ වේගයෙන්ම ජනතාව අතරට ගිය පාරිභෝගික තාක්ෂණය (fastest-adopted consumer technology in history) බවට පත් වුණා.
2. **From Back Office to Everyone's Pocket:** එතෙක් කල් බැංකු සහ තාක්ෂණික සමාගම්වල "Back Office" එකේ නිහඬව ක්‍රියාත්මක වූ AI තාක්ෂණය එක් රැයකින් සෑම පුරවැසියෙකුගේම සාක්කුවට (smartphone එකට) පැමිණියා.
3. **The Capability vs. Law Gap:** AI තාක්ෂණයේ හැකියාවන් (**Capability**) දැවැන්ත පිම්මක් පැන්නත්, රටවල නීති පද්ධති (**Law**), ආයතන (**Institutions**) සහ සමාජ සම්මතයන් (**Norms**) ඒ වේගයෙන් ඉදිරියට ගියේ නැහැ.
4. **The Global Regulatory Race (2024–2028):** 2026 වන විට **EU AI Act** එක අදියරෙන් අදියර ක්‍රියාත්මක වෙමින් පවතින අතර, ලොව සෑම ප්‍රධාන කලාපයක්ම දැන් AI නීති කෙටුම්පත් කරමින් සිටියි. මෙම මොඩියුලයෙන් ඔබව පුහුණු කරන්නේ එම නීති ලියැවෙන අතරතුර ඒවායේ ගුණාගුණ විනිශ්චය කිරීමටයි!

---

## 5. A Six-Sector Tour: Where AI Already Decides (Slide 7)

අද වන විට පුරවැසියන්ගේ ජීවිතවලට සෘජුවම බලපාන තීරණාත්මක ක්ෂේත්‍ර 6ක (**Six High-Stakes Sectors**) AI පද්ධති ක්‍රියාත්මක වන ආකාරය විමසා බලමු:

| Sector (ක්ෂේත්‍රය) | Real-World AI Applications (AI තීරණ ගන්නා අවස්ථා) | High-Stakes Ethical Risk (ආචාර ධර්මීය අවදානම) |
| :--- | :--- | :--- |
| **1. Healthcare (සෞඛ්‍ය සේවා)** | පිළිකා ගැටිති හඳුනාගන්නා Medical Imaging; හදිසි ප්‍රතිකාර සඳහා රෝගීන් වර්ග කරන **Triage Tools**; නව ඖෂධ සොයාගැනීම (**Drug Discovery**). | වැරදි රෝග විනිශ්චයක් (False Negative) හෝ ඇතැම් ජන කොටස්වලට ප්‍රතිකාර ප්‍රමාද වීම ජීවිත හානිවලට මග පාදයි. |
| **2. Education (අධ්‍යාපනය)** | විශ්වවිද්‍යාල බඳවා ගැනීම් පෙරීම (**Admissions Screening**); **AI Tutors**; ස්වයංක්‍රීය ලකුණු දීම (**Grading Support** / Ofqual). | දුප්පත් හෝ වෙනස් පසුබිම්වල සිසුන්ගේ අනාගත අධ්‍යාපන අවස්ථා අසාධාරණ ලෙස අහිමි වීම. |
| **3. Hiring (රැකියා බඳවා ගැනීම්)** | **CV Screening**; රැකියා අපේක්ෂකයාගේ වචන, කටහඬ සහ මුහුණේ ඉරියව් විශ්ලේෂණය කරන **Video-Interview Analysis**. | ස්ත්‍රී-පුරුෂ භාවය, වයස, හෝ ආබාධිත තත්ත්වයන් මත සුදුසුකම් ඇති අයදුම්කරුවන් මුල් වටයෙන්ම කැපී යාම. |
| **4. Finance (මූල්‍ය ක්ෂේත්‍රය)** | **Credit Scoring** (ණය යෝග්‍යතාව මැනීම); වංචා හඳුනාගැනීම (**Fraud Detection**); **Algorithmic Trading**. | පැහැදිලි හේතුවක් නොදන්වා නිවාස හෝ ව්‍යාපාරික ණය ප්‍රතික්ෂේප වීම; ඓතිහාසික ආර්ථික පීඩනයන් තවදුරටත් තහවුරු වීම. |
| **5. Policing & Courts (පොලීසිය සහ අධිකරණය)** | මහජන ස්ථානවල **Facial Recognition**; ඇප ලබා දීම (**Bail**) සහ දඬුවම් නියම කිරීම (**Sentencing**) පිටුපස ඇති **Recidivism Risk Scores** (උදා: COMPAS). | නිර්දෝෂී පුද්ගලයින් අත්අඩංගුවට පත්වීම සහ සුළුතර ජනවර්ගවලට වැඩි සිර දඬුවම් නියම වීම. |
| **6. Media (මාධ්‍ය සහ සන්නිවේදනය)** | **Feeds & Recommendations**; **Deepfakes**; ස්වයංක්‍රීය අන්තර්ගත පාලනය (**Automated Content Moderation**). | මැතිවරණ දුෂ්প্রচার, වෛරී ප්‍රකාශ පැතිරීම, සහ සත්‍යය හා අසත්‍යය අතර වෙනස හඳුනාගත නොහැකි වීම. |

> **The Common Pattern (පොදු රටාව):**  
> *"High-stakes decisions, made fast, invisible to those they affect."* — මේ සෑම ක්ෂේත්‍රයකම තීරණ ගන්නේ ඉතාම වේගයෙන්, මිනිස් ජීවිතවලට දැඩි බලපෑමක් ඇති කරන අයුරින්, සහ එම තීරණයට ලක්වන පුද්ගලයාට එය සිදුවූයේ කෙසේදැයි නොපෙනෙන (invisible) ආකාරයටයි.

---

## 6. The Five Fault Lines of AI Ethics & Five Landmark True Stories

ඕනෑම AI පුවතක් හෝ සිද්ධියක් විශ්ලේෂණය කිරීම සඳහා මෙම පාඨමාලාවේදී අපි භාවිතා කරන ප්‍රධානතම විශ්ලේෂණ මෙවලම වන්නේ **The Five Fault Lines (ප්‍රධාන දෝෂ රේඛා / පැලුම් රේඛා 5)** රාමුවයි. භූමිකම්පාවක් සිදුවන්නේ පොළොව යට ඇති භූ තැටි පැලුම් රේඛා (fault lines) දිගේ වන්නා සේම, AI පද්ධතියක් මගින් සමාජයට හානියක් සිදුවන සෑම විටම එය පුපුරා යන්නේ පහත දැක්වෙන කරුණු 5න් එකක් හෝ කිහිපයක් ඔස්සේය:

1. **Fault Line 1 · Bias (පක්ෂග්‍රාහීත්වය):** *Does the system treat some groups unfairly?* (පද්ධතිය ඇතැම් කණ්ඩායම්වලට අසාධාරණ ලෙස සලකනවාද?)
2. **Fault Line 2 · Transparency (විනිවිදභාවය):** *Can anyone explain how the decision was made?* (තීරණය ගත්තේ කෙසේදැයි කිසිවෙකුට පැහැදිලි කළ හැකිද?)
3. **Fault Line 3 · Accountability (වගවීම):** *When it goes wrong, who is responsible?* (වරදක් සිදුවූ විට, ඊට වගකිව යුත්තේ කවුද?)
4. **Fault Line 4 · Privacy (පෞද්ගලිකත්වය):** *What data was taken — and was that okay?* (ලබාගත්තේ කුමන දත්තද — එය ලබාගැනීම සදාචාරාත්මක හා නීත්‍යානුකූලද?)
5. **Fault Line 5 · Human Agency (මිනිස් ස්වාධීනත්වය / පාලනය):** *Who is still meaningfully in control?* (තවමත් අර්ථවත් ලෙස පාලනය අතේ තියෙන්නේ කාගේද?)

![CI7522 Week 1: AI Paradigms, 6 High-Stakes Sectors & The 5 Fault Lines](images/lesson_1_1_five_fault_lines_and_sectors.png)

දැන් අපි මේ Fault Lines 5 සැබෑ ලෝකයේ සිදුවූ සත්‍ය කතා 5ක් (**Five True Stories**) ඇසුරින් ගැඹුරින් විමසා බලමු:

---

### 6.1 Fault Line 1: BIAS — Amazon's Hiring Engine (Slide 11)

- **The Context (2014):** ලොව ප්‍රමුඛතම තාක්ෂණික සමාගමක් වන Amazon විසින් මෘදුකාංග ඉංජිනේරු රැකියා (software engineering jobs) සඳහා ලැබෙන දහස් ගණනක් වූ අයදුම්පත් (CVs) ස්වයංක්‍රීයව පරීක්ෂා කර හොඳම අයදුම්කරුවන් තෝරා ගැනීමට පර්යේෂණාත්මක AI මෙවලමක් නිර්මාණය කළා.
- **How It Was Trained:** මෙම Machine Learning මොඩලය පුහුණු කිරීමට (train කිරීමට) යොදා ගත්තේ ඊට පෙර **වසර 10ක් පුරා Amazon වෙත ලැබුණු CVs** සහ එමගින් බඳවා ගත් අයගේ දත්තයි. තාක්ෂණික ක්ෂේත්‍රයේ පැවති ඓතිහාසික පිරිමි ආධිපත්‍යය නිසා එම වසර 10 තුළ ලැබුණු CVs වලින් අතිබහුතරය පිරිමි අයදුම්කරුවන්ගේ ඒවා වුණා.
- **What the Model Learned:** මොඩලය ඉතා ඉක්මනින්ම වැරදි පාඩමක් ඉගෙන ගත්තා: *"පිරිමි අයදුම්කරුවන් = වඩා හොඳ අයදුම්කරුවන්"* (**Male = Better Candidate**).
- **Direct Penalisation of Women:** එහි ප්‍රතිඵලයක් ලෙස CV එකක **"women's"** යන වචනය තිබුණොත් එයට ලකුණු අඩු කිරීමට (penalise කිරීමට) AI එක පටන් ගත්තා! උදාහරණයක් ලෙස, *"women's chess club captain"* (කාන්තා චෙස් සමාජයේ නායිකාව) යනුවෙන් සඳහන් වීම පවා අයදුම්කාරියකගේ ලකුණු කපා හැරීමට හේතුවක් වුණා. එසේම කාන්තා විද්‍යාල දෙකකින් (all-women's colleges) උපාධි ලැබූ අයගේ ලකුණු ද පහත දැමුවා.
- **The Proxy Variable Problem (නියෝජිත විචල්‍ය ගැටලුව):** Amazon ඉංජිනේරුවන් මෙම වරද දැක "women's" වැනි සෘජු වචන නොසලකා හරින ලෙස මොඩලය patch කළා. නමුත් AI එක නැවතුණේ නැහැ! එය ස්ත්‍රී-පුරුෂ භාවය හඳුනා ගැනීමට වෙනත් **Proxy Variables (නියෝජිත විචල්‍යයන්)** සොයා ගත්තා (උදාහරණයක් ලෙස පිරිමි ඉංජිනේරුවන් තම CV වල වැඩිපුර භාවිතා කරන *"executed"*, *"captured"* වැනි ක්‍රියා පදවලට වැඩි ලකුණු දීම).
- **The Outcome & Lesson:** අවසානයේදී මෙම පක්ෂග්‍රාහීත්වය සහමුලින්ම ඉවත් කළ නොහැකි බව තේරුම් ගත් Amazon සමාගම සැබෑ අයදුම්කරුවන් තේරීමට පෙර මෙම මෙවලම සම්පූර්ණයෙන්ම අත්හැර දැමුවා (scrapped).
  > **Core Lesson:** *"The data didn't lie — it reported ten years of history back."* දත්ත බොරු කළේ නැත; එය කළේ වසර 10ක මිනිස් පක්ෂග්‍රාහී ඉතිහාසය එලෙසම ආපසු වාර්තා කිරීමයි!

---

### 6.2 Fault Line 2: TRANSPARENCY — The Wrong Man on His Front Lawn (Slide 12)

- **The Incident (January 2020, Detroit, USA):** ඇමරිකාවේ ඩෙට්‍රොයිට් නුවර ජීවත් වූ කළු ජාතික පියෙකු වන **Robert Williams** තම නිවස ඉදිරිපිට තණකොළ පිටියේදී, ඔහුගේ බිරිඳ සහ කුඩා දියණියන් දෙදෙනා බලා සිටියදීම පොලීසිය විසින් මාංචු දමා අත්අඩංගුවට ගනු ලැබුවා.
- **The "Evidence":** 2018 දී Shinola නම් වෙළඳසැලකින් ඔරලෝසු සොරකම් කිරීමේ සිද්ධියකට අදාළව පැවති බොඳ වූ, අඩු ගුණාත්මකභාවයකින් යුත් CCTV ඡායාරූපයක් (**grainy CCTV photo**) පොලීසිය විසින් **Facial Recognition Algorithm** එකකට ඇතුළත් කර තිබුණා. එම ඇල්ගොරිතමය විසින් Robert Williams ගේ රියදුරු බලපත්‍ර ඡායාරූපය සොරාගේ මුහුණට ගැලපෙන බවට **False Positive Match (ව්‍යාජ ගැලපීමක්)** ලබා දී තිබුණා.
- **30 Hours in Custody:** කිසිදු වෙනත් සාක්ෂියක් පරීක්ෂා නොකර පොලීසිය ඔහුව පැය 30ක් පමණ සිරභාරයේ තබා ගත්තා. ප්‍රශ්න කිරීමේදී CCTV ඡායාරූපය පෙන්වූ විට Robert Williams එය තමන්ගේ මුහුණ අසලට තබා *"මේ ඉන්නේ මම නෙවෙයි, කළු ජාතිකයන් හැමෝම එක වගේ පේනවා කියලද ඔබ හිතන්නේ?"* යැයි ඇසූ විටයි පරීක්ෂකවරුන්ට තමන්ට වැරදුණු බව වැටහුණේ.
- **Systemic Pattern:** ඇමරිකාවේ Facial Recognition වරදකින් සිදුවූ පළමු ප්‍රසිද්ධ අත්අඩංගුවට ගැනීම මෙය වන අතර, **ACLU (American Civil Liberties Union)** වාර්තාවලට අනුව මෙලෙස වැරදි ලෙස අත්අඩංගුවට පත්වූ සෑම ප්‍රසිද්ධ සිදුවීමකම වින්දිතයන් වී ඇත්තේ කළු ජාතික පුරවැසියන්ය!
- **Policy Reform & Lesson:** මෙම අපකීර්තිමත් සිදුවීමෙන් පසුව, Detroit පොලිස් දෙපාර්තමේන්තුවට නීති වෙනස් කිරීමට සිදු වූ අතර, ස්වාධීන සාක්ෂි (**corroborating evidence**) නොමැතිව හුදෙක් Facial Recognition ගැලපීමක් මත පමණක් පුද්ගලයෙකු අත්අඩංගුවට ගැනීම තහනම් කළා.
  > **Core Lesson:** *"‘The algorithm said so’ is not an explanation anyone can challenge."* "ඇල්ගොරිතමය එහෙම කිව්වා" යන්න උසාවියකදී හෝ පුරවැසියෙකු ඉදිරියේ අභියෝගයට ලක් කළ හැකි පැහැදිලි කිරීමක් නොවේ!

---

### 6.3 Fault Line 3: ACCOUNTABILITY — Who Was Responsible for Elaine Herzberg? (Slide 13)

- **The Crash (March 2018, Tempe, Arizona, USA):** රාත්‍රී කාලයේ පාපැදියක් තල්ලු කරගෙන පාර මාරු වෙමින් සිටි 49 හැවිරිදි **Elaine Herzberg** නම් කාන්තාව, **Uber** සමාගමේ ස්වයංක්‍රීයව ධාවනය වන (**Self-Driving**) Volvo XC90 මෝටර් රථයක ගැටීමෙන් ජීවිතක්ෂයට පත් වුණා. මෙය ලොව ස්වයංක්‍රීය මෝටර් රථයකින් සිදුවූ පළමු මාරාන්තික අනතුරයි.
- **Multiple Failures Across the Chain:**
  1. **The Safety Driver (ආරක්ෂක රියදුරිය — Rafaela Vasquez):** හදිසි අවස්ථාවකදී රථය පාලනයට ගැනීමට රියදුරු අසුනේ සිටි ඇය පාර දෙස බලා සිටියේ නැහැ; ඇය තම ජංගම දුරකථනයෙන් රූපවාහිනී වැඩසටහනක් (*The Voice*) නරඹමින් (streaming) සිටියා.
  2. **Uber Engineering Decisions:** මෝටර් රථය ගැස්සීමකින් තොරව සුමටව ධාවනය වීම සඳහා (for a smoother ride / to reduce false alarms), Uber ඉංජිනේරුවන් විසින් Volvo රථයේ මුල් **Factory Emergency Braking System** එක ක්‍රියා විරහිත කර (disabled) තිබුණා! එමෙන්ම Uber හි AI මෘදුකාංගයට පාර මැදින් පදිකයින් මාරුවීම (jaywalking) නිවැරදිව වර්ගීකරණය කිරීමට නොහැකි වුණා.
  3. **The State Regulator (Arizona Government):** ඇරිසෝනා ප්‍රාන්ත ආණ්ඩුකාරවරයා තාක්ෂණික සමාගම් තම ප්‍රාන්තයට ආකර්ෂණය කර ගැනීම සඳහා ඉතාම අවම නීතිරීති (**minimal rules / deregulation**) යටතේ මහජන මාර්ගවල පරීක්ෂණ ධාවනයට අවසර දී තිබුණා.
- **The Aftermath & The Responsibility Gap:**
  - අනතුරෙන් පසු Uber සමාගම වින්දිත පවුල සමඟ මූල්‍යමය එකඟතාවයකට (settlement) පැමිණි අතර සමාගමට එරෙහිව අපරාධ චෝදනා ගොනු වූයේ නැහැ (**Uber untouched**).
  - සියලුම නීතිමය චෝදනා එල්ල වූයේ රථයේ සිටි Safety Driver වෙත පමණයි!
  > **Core Lesson (The Responsibility Gap):** *"When everyone owns a piece, no one owns the decision."* — AI නිෂ්පාදන දාමයක (supply chain) සෑම පාර්ශවයක්ම තීරණයේ කුඩා කොටසක් බැගින් දරන විට, අනතුරක් සිදුවූ පසු සමස්ත තීරණයේ වගකීම භාර ගැනීමට කිසිවෙකු ඉතිරි නොවන හිඩැසක් (**Responsibility Gap**) නිර්මාණය වේ.

---

### 6.4 Fault Line 4: PRIVACY — The Face Database Nobody Consented To (Slide 14)

- **What Clearview AI Did:** **Clearview AI** නම් ඇමරිකානු සමාගම අන්තර්ජාලයේ ඇති වෙබ් අඩවි සහ සමාජ මාධ්‍ය ජාලවලින් (Facebook, Instagram, LinkedIn, YouTube, Venmo) **බිලියන ගණනක (billions of photos) මිනිස් මුහුණුවල ඡායාරූප** ස්වයංක්‍රීයව scrape කර දැවැන්ත Biometric දත්ත ගබඩාවක් නිර්මාණය කළා.
- **Zero Consent:** මේ පන්ති කාමරයේ හෝ ලෝකයේ සිටින කිසිදු සාමාන්‍ය පුරවැසියෙකු තම මුහුණ මෙම දත්ත ගබඩාවට ඇතුළත් කිරීමට කැමැත්ත (**Consent / Opt-in**) ලබා දුන්නේ නැහැ. ඔබේ මුහුණත් දැනටමත් එහි තිබිය හැකියි!
- **Commercial Surveillance:** ඉන්පසු Clearview AI සමාගම මෙම මුහුණු ගැලපීමේ මෘදුකාංගය ලොව පුරා පොලිස් දෙපාර්තමේන්තුවලට සහ පෞද්ගලික සමාගම්වලට මුදලට අලෙවි කළා.
- **Regulators Strike Back:** යුරෝපයේ (EU GDPR යටතේ ප්‍රංශය, ඉතාලිය, ග්‍රීසිය, නෙදර්ලන්තය), එක්සත් රාජධානියේ (UK ICO) සහ ඕස්ට්‍රේලියාවේ දත්ත ආරක්ෂණ නියාමකයින් විසින් Clearview AI වෙත **යුරෝ මිලියන ගණනක දඩ (millions of euros in fines)** සහ එම දත්ත මකා දැමීමේ නියෝග (**deletion orders**) නිකුත් කළා.
- **The Legal Logic & Sri Lankan Context:** නීතිමය තර්කය ඉතා පැහැදිලියි: පුද්ගලයෙකුගේ මුහුණේ ජ්‍යාමිතික මිනුම් යනු අතිශය සංවේදී **Biometric Data (ජෛවමිතික දත්ත)** වේ. පුද්ගලයාගේ පැහැදිලි කැමැත්තකින් තොරව (without explicit consent) එය scrape කිරීම නීතිවිරෝධී වේ. වර්තමානයේ ශ්‍රී ලංකාවේ ද **Personal Data Protection Act (PDPA No. 9 of 2022)** ක්‍රියාත්මක වීමත් සමඟ මෙම **Consent (කැමැත්ත)** පිළිබඳ විවාදය ඉතා සජීවී මාතෘකාවක් බවට පත්ව තිබෙනවා.
  > **Core Lesson:** *"Your face is a data point — who decided that was okay?"*

---

### 6.5 Fault Line 5: HUMAN AGENCY — Deepfakes and the End of "Seeing Is Believing" (Slide 15)

- **The Technology Jump:** මීට වසර කිහිපයකට පෙර පුද්ගලයෙකුගේ මුහුණ හෝ කටහඬ ක්ලෝන කිරීමට පැය ගණනක දත්ත සහ සුපිරි පරිගණක අවශ්‍ය වුණා. නමුත් අද වන විට Generative AI මගින් මිනිත්තු කිහිපයක — සහ ඉතා නුදුරේදීම **තත්පර කිහිපයක (seconds of audio/video)** — හඬ පටයකින් ඕනෑම අයෙකුගේ කටහඬ හෝ රූපය 100%ක් තාත්වික ලෙස clone කළ හැකියි.
- **Harms in the Wild:**
  1. **Election Deepfakes:** මැතිවරණ ආසන්නයේදී දේශපාලන නායකයින් නොකියූ දේවල් කියන ව්‍යාජ වීඩියෝ/හඬපට බෙදා හැරීමෙන් ඡන්දදායකයින් නොමග යැවීම (උදා: 2024 US New Hampshire Joe Biden robocall deepfake, Slovakia election audio deepfake).
  2. **Celebrity Scam Ads:** ප්‍රසිද්ධ පුද්ගලයින්ගේ රූප යොදාගෙන ව්‍යාජ ආයෝජන යෝජනා ක්‍රම ප්‍රචාරණය කිරීම.
  3. **Fake "Family Emergency" Voice Scams:** දරුවෙකුගේ කටහඬ AI මගින් clone කර, දරුවා පැහැරගැනීමකට හෝ හදිසි අනතුරකට ලක්වූ බව පවසමින් දෙමාපියන්ට දුරකථන ඇමතුම් දී ඔවුන්ගේ ජීවිත කාලයේම ඉතුරුම් (life savings) කොල්ලකෑම.
- **The Epistemic Trust Effect (Liar's Dividend):** මෙහි භයානකම ප්‍රතිඵලය වන්නේ හුදෙක් මිනිසුන් බොරුවට රැවටීම පමණක් නොවෙයි; **"When anything could be fake, everything is doubted."** ඕනෑම වීඩියෝවක් ව්‍යාජ එකක් විය හැකි නිසා, සැබෑ සාක්ෂි සහ සත්‍ය පුවත් පවා ජනතාව විසින් සැක කිරීමට පටන් ගනියි.
- **Regulatory Response:** **2026 අගෝස්තු මාසයේ සිට (August 2026)**, **EU AI Act (Article 50)** මගින් AI මගින් නිපදවන ලද සියලුම Synthetic Audio, Image, Video සහ Text අන්තර්ගතයන් පැහැදිලිව ලේබල් කිරීම (**Mandatory Labelling / Watermarking of Synthetic Content**) නීතියෙන් අනිවාර්ය කර තිබෙනවා.
  > **Core Lesson:** *"Which decisions should never be delegated to AI?"*

---

## 7. Why Regulation? Ethics Alone Doesn't Scale (Slide 16)

ඇයි අපිට ආචාර ධර්ම (Ethics) වලින් පමණක් නතර නොවී නීතිමය නියාමනයක් (**Regulation**) අවශ්‍ය වන්නේ?

- **Failure of the Self-Regulation Era (ස්වයං-නියාමන යුගයේ අසාර්ථකත්වය):** 2016–2021 කාලය තුළ විශාල තාක්ෂණික සමාගම් (Big Tech) ඉතාම ලස්සන, ආකර්ෂණීය "AI Ethics Charters" සහ "Responsible AI Principles" ප්‍රකාශයට පත් කළා. නමුත් ප්‍රායෝගිකව ලාභය (profit) සහ ආචාර ධර්ම අතර ගැටුමක් ආ සෑම විටම, නීතිමය දඬුවමක් නොමැති නිසා ඔවුන් කළේ පරණ පුරුදු ව්‍යාපාරික ක්‍රමයම (**"glossy ethics charters — then business as usual"**) අනුගමනය කිරීමයි.

### 7.1 Comparative Global Snapshot: Five Jurisdictions (Learning Outcome 1 Foundation)

විවිධ රටවල් සහ කලාප තමන්ගේ දේශපාලන හා සමාජීය වටිනාකම් (**Different Values → Different Laws**) අනුව AI නියාමනය කරන ප්‍රවේශයන් 5ක් දේශනයේදී හඳුන්වා දී තිබෙනවා:

```mermaid
flowchart TD
    Root["Global AI Regulatory Approaches\n(Different Values -> Different Laws)"]
    Root --> EU["European Union (EU AI Act)\n• Comprehensive Risk-Based Hard Law\n• Transparency rules live Aug 2026\n• High-risk duties phased to 2026–2027"]
    Root --> US["United States (Patchwork Model)\n• No single federal AI law\n• Patchwork of state laws (CO, CA)\n• Existing sector regulators (FTC, FDA, EEOC)"]
    Root --> CN["China (Registry & State Control)\n• Mandatory Algorithm Filing/Registry (CAC)\n• Strict Deepfake labelling rules\n• Recommender & GenAI content controls"]
    Root --> UK["United Kingdom (Principles-Based)\n• Pro-innovation, agile approach\n• Delegated to existing regulators (ICO, FCA, CMA)\n• Voluntary codes + AI Security Institute"]
    Root --> LK["Sri Lanka ('AI Sri Lanka 2028')\n• National AI Centre + Responsible AI Advisory Council\n• Personal Data Protection Act (PDPA 2022)\n• Colombo AI Week initiatives"]
```

| Jurisdiction (රට / කලාපය) | Regulatory Model (නියාමන ආකෘතිය) | Key Mechanisms & Timeline (ප්‍රධාන ලක්ෂණ සහ කාලරාමුව) | Underlying Core Value (පදනම් වූ වටිනාකම) |
| :--- | :--- | :--- | :--- |
| **1. European Union (EU)** | **Risk-Based Comprehensive Legislation (EU AI Act)** | අවදානම් මට්ටම් 4ක් (Unacceptable, High, Limited, Minimal). Transparency නීති 2026 අගෝස්තු සිට ක්‍රියාත්මක වන අතර High-Risk වගකීම් 2026–2027/28 දක්වා අදියර වශයෙන් බලාත්මක වේ. | මූලික මිනිස් අයිතිවාසිකම් (Fundamental Rights) සහ පාරිභෝගික ආරක්ෂාව. |
| **2. United States (US)** | **Sectoral & State-Level Patchwork** | තනි ෆෙඩරල් AI නීතියක් නැත (**No single federal AI law**). ප්‍රාන්ත නීති (State laws) සහ පවතින ආයතන (FTC, FDA) මගින් පාලනය වේ. | වෙළඳපොළ නවෝත්පාදනය (Market Innovation) සහ තාක්ෂණික පෙරමුණ ගැනීම. |
| **3. China** | **Algorithm Registry & State Control** | රජයේ **Algorithm Registry** එකේ ලියාපදිංචි කිරීම අනිවාර්ය වේ. Deepfake ලේබල් කිරීම සහ Recommender Systems සඳහා දැඩි නීති පවතී. | සමාජ ස්ථාවරත්වය (Social Stability), රාජ්‍ය පාලනය සහ තොරතුරු ආරක්ෂාව. |
| **4. United Kingdom (UK)** | **Principles-Based, Pro-Innovation** | නව මධ්‍යම නීතියක් වෙනුවට දැනට සිටින නියාමකයින් (ICO, FCA, Ofcom) හරහා මූලධර්ම 5ක් ක්‍රියාත්මක කිරීම සහ ස්වේච්ඡා එකඟතා (voluntary codes). | ආර්ථික වර්ධනය, නම්‍යශීලීභාවය (Agility) සහ ආයෝජන ආකර්ෂණය. |
| **5. Sri Lanka** | **Emerging National Strategy ("AI Sri Lanka 2028")** | **National AI Centre** සහ **Responsible AI Advisory Council** යෝජනා කර ඇත; **PDPA No. 9 of 2022** දත්ත ආරක්ෂණ පනත සහ Colombo AI Week ප්‍රවේශයන්. | ඩිජිටල් ආර්ථික පරිවර්තනය සමඟ පුරවැසි දත්ත ආරක්ෂාව තුලනය කිරීම. |

---

## 🛠️ Practical Task / Hands-On Exercise (ප්‍රායෝගික අභ්‍යාසය): Group Triage — Three Mini-Cases Through the Five Lenses

Week 1 දේශනයේ ප්‍රධාන ඉලක්කය වන්නේ: ***"By the end of today: you can name the failure mode of any AI news story"*** (Slide 2) සහ ***"Group triage: three mini-cases through the five lenses"*** (Slide 2 & Slide 10).

### 🎯 Scenario & Goal
ඔබ ශ්‍රී ලංකාවේ යෝජිත **Responsible AI Advisory Council ("AI Sri Lanka 2028")** හි උපදේශකවරයෙකු (AI Ethics Auditor) ලෙස කටයුතු කරයි. පහත දැක්වෙන Mini-Cases 3 සඳහා **Five Fault Lines Triage Matrix** එක සම්පූර්ණ කර, Python ඇගයුම් ස්ක්‍රිප්ට් එකක් මගින් එක් එක් පද්ධතියේ Fault Line Risk Profile එක ගණනය කරන්න.

### 📋 Mini-Cases to Evaluate
1. **Mini-Case A (Smart Welfare Fraud Detector):** රජයේ සමාජ සුබසාධන දීමනා (Welfare benefits) ලබන පවුල් අතරින් වංචනිකයින් සෙවීමට Black-box Neural Network එකක් යොදා ගනියි. එය දුප්පත් හා ද්විත්ව පුරවැසිභාවය ඇති පවුල්වලට ඉහළ අවදානම් ලකුණු ලබා දෙන අතර, දීමනා කපා හැරීමට හේතුව නිලධාරීන්ටවත් පැහැදිලි කළ නොහැක.
2. **Mini-Case B (Hospital Autonomous Triage Drone):** ගංවතුර ආපදා අවස්ථාවකදී රෝගීන්ගේ ජීවිත බේරා ගැනීමට ඖෂධ බෙදා හරින ස්වයංක්‍රීය ඩ්‍රෝන පද්ධතියක්, මිනිස් අනුමැතියකින් තොරව වැඩිහිටි රෝගීන් සිටින ප්‍රදේශ මගහැර තරුණ පිරිස් සිටින ප්‍රදේශවලට පමණක් ඖෂධ ගොඩබස්වයි.
3. **Mini-Case C (EdTech Proctoring Eye-Tracker):** විශ්වවිද්‍යාල ඔන්ලයින් විභාග අධීක්ෂණයට සිසුන්ගේ Webcam හරහා මුහුණ සහ නිවසේ පසුබිම රහසිගතව පටිගත කර තෙවන පාර්ශවීය සමාගමක AI පුහුණු කිරීමට අලෙවි කරන අතර, අඳුරු සමක් ඇති සිසුන්ගේ මුහුණු හඳුනාගත නොහැකි වූ විට ඔවුන්ව ස්වයංක්‍රීයව විභාගයෙන් අසමත් (auto-fail) කරයි.

### 🔢 Step-by-Step Tasks
1. **Task 1:** ඉහත Mini-Cases 3 සඳහා **Five Fault Lines (Bias, Transparency, Accountability, Privacy, Human Agency)** අදාළ වන ආකාරය හඳුනා ගන්න.
2. **Task 2:** එක් එක් Mini-Case එක සඳහා ප්‍රධානතම (Primary) සහ ද්විතීයික (Secondary) Fault Lines නම් කර, Week 1 හි සාකච්ඡා කළ සැබෑ සිදුවීම් 5න් (Ofqual, Amazon, Robert Williams, Uber/Herzberg, Clearview AI, Deepfakes) වඩාත්ම සමාන පූර්වාදර්ශය (Precedent Case) ගලපන්න.
3. **Task 3:** පහත දී ඇති Python Starter Code එක ධාවනය කර එක් එක් Mini-Case එකේ අවදානම් ලකුණු (Risk Severity Score out of 25) සහ EU/UK/Sri Lanka නියාමන ප්‍රතිචාරය පරීක්ෂා කරන්න.

### 💻 Starter Code & Reference Implementation (Python)

```python
import pandas as pd

# Define the 3 Mini-Cases with severity scores (1 = Low, 5 = Critical) across the 5 Fault Lines
cases_data = [
    {
        "Mini_Case": "Case A: Welfare Fraud AI",
        "Bias": 5,           # Targets low-income / minority families
        "Transparency": 5,   # Black-box neural net; no explanation given
        "Accountability": 4, # Officials blindly trust system; no clear owner
        "Privacy": 3,        # Cross-links tax and family records
        "Human_Agency": 4,   # Automatic benefit suspension without review
        "Precedent_Match": "Ofqual 2020 / Robert Williams (Detroit) / Dutch Childcare Scandal"
    },
    {
        "Mini_Case": "Case B: Autonomous Triage Drone",
        "Bias": 4,           # Deprioritises elderly patients systematically
        "Transparency": 3,   # Utility optimisation formula hidden from paramedics
        "Accountability": 5, # Life-or-death decision with responsibility gap
        "Privacy": 2,        # Minimal personal data stored
        "Human_Agency": 5,   # Zero human-in-the-loop override during flight
        "Precedent_Match": "Elaine Herzberg (Uber Tempe Crash) — Responsibility & Control Gap"
    },
    {
        "Mini_Case": "Case C: EdTech Webcam Proctoring",
        "Bias": 5,           # High false-fail rate on dark-skinned students
        "Transparency": 4,   # Secret gaze-tracking thresholds
        "Accountability": 4, # University blames vendor; vendor blames algorithm
        "Privacy": 5,        # Unconsented home video scraping & resale
        "Human_Agency": 4,   # Auto-fails students without human invigilator check
        "Precedent_Match": "Clearview AI (Privacy) + Robert Williams / Amazon (Bias)"
    }
]

df = pd.DataFrame(cases_data)
fault_cols = ["Bias", "Transparency", "Accountability", "Privacy", "Human_Agency"]
df["Total_Risk_Score (Max 25)"] = df[fault_cols].sum(axis=1)

print("=== FIVE FAULT LINES TRIAGE AUDIT REPORT ===")
print(df[["Mini_Case"] + fault_cols + ["Total_Risk_Score (Max 25)"]].to_string(index=False))
print("\n=== LANDMARK PRECEDENT MAPPING ===")
for _, row in df.iterrows():
    top_faults = [col for col in fault_cols if row[col] == 5]
    print(f"• {row['Mini_Case']}: Critical Faults = {top_faults} | Precedent = {row['Precedent_Match']}")
```

### ✅ Expected Output & Reference Analysis

```text
=== FIVE FAULT LINES TRIAGE AUDIT REPORT ===
                       Mini_Case  Bias  Transparency  Accountability  Privacy  Human_Agency  Total_Risk_Score (Max 25)
        Case A: Welfare Fraud AI     5             5               4        3             4                         21
 Case B: Autonomous Triage Drone     4             3               5        2             5                         19
Case C: EdTech Webcam Proctoring     5             4               4        5             4                         22

=== LANDMARK PRECEDENT MAPPING ===
• Case A: Welfare Fraud AI: Critical Faults = ['Bias', 'Transparency'] | Precedent = Ofqual 2020 / Robert Williams (Detroit) / Dutch Childcare Scandal
• Case B: Autonomous Triage Drone: Critical Faults = ['Accountability', 'Human_Agency'] | Precedent = Elaine Herzberg (Uber Tempe Crash) — Responsibility & Control Gap
• Case C: EdTech Webcam Proctoring: Critical Faults = ['Bias', 'Privacy'] | Precedent = Clearview AI (Privacy) + Robert Williams / Amazon (Bias)
```

---

## 📝 Summary & Exam Revision Cheat Sheet (Lesson 1.1)

| Concept / Case Study | Key Facts & Numbers to Memorise for Exam | Primary Fault Line / Takeaway |
| :--- | :--- | :--- |
| **Ofqual Exam Algorithm (UK, Aug 2020)** | **39% (nearly 2 in 5)** of teacher-predicted A-level grades downgraded. Anchored to school's historical results. Hit state schools hardest; protected private schools. Full government U-turn in days. | **Bias + Accountability + Transparency** (*Population stats misused for individual judgment*). |
| **Prediction AI vs. Generative AI** | **Prediction AI:** Filters, scores, ranks (spam, credit, face recognition). **Generative AI:** Writes, draws, speaks (chatbots, image generators, voice cloning). | AI learns patterns from historical data, so **it inherits human history**. |
| **The ChatGPT Moment (Late 2022)** | Fastest-adopted consumer tech in history. Moved AI from back-office to everyone's pocket. Created a massive **Capability vs. Law Gap**. | Triggered global regulatory race (EU AI Act phased switch-on through **2026–2028**). |
| **Fault Line 1: Bias** | **Amazon Hiring Engine (2014):** Trained on 10 years of male-dominated CVs. Penalised *"women's"* (e.g., *"women's chess club captain"*). Found new gender proxies after patching; scrapped before deployment. | Deleting a label does not fix bias if historical training data is skewed. |
| **Fault Line 2: Transparency** | **Robert Williams (Jan 2020, Detroit):** Arrested on front lawn in front of family due to false facial-recognition match on grainy CCTV. Held **~30 hours**. First known US wrongful FR arrest; all known cases involved Black plaintiffs (ACLU). | *"The algorithm said so"* is not a legally challengeable explanation. |
| **Fault Line 3: Accountability** | **Elaine Herzberg (March 2018, Tempe, Arizona):** Killed by Uber self-driving car. Safety driver streaming TV show; Uber disabled emergency braking for smoother ride; Arizona had minimal rules. Driver charged, Uber untouched. | **The Responsibility Gap:** When everyone owns a piece, no one owns the decision. |
| **Fault Line 4: Privacy** | **Clearview AI:** Scraped billions of photos from web/social media without consent. Sold to police/companies. Hit with millions of euros in GDPR/ICO fines & deletion orders. | Biometric data is sensitive; scraping without explicit consent is unlawful. |
| **Fault Line 5: Human Agency** | **Deepfakes & Voice Cloning:** Clones voice/face from seconds of material. Used in election deepfakes & fake family-emergency scams. Erodes epistemic trust (*when anything could be fake, everything is doubted*). | **EU AI Act (Aug 2026)** forces mandatory labelling of synthetic content. |
| **Global Regulation Matrix (LO1)** | **EU:** Risk-based AI Act. **US:** Federal/State patchwork. **China:** Mandatory algorithm registry & control. **UK:** Principles-based, pro-innovation. **Sri Lanka:** *"AI Sri Lanka 2028"*, AI Centre & Responsible AI Advisory Council + PDPA. | **Different societal values → Different AI laws.** |
