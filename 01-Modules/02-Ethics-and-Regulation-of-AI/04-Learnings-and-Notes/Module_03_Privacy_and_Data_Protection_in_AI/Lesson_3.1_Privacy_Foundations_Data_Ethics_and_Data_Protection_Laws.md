# Lesson 3.1: Privacy Foundations, Data Ethics Principles & Data Protection Laws (AI යුගයේ පෞද්ගලිකත්වයේ මූලධර්ම, දත්ත ආචාර ධර්ම සහ දත්ත ආරක්ෂණ නීති)

> **Module 03:** Data Privacy, Surveillance & Privacy-Enhancing Technologies  
> **Mapped Lecture Sources:**
> - `3_privacy.pdf` (Pages 1–11: Tech Company Trust Poll, Right to Be Let Alone vs. Informational Self-Determination, Privacy vs. Security Poll, 6 Data Ethics Principles Table, AI Mental Health App Design Workshop — 24 Student Cards, Realistic Informed Consent Debate & Priority Ranking)
> - `CI7522 Week2&3 - Ethical Landscape of AI.pdf` (Slides 17–19, 22: Privacy: Why It Matters, Contextual Integrity & Chilling Effect, Five Ways AI Eats Privacy, EU/UK GDPR & Sri Lanka PDPA Data Protection Law)

---

> [!TIP]
> **📚 Prerequisite / Dependency Lesson Series (පූර්ව අවශ්‍යතා පාඩම් මාලාව):**  
> මෙම පාඩමේදී සාකච්ඡා කෙරෙන **Re-identification Attacks (නැවත හඳුනාගැනීමේ ප්‍රහාර)**, **$k$-Anonymity**, **Differential Privacy (ආන්තරික පෞද්ගලිකත්වය)**, සහ **GDPR / Sri Lanka PDPA** නීතිමය ව්‍යුහයන් පිළිබඳව මූලික මට්ටමේ සිට ගැඹුරටම (Zero-to-Hero) ඉගෙන ගැනීමට පහත Dependency පාඩම් මාලාව කියවන්න:
> - [01_Anonymisation_Failures_Reidentification_and_k_Anonymity.md](../dependencies/Dep_04_Privacy_Enhancing_Technologies_and_Data_Protection_Law/01_Anonymisation_Failures_Reidentification_and_k_Anonymity.md)
> - [02_Differential_Privacy_and_Federated_Learning_From_Scratch.md](../dependencies/Dep_04_Privacy_Enhancing_Technologies_and_Data_Protection_Law/02_Differential_Privacy_and_Federated_Learning_From_Scratch.md)
> - [03_GDPR_Article_22_and_Global_Data_Protection_Architecture.md](../dependencies/Dep_04_Privacy_Enhancing_Technologies_and_Data_Protection_Law/03_GDPR_Article_22_and_Global_Data_Protection_Architecture.md)
> - [02_Kantian_Deontology_and_Rights_Based_Ethics.md](../dependencies/Dep_01_Philosophical_Foundations_and_Normative_Ethics/02_Kantian_Deontology_and_Rights_Based_Ethics.md)

---

## 1. හැඳින්වීම: Tech Companies ගැන මහජන විශ්වාසය බිඳවැටීම (Classroom Trust & Security Polls)

Artificial Intelligence (AI) පද්ධති ක්‍රියාත්මක වෙන්නේ දත්ත (Data) මතයි. නමුත් අපේ පෞද්ගලික දත්ත එකතු කරන සහ AI Models පුහුණු කරන ලෝකයේ ප්‍රධානතම තාක්ෂණික සමාගම් (Big Tech Companies) ගැන අද සමාජයේ තියෙන්නේ කොයි වගේ විශ්වාසයක්ද?

`3_privacy.pdf` දේශන මාලාව ආරම්භයේදීම සිසුන්ගෙන් (මුළු ප්‍රතිචාර $N = 20$) ඉතාම වැදගත් ප්‍රශ්න දෙකක් (Live Classroom Polls) අසනු ලැබුවා:

### Poll 1: *"Which tech company do you trust the most with your personal data?"* (`3_privacy.pdf` — Page 2)
ඔබේ පෞද්ගලික දත්ත සම්බන්ධයෙන් ඔබ වැඩියෙන්ම විශ්වාස කරන්නේ කුමන තාක්ෂණික සමාගමද?

| Tech Company / Option | Student Votes ($N = 20$) | Percentage (%) | විශ්ලේෂණය (Analytical Insight) |
| :--- | :---: | :---: | :--- |
| **"I trust literally nobody"** | **13** | **65%** | සිසුන්ගෙන් තුනෙන් දෙකකට ආසන්න පිරිසක් කිසිම තාක්ෂණික සමාගමක් විශ්වාස කරන්නේ නැහැ! |
| **Apple** | **5** | **25%** | Privacy-focused marketing සහ On-device processing නිසා සුළු පිරිසකගේ විශ්වාසය දිනා ඇත. |
| **Google** | **2** | **10%** | දෛනික සේවාවන්ගේ ප්‍රයෝජනවත් බව නිසා ඉතා සුළු විශ්වාසයක් පවතී. |
| **Amazon** | **0** | **0%** | 0% විශ්වාසයක් (E-commerce tracking, Ring cameras, Alexa). |
| **Meta (Facebook/Instagram/WhatsApp)** | **0** | **0%** | 0% විශ්වාසයක් (Cambridge Analytica සහ Ad-targeting ඉතිහාසය නිසා). |
| **TikTok** | **0** | **0%** | 0% විශ්වාසයක් (Aggressive behavioural tracking සහ Geopolitical සැකසංකා නිසා). |

### Poll 2: *"Would you trade some privacy for more security?"* (`3_privacy.pdf` — Page 4)
වැඩි ආරක්ෂාවක් (Security) වෙනුවෙන් ඔබේ පෞද්ගලිකත්වයෙන් (Privacy) කොටසක් කැප කිරීමට ඔබ සූදානම්ද?
- **Yes (ඔව්):** **14 votes (70%)**
- **No (නැහැ):** **6 votes (30%)**

> [!IMPORTANT]
> **The Privacy Paradox (පෞද්ගලිකත්වයේ විરોधाभासය):**  
> මේ Poll දෙක එකට තියලා බැලුවම හරිම අපූරු සමාජ විද්‍යාත්මක සත්‍යයක් පේනවා: එක පැත්තකින් මිනිස්සු **65% ක්ම** කියනවා තමන් කිසිම Tech Company එකක් විශ්වාස කරන්නේ නැහැ කියලා; හැබැයි අනිත් පැත්තෙන් **"Security (ආරක්ෂාව)"** හෝ **"Convenience (පහසුව)"** කියන වචනය ඉස්සරහට දැම්ම ගමන් **70% ක්ම** තමන්ගේ Privacy එක පාවා දෙන්න කැමති වෙනවා! රජයන් සහ මහා පරිමාණ සමාගම් **Mass Surveillance (මහා පරිමාණ නිරීක්ෂණ)** පද්ධති සමාජගත කරන්න පාවිච්චි කරන්නේ මන්න මේ මානසික හිදැසයි.

![Module 3.1: Privacy Foundations, Data Ethics Principles & How AI Erodes Privacy](images/lesson_3_1_privacy_principles_and_five_threats.png)

---

## 2. පෞද්ගලිකත්ව න්‍යායේ පදනම් කුළුණු තුන (Three Foundational Pillars of Privacy Theory)

"Privacy (පෞද්ගලිකත්වය)" කියන්නේ මොකක්ද? බොහෝ දෙනෙක් හිතන්නේ *"මම වැරැද්දක් කරන්නේ නැත්නම් මට හංගන්න දෙයක් නැහැ (If I have nothing to hide, I have nothing to fear)"* කියලයි. නමුත් Week 2&3 දේශනයේ Slide 17 පැහැදිලිවම අවධාරණය කරන පරිදි:

> **"Privacy is not about hiding wrongdoing — it is about autonomy: who gets to define you."**  
> *(පෞද්ගලිකත්වය යනු වැරදි සැඟවීම ගැන දෙයක් නොවේ — එය ඔබේ **Autonomy (ස්වාධීනත්වය / ස්වයං-තීරණ බලය)** ගැන දෙයකි: එනම්, ඔබ කවුදැයි නිර්වචනය කිරීමේ බලය ඇත්තේ කාටද යන්නයි.)*

නීති ඉතිහාසය සහ තාක්ෂණික දර්ශනය තුළ Privacy පිළිබඳ සංකල්පය ප්‍රධාන පියවර තුනක් ඔස්සේ විකාශනය වී තිබෙනවා (`3_privacy.pdf` Page 3 & `Week2&3` Slide 17):

```mermaid
flowchart LR
    P1["1. The Right To Be Let Alone (1890)\nWarren & Brandeis\n• Physical & Press Intrusion\n• Fails against invisible AI inference"] --> P2["2. Informational Self-Determination (1983)\nGerman Constitutional Court\n• Control over data collection & sharing\n• Fails due to technical literacy gap"]
    P2 --> P3["3. Contextual Integrity (2004+)\nHelen Nissenbaum\n• Role-appropriate information flows\n• Counters the Chilling Effect"]
    style P1 fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px
    style P2 fill:#fef3c7,stroke:#b45309,stroke-width:2px
    style P3 fill:#dcfce7,stroke:#15803d,stroke-width:2px
```

### Pillar 1: The Right To Be Let Alone (තනිව/නිදහසේ සිටීමේ අයිතිය — 1890, Samuel Warren & Louis Brandeis)
- **මූලික අර්ථ දැක්වීම (Core Definition):** 1890 දී *Harvard Law Review* සඟරාවට ලියූ ඓතිහාසික ලිපියකින් Samuel Warren සහ Louis Brandeis (පසුව US Supreme Court විනිසුරු) පෞද්ගලිකත්වය හැඳින්වූයේ **"The Right to be Let Alone" (පුද්ගලයෙකුගේ පෞද්ගලික ජීවිතයට බාහිරින් සිදුවන අනවසර ඇඟිලි ගැසීම්වලින් නිදහස්ව සිටීමේ අයිතිය)** ලෙසයි. එකල ක්ෂණික ඡායාරූප කැමරා (Instantaneous photographs) සහ පුවත්පත් (Yellow journalism) මගින් පෞද්ගලික නිවෙස්වල සිදුවන දේවල් ප්‍රසිද්ධ කිරීමට එරෙහිව මෙම අදහස ගොඩනැගුණා.
- **AI යුගයේදී මෙය අසාර්ථක වන්නේ ඇයි? (Why It Fails in the Age of AI):**
  - 1890 සංකල්පය ගොඩනැගී ඇත්තේ **භෞතික හෝ දෘශ්‍යමාන ඇඟිලි ගැසීම් (Physical or visible intrusion)** වටායි.
  - නමුත් අද ක්‍රියාත්මක වන **Invisible Data Collection (නොපෙනෙන දත්ත රැස්කිරීම)**, **Algorithmic Profiling (ඇල්ගොරිතම මගින් පුද්ගලයන් වර්ගීකරණය කිරීම)**, හෝ **AI Inferences (දත්ත මගින් අනුමාන ගොඩනැගීම)** වැනි දේවල්වලදී කිසිවෙකු ඔබේ නිවසේ දොර කඩාගෙන ඇතුළට එන්නේ නැහැ!
  - **Slide Example (`3_privacy.pdf` Page 3):** නිවසේ තබා ඇති **Smart Speaker (උදා: Amazon Alexa / Google Home)** උපාංගයක් ඔබේ පෞද්ගලික සංවාද නිහඬව පටිගත කරයි. එම දත්ත බාහිර පුද්ගලයෙකුට "Share" නොකළත්, AI පද්ධතියක් විසින් එය විශ්ලේෂණය කිරීම මගින්ම ඔබේ පෞද්ගලිකත්වය බිඳ වැටේ.

### Pillar 2: Informational Self-Determination (තොරතුරුමය ස්වයං-තීරණ අයිතිය — 1983, German Federal Constitutional Court)
- **මූලික අර්ථ දැක්වීම (Core Definition):** 1983 දී ජර්මානු ආණ්ඩුක්‍රම ව්‍යවස්ථා අධිකරණය (German Federal Constitutional Court) ජන සංගණන නඩු තීන්දුවේදී (*Volkszählungsurteil*) පෞද්ගලිකත්වය පිළිබඳ නවීන නිර්වචනයක් ඉදිරිපත් කළා. ඒ අනුව **Informational Self-Determination (තොරතුරුමය ස්වයං-තීරණ අයිතිය)** යනු තමන්ගේ පෞද්ගලික දත්ත එකතු කරන්නේ කෙසේද, සකසන්නේ (Process) කෙසේද සහ බෙදා හරින්නේ (Share) කවරෙකු සමඟද යන්න තීරණය කිරීමට සහ පාලනය කිරීමට පුද්ගලයාට ඇති මූලික අයිතියයි. (වත්මන් GDPR නීතියේ පදනම වැටුණේ මෙම සංකල්පයෙනි).
- **Slide Example (`3_privacy.pdf` Page 3):** රෝගියෙකුට තමන්ගේ **Health Records (සෞඛ්‍ය වාර්තා)** ලබා දිය යුත්තේ කාටද යන්න තීරණය කිරීමට හැකි විය යුතුය — උදාහරණයක් ලෙස තමන්ගේ වෛද්‍යවරයාට (Doctor) එය ලබා දීමටත්, තමන්ගේ සේවායෝජකයාට (Employer) එය ලබා නොදීමටත් රෝගියාට පාලනයක් තිබිය යුතුය.
- **AI යුගයේදී මෙහි ඇති සීමාව කුමක්ද? (Why It Struggles in the Age of AI):**
  - මෙම අයිතිය ප්‍රායෝගිකව භාවිතා කිරීමට නම්, දත්ත ගලා යන ආකාරය සහ Neural Networks දත්ත භාවිතා කරන ආකාරය තේරුම් ගැනීමට ඉහළ **Technical Literacy (තාක්ෂණික සාක්ෂරතාවයක්)** අවශ්‍ය වේ. සාමාන්‍ය ජනතාවගෙන් බහුතරයකට එවැනි තාක්ෂණික දැනුමක් හෝ පිටු ගණන් දිග Terms & Conditions කියවීමට හැකියාවක් නැහැ.

### Pillar 3: Contextual Integrity (සන්දර්භීය අඛණ්ඩතාව — Helen Nissenbaum) & The Chilling Effect (`Week2&3` Slide 17)
- **Contextual Integrity (සන්දර්භීය අඛණ්ඩතාව):** දාර්ශනික Helen Nissenbaum පෙන්වා දෙන පරිදි, මිනිසුන් තමන්ගේ දත්ත කිසිවෙකුට නොදී සම්පූර්ණයෙන්ම රහසිගතව තබා ගැනීමට උත්සාහ කරන්නේ නැහැ. ඒ වෙනුවට අපි බලාපොරොත්තු වන්නේ **එක් සමාජ භූමිකාවක් හෝ සන්දර්භයක් (Social Role / Context)** තුළ බෙදාගත් තොරතුරු, අපේ අවසරයකින් තොරව තවත් නුසුදුසු සන්දර්භයකට ගලා නොයනු ඇති බවයි.
  - *උදාහරණය:* ඔබ රෝගියෙකු (Patient) ලෙස වෛද්‍යවරයාට පවසන රෝග විස්තරය, රක්ෂණ සමාගමකට (Insurer) හෝ බැංකුවකට ගලා යාම **Contextual Integrity** උල්ලඝනය කිරීමකි.
- **Privacy විසින් ආරක්ෂා කරන මානුෂීය වටිනාකම් (What Privacy Protects — Slide 17):**
  1. **Dignity (මානව ගරුත්වය):** පුද්ගලයෙකු හුදු දත්ත ලක්ෂ්‍යයක් (Data point) බවට පත් නොකිරීම.
  2. **Free Thought and Association (නිදහසේ සිතීමේ සහ රැස්වීමේ අයිතිය):** රජයේ හෝ සමාගම්වල ඇසට හසුවේ යැයි බියෙන් තොරව අදහස් දැක්වීමේ නිදහස.
  3. **The Right to a Second Chance (දෙවන අවස්ථාවක් ලැබීමේ අයිතිය):** අතීතයේ සිදු වූ සුළු වරදක් හෝ අසාර්ථකත්වයක් සදාකාලිකවම AI ලකුණු පුවරුවක (Permanent algorithmic score) සටහන් වී අනාගත අවස්ථා අහිමි නොවීම.
- **The Chilling Effect (සිතිවිලි සහ හැසිරීම් ගල්ගැසීමේ/අඩපණ වීමේ බලපෑම):**
  - *"Being watched changes behaviour even when we're innocent — the chilling effect."* (Slide 17)
  - අපි කිසිම වරදක් නොකරන අහිංසක පුරවැසියන් වුණත්, "කවුරුහරි අපි දිහා බලාගෙන ඉන්නවා (Cameras / AI monitoring)" කියලා දැනුණු ගමන් අපි කතා කරන දේවල්, කියවන පොත්පත්, සොයන තොරතුරු සහ සහභාගී වන විරෝධතා පාලනය කරගන්න පෙළඹෙනවා. AI විසින් මෙම තර්ජනය **Population Scale (මුළු ජනගහනයේම පරිමාණයෙන්)** දහස් ගුණයකින් වේගවත් (Supercharge) කරයි.

---

## 3. AI විසින් පෞද්ගලිකත්වය ගිලගන්නා ආකාර පහ (Five Ways AI Eats Privacy — `Week2&3` Slide 19)

සාම්ප්‍රදායික පරිගණක දත්ත ගබඩාවකට (Database) වඩා AI පද්ධතියක් පෞද්ගලිකත්වයට තර්ජනයක් වන්නේ ඇයි? Slide 19 හි පෙන්වා දෙන පරිදි, AI පද්ධති පියවර 5 ක් ඔස්සේ පෞද්ගලිකත්වය විනාශ කරයි. මෙහි භයානකම ලක්ෂණය වන්නේ:

> **"Each step looks legal alone; together, it's surveillance."**  
> *(මෙහි එක් එක් පියවර තනි තනිව ගත් විට නීත්‍යානුකූල හා අහිංසක බව පෙනෙන්නට පුළුවන; නමුත් ඒ පහම එකතු වූ විට එය සම්පූර්ණ **Surveillance (ඔත්තු බැලීමේ/නිරීක්ෂණ ජාලයක්)** බවට පත්වේ.)*

```mermaid
flowchart LR
    S1["1. Collection\n(Silent capture:\nsensors, apps,\nloyalty cards)"] --> S2["2. Inference\n(Predict health,\npregnancy, politics\nfrom innocent likes)"]
    S2 --> S3["3. Identification\n(De-anonymising\n'anonymous' data:\nNetflix 2007)"]
    S3 --> S4["4. Profiling\n(Sorting citizens\nfor prices, policing,\npersuasion)"]
    S4 --> S5["5. Persuasion\n(Messages tuned\nto psychology ->\nManipulation)"]
    style S1 fill:#e0e7ff,stroke:#4338ca,stroke-width:2px
    style S2 fill:#fce7f3,stroke:#be185d,stroke-width:2px
    style S3 fill:#fef9c3,stroke:#a16207,stroke-width:2px
    style S4 fill:#ffedd5,stroke:#c2410c,stroke-width:2px
    style S5 fill:#fee2e2,stroke:#b91c1c,stroke-width:2px
```

### 1. Collection (දත්ත රැස්කිරීම — Silent Capture at Scale)
- ස්මාර්ට් ජංගම දුරකථන සංවේදක (Sensors), ජංගම යෙදුම් (Apps), සුපිරි වෙළඳසැල්වල **Loyalty Cards**, CCTV කැමරා සහ Web Trackers මගින් මිලියන ගණනක් මිනිසුන්ගේ දෛනික ජීවිතයේ සෑම තත්පරයක්ම නිහඬව සහ මහා පරිමාණයෙන් (At scale) ග්‍රහණය කර ගනී.

### 2. Inference (අනුමාන කිරීම — Predicting Data You Never Gave)
- ඔබ කිසිදාක සමාගමකට ලබා නොදුන් ඉතාම සංවේදී තොරතුරු, ඔබ ලබා දුන් ඉතා සාමාන්‍ය දත්ත (උදා: Social media likes, මිලදී ගත් භාණ්ඩ, ටයිප් කරන වේගය) ඇසුරින් Machine Learning මගින් නිවැරදිව අනුමාන කරයි.
- **උදාහරණ (Slide 19):** ඔබේ **සෞඛ්‍ය තත්ත්වය (Health)**, **දේශපාලන මතය (Politics)**, හෝ **ගැබ්ගැනීම් (Pregnancy)** පවා ඔබේ Facebook Likes හෝ සුපිරි වෙළඳසැල් මිලදී ගැනීම් (උදා: Target සමාගම විසින් උසස් පෙළ සිසුවියකගේ දෙමාපියන් දැනගැනීමටත් පෙර ඇය ගැබිනියක් බව Scent-free lotion සහ Vitamin මිලදී ගැනීම්වලින් අනුමාන කිරීම) මගින් හෙළි කර ගනී.

### 3. Identification / Re-identification (නැවත හඳුනාගැනීම — Breaking "Anonymous" Datasets)
- සමාගම් බොහෝ විට පවසන්නේ *"අපි ඔබේ නම සහ හැඳුනුම්පත් අංකය ඉවත් කර දත්ත Anonymise (නිර්නාමික) කර ඇත"* කියාය. නමුත් AI සහ Cross-referencing ඇල්ගොරිතම මගින් එවැනි "Anonymous" දත්ත ගබඩා නැවත පුද්ගලයාටම සම්බන්ධ කර හඳුනාගත (Re-identify) හැකිය.
- **Landmark Example — Netflix Prize Records (2007/2008):** Netflix සමාගම තමන්ගේ Movie Recommendation ඇල්ගොරිතමය දියුණු කිරීම සඳහා පරිශීලකයන් ලක්ෂ 5 කගේ නම් ඉවත් කරන ලද "Anonymous" චිත්‍රපට ශ්‍රේණිගත කිරීම් (Movie ratings) මිලියන 100 ක් ප්‍රසිද්ධ කළේය. පර්යේෂකයන් වන Arvind Narayanan සහ Vitaly Shmatikov විසින් ප්‍රසිද්ධ **IMDb** වෙබ් අඩවියේ පරිශීලකයන් ප්‍රසිද්ධියේ දමා තිබූ චිත්‍රපට Review කිහිපයක දින සහ ලකුණු (Quasi-identifiers) Netflix දත්ත සමඟ සැසඳීමෙන්, Netflix හි සිටි නිර්නාමික පරිශීලකයන් නිවැරදිව හඳුනාගෙන ඔවුන්ගේ දේශපාලන හා ලිංගික නැඹුරුතා හෙළිදරව් කළහ!

> [!TIP]
> **🔗 Deep-Dive Mathematical Link:**  
> **Quasi-Identifiers (QIs)** මගින් Anonymisation බිඳවැටෙන ආකාරය, Latanya Sweeney ගේ 87% US Population Re-identification පරීක්ෂණය සහ **$k$-Anonymity / $l$-Diversity** ගණිතමය ආරක්ෂණ ක්‍රම පිළිබඳ සම්පූර්ණ ගණනය කිරීම් සඳහා කියවන්න:  
> 👉 [01_Anonymisation_Failures_Reidentification_and_k_Anonymity.md](../dependencies/Dep_04_Privacy_Enhancing_Technologies_and_Data_Protection_Law/01_Anonymisation_Failures_Reidentification_and_k_Anonymity.md)

### 4. Profiling (පැතිකඩ ගොඩනැගීම සහ කාණ්ඩගත කිරීම — Sorting into Groups)
- AI පද්ධති විසින් පුරවැසියන්ව විවිධ අවදානම් සහ ආර්ථික කාණ්ඩවලට (Risk buckets / Segments) වර්ග කරයි.
- ඒ අනුව ඔබට භාණ්ඩයක් පෙන්වන **මිල (Dynamic Pricing)**, පොලීසිය ඔබ දෙස බලන ආකාරය (**Predictive Policing**), සහ ඔබට ණය හෝ රක්ෂණ ලබා දෙනවාද යන්න තීරණය වේ.

### 5. Persuasion (පෙළඹවීම සහ මනෝවිද්‍යාත්මක හැසිරවීම — Psychological Manipulation)
- අවසාන පියවරේදී, AI විසින් හඳුනාගත් ඔබේ මානසික දුර්වලතා, බිය සහ රුචිකත්වයන්ට (Psychological triggers) හරියටම ගැළපෙන පරිදි සකස් කළ පණිවිඩ (**Micro-targeted messages**) ඔබ වෙත එවයි. මෙහිදී **Privacy Loss (පෞද්ගලිකත්වය අහිමි වීම)** සෘජුවම **Manipulation (මිනිස් මනස හැසිරවීමක්)** බවට පරිවර්තනය වේ.

---

## 4. දත්ත ආචාර ධර්ම මූලධර්ම හය (Six Core Data Ethics Principles — `3_privacy.pdf` Slide 5)

පෞද්ගලික දත්ත සදාචාරාත්මකව පරිහරණය කිරීම සඳහා ප්‍රධාන **Data Ethics Principles (දත්ත ආචාර ධර්ම මූලධර්ම) 6 ක්** `3_privacy.pdf` හි 5 වන පිටුවේ වගුවක් ලෙස ඉදිරිපත් කර ඇත. එහි සෑම මූලධර්මයකම **Definition (අර්ථ දැක්වීම)**, **Ethical Rationale (සදාචාරාත්මක පදනම)** සහ **Concrete AI Example (ප්‍රායෝගික උදාහරණය)** පහත පරිදි වේ:

| # | Principle (මූලධර්මය) | Definition (අර්ථ දැක්වීම) | Ethical Rationale (සදාචාරාත්මක හේතුව / පදනම) | Concrete Lecture Example (`3_privacy.pdf` Slide 5) |
| :-: | :--- | :--- | :--- | :--- |
| **1** | **Ownership (දත්ත අයිතිය)** | පෞද්ගලික දත්ත පාලනය කරන්නේ කවුද සහ ඒ මත අයිතිවාසිකම් ඇත්තේ කාටද යන්න (*Who controls and has rights over personal data*). | තමන්ගේ දත්ත භාවිතා කරන්නේ කෙසේද යන්න තීරණය කිරීමේ අයිතිය අදාළ පුද්ගලයා සතු විය යුතුය (*Individuals should decide how it is used*). | **DNA data:** ජානමය දත්තවල (DNA data) සැබෑ අයිතිය ඇත්තේ කාටද? අදාළ පුද්ගලයාට සහ ඔහුගේ පවුලේ අයටද (Families), නැතහොත් පරීක්ෂණය කළ සමාගමටද (उदा: 23andMe)? |
| **2** | **Consent (කැමැත්ත / අනුමැතිය)** | දත්ත භාවිතය සඳහා පුද්ගලයන් නිදහසේ (Freely) සහ දැනුවත්ව (Knowingly) එකඟ විය යුතුය (*Individuals must freely and knowingly agree to data use*). | දැනුවත් තීරණ ගැනීමේ අයිතියට (Informed decision-making) ගරු කිරීම. | **Cookie banners:** වෙබ් අඩවිවල එන Cookie banners වලදී මිනිසුන්ට ඇත්තටම නිදහස් තේරීමක් (Choice) තිබේද, නැතහොත් වෙබ් අඩවියට පිවිසීමට නම් "Accept All" එබීමට බල කෙරේද? |
| **3** | **Minimization (දත්ත අවම කිරීම)** | ප්‍රකාශිත අරමුණ ඉටු කර ගැනීමට අත්‍යවශ්‍යම දත්ත පමණක් එකතු කිරීම (*Collect only data necessary for the stated purpose*). | දත්ත කාන්දු වීමේ අවදානම (Risk) අඩු කරන අතර සමාගම සහ පරිශීලකයා අතර ඇති **Power Imbalance (බල අසමතුලිතතාවය)** සීමා කරයි. | **A language-learning app:** භාෂාවක් ඉගෙන ගන්නා App එකකට (උදා: Duolingo) ඔබේ **GPS Location** එකට ප්‍රවේශය (Access) ඇත්තටම අවශ්‍යද? |
| **4** | **Purpose Limitation (අරමුණු සීමා කිරීම)** | දත්ත එකතු කරන ලද මුල් අරමුණ සඳහා පමණක්ම එම දත්ත භාවිතා කළ යුතුය (*Data should only be used for the purpose it was collected*). | **Mission Creep (අරමුණු ක්‍රමයෙන් පුළුල් වීම)** වළක්වන අතර **Contextual Integrity (සන්දර්භීය අඛණ්ඩතාව)** ආරක්ෂා කරයි. | **A fitness app:** ඔබේ දෛනික පියවර ගණන (Step-count data) මැනීමට ගත් Fitness app එකකට, එම දත්ත වෙනත් සමාගම්වලට (උදා: රක්ෂණ සමාගම්වලට) විකිණිය හැකිද? |
| **5** | **Transparency (විනිවිදභාවය)** | දත්ත එකතු කරන්නේ, ගබඩා කරන්නේ සහ භාවිතා කරන්නේ කෙසේදැයි පරිශීලකයන් දැන සිටිය යුතුය (*Users should know how data is collected, stored, and used*). | විශ්වාසය (Trust), වගවීම (Accountability) සහ දැනුවත් තේරීම (Informed choice) ගොඩනගයි. | **AI credit scoring systems:** මගේ බැංකු ණය ඉල්ලුම්පත ප්‍රතික්ෂේප වූයේ ඇයි? (*Why was I denied a loan?*) |
| **6** | **Accountability (වගවීම)** | දත්ත සදාචාරාත්මකව හැසිරවීම පිළිබඳව ආයතන වගකීම භාරගත යුතුය (*Organizations must be responsible for ethical handling of data*). | දත්ත අවභාවිතයකදී වින්දිතයන්ට සහන/වන්දි (Remedies), විශ්වාසය සහ සාධාරණත්වය තහවුරු කරයි. | **Biased outcomes:** පක්ෂග්‍රාහී තීරණයක් ගත් විට ඊට වගකිව යුත්තේ **"The Algorithm" (ඇල්ගොරිතමය)** ද, නැතහොත් එය නිර්මාණය කර භාවිතා කළ **සමාගම (Company)** ද? |

---

## 5. Design Workshop Analysis: AI මානසික සෞඛ්‍ය සහායක යෙදුමක් නිර්මාණය කිරීම (`3_privacy.pdf` Slides 6–8)

දත්ත ආචාර ධර්ම මූලධර්ම ප්‍රායෝගිකව පරීක්ෂා කිරීම සඳහා `3_privacy.pdf` හි 6 සිට 8 දක්වා පිටුවල ඉතාම වැදගත් Design Workshop එකක් සිදු කරන ලදී:

> **Workshop Prompt:** *"You are designing an AI-based mental health support app. What data should it collect?"*  
> (ඔබ AI මත පදනම් වූ මානසික සෞඛ්‍ය උපදේශන සහායක App එකක් නිර්මාණය කරයි. එය විසින් කුමන දත්ත එකතු කළ යුතුද?)

මෙහිදී සිසුන් විසින් Brainstorming මගින් යෝජනා කරන ලද **දත්ත ක්ෂේත්‍ර (Data Fields) 24 ම** දේශන සටහනේ (Slides 6–8) දැක්වේ. AI Ethics ඉංජිනේරුවෙකු ලෙස අපි මෙම යෝජිත දත්ත ක්ෂේත්‍ර 24 ම **Data Minimization**, **Purpose Limitation**, සහ **GDPR Article 9 (Special Category Data)** යන රාමු තුළින් විවේචනාත්මකව ඇගයීමට ලක් කරමු:

### සිසුන් යෝජනා කළ දත්ත ක්ෂේත්‍ර 24 හි සම්පූර්ණ වර්ගීකරණය සහ විශ්ලේෂණය

| Category | Student-Proposed Data Fields (Slides 6–8 හි සඳහන් සියලුම කාඩ්පත් 24) | Data Minimization & GDPR Special Category Audit |
| :--- | :--- | :--- |
| **A. Core Functional Data (අත්‍යවශ්‍ය හර දත්ත — Justified with Explicit Consent)** | 1. **Age Range** (නිශ්චිත උපන්දිනය වෙනුවට වයස් පරාසය)<br>2. **Language** (භාෂාව)<br>3. **Feeling as categorical** (දැනෙන හැඟීම් ප්‍රවර්ග ලෙස)<br>4. **Idea about Emotions** (*anxiety, sadness, stress, anger, etc.*)<br>5. **Frequency of Stress levels** (ආතති මට්ටම් ඇතිවන වාර ගණන)<br>6. **Sleep duration / quality** (නින්දේ කාලය සහ ගුණාත්මකභාවය) | ✅ **Keep (Minimised):** මානසික සෞඛ්‍ය සහාය ලබා දීමට (Mood tracking & coping prompts) මෙම දත්ත සෘජුවම අදාළ වේ. නිශ්චිත උපන්දිනය වෙනුවට **Age Range** ගැනීම ඉතා හොඳ **Data Minimization (Generalisation)** පියවරකි. |
| **B. Clinical & Wearable Biometric Data (වෛද්‍ය සහ ජෛවමිතික දත්ත — High Risk / Optional Only)** | 7. **History of mental health**<br>8. **Health history / Medical history**<br>9. **Mental exams**<br>10. **Medication** (භාවිතා කරන ඖෂධ)<br>11. **Outcomes of patients treatment**<br>12. **Heart Rate and Step Counts**<br>13. **Blood pressure level to stress level** | ⚠️ **Strictly Minimize / Tiered Opt-In (GDPR Art. 9 Special Category):** මේවා සියල්ලම **Sensitive Health Data** වේ. සාමාන්‍ය Chatbot සහායකයකට රුධිර පීඩනය (Blood pressure), Heart rate හෝ සම්පූර්ණ වෛද්‍ය ඉතිහාසය අත්‍යවශ්‍ය නොවේ. ඒවා එකතු කළහොත් Data Breach එකකදී දැඩි හානියක් සිදුවේ. අවශ්‍ය නම් පමණක් **On-device local processing** භාවිතා කළ යුතුය. |
| **C. Third-Party Clinical & Family Data (තුන්වන පාර්ශවීය සහ පවුලේ දත්ත — Severe Privacy Risk)** | 14. **GP data / Therapist Session data / related perceptions**<br>15. **Therapist name**<br>16. **Family's mental history** | ❌ **Reject / Extreme Caution:** **Family's mental history** එකතු කිරීමේදී පවුලේ අනෙක් සාමාජිකයන්ගෙන් Consent (කැමැත්ත) ගෙන නොමැත (Ownership & Third-party privacy breach). එසේම **GP/Therapist session notes** සහ **Therapist name** App එකකට ගැනීමෙන් රෝගී-වෛද්‍ය රහස්‍යභාවය (Clinical confidentiality) බිඳ වැටේ. |
| **D. Direct Identifiers & Demographic Proxies (සෘජු හඳුනාගැනීමේ සහ අනවශ්‍ය පෞද්ගලික දත්ත — Violates Minimization)** | 17. **Name and birth date** (නම සහ උපන්දිනය)<br>18. **Age** (නිශ්චිත වයස — Age Range ප්‍රමාණවත් විට)<br>19. **Age / gender / medical history (bundled)**<br>20. **Occupation** (රැකියාව)<br>21. **Relationship status** (විවාහක/අවිවාහක බව)<br>22. **Sexual orientation** (ලිංගික නැඹුරුතාව)<br>23. **Social behaviours** (සමාජ හැසිරීම්) | ❌ **Drop / Pseudonymise:** App එක භාවිතා කිරීමට පරිශීලකයාගේ සැබෑ නම සහ උපන්දිනය (**Name & DOB**) කිසිසේත්ම අවශ්‍ය නැත (Pseudonym / අන්වර්ථ නාමයක් ප්‍රමාණවත් වේ). **Sexual orientation** යනු GDPR Article 9 යටතේ අතිශය සංවේදී දත්තයකි. Name + DOB + Occupation + Sexual Orientation + Mental Health History එකම Database එකක තිබීම යනු Re-identification සහ Blackmail/Stigmatisation අවදානම උපරිම කිරීමකි! |

> [!WARNING]
> **Key Workshop Takeaway (සැලසුම් පාඩම):**  
> ඉංජිනේරුවන් සහ සිසුන් AI App එකක් සැලසුම් කරන විට පුරුද්දක් ලෙස *"අනාගතයේදී AI Model එකට ප්‍රයෝජනවත් වෙයි"* කියා සිතෙන සෑම දත්තයක්ම (Name, DOB, Sexual orientation, Family history, GP notes) එකතු කිරීමට පෙළඹේ. **Data Minimization** සහ **Purpose Limitation** මූලධර්මවලින් කරන්නේ *"මෙම දත්තය නැතිව App එකේ මූලික කාර්යය කළ නොහැකිද?"* යන ප්‍රශ්නය අසා අනවශ්‍ය සංවේදී දත්ත මුලදීම ඉවත් කිරීමයි.

---

## 6. විවාදය: AI යුගයේදී "Informed Consent (දැනුවත් කැමැත්ත)" යන්න ප්‍රායෝගිකද? (`3_privacy.pdf` Slides 10–11)

සාම්ප්‍රදායික නීතියේදී පෞද්ගලිකත්වය ආරක්ෂා කිරීමේ ප්‍රධානතම මෙවලම වූයේ **Informed Consent (දැනුවත් කැමැත්ත)** ලබා ගැනීමයි. නමුත් `3_privacy.pdf` හි 10 වන පිටුව මෙම ගැඹුරු ප්‍රශ්නය මතු කරයි:

> **Debate Question:** *"Is informed consent realistic in the age of AI, where algorithms process data in ways users cannot foresee?"*  
> (පරිශීලකයන්ට කලින් පුරෝකථනය කළ නොහැකි ආකාරවලින් ඇල්ගොරිතම මගින් දත්ත සකසන AI යුගයේදී, 'දැනුවත් කැමැත්ත' යන්න ප්‍රායෝගිකව වලංගුද?)

### "Yes" සහ "No" පාර්ශවයන්ගේ තර්ක (`3_privacy.pdf` Slide 10)

| Argument Side | Key Lecture Arguments (Slide 10) | ගැඹුරු පැහැදිලි කිරීම (In-Depth Explanation) |
| :--- | :--- | :--- |
| **🟢 For "Yes" (ඔව්, ප්‍රායෝගික කළ හැකිය)** | 1. **Better Transparency Tools & Explainable AI (XAI):** වඩාත් දියුණු විනිවිදභාවය පෙන්වන මෙවලම් සහ XAI මගින් පරිශීලකයන්ව බලගැන්විය (Empower) හැකිය.<br>2. **Dynamic Consent (ගතික කැමැත්ත):** කැමැත්ත යනු App එක Download කරන දවසේ එක් වරක් පමණක් ඔබන බොත්තමක් නොව, කාලයත් සමඟ පරිශීලකයාට තමන්ගේ මනාපයන් වෙනස් කළ හැකි **අඛණ්ඩ ක්‍රියාවලියක් (Ongoing process)** ලෙස ප්‍රතිනිර්මාණය කළ හැකිය. | පරිශීලකයාට තේරෙන සරල භාෂාවෙන් (Visual dashboards) තම දත්ත භාවිතා වන ආකාරය පෙන්වා, ඕනෑම මොහොතක නිශ්චිත AI භාවිතයන්ගෙන් ඉවත් වීමට (Granular opt-out) අවස්ථාව දීමෙන් Consent අර්ථවත් කළ හැකිය. |
| **🔴 For "No" (නැත, එය මිථ්‍යාවකි)** | 1. **Lack of Technical Knowledge:** තමන්ගේ දත්ත අනාගතයේදී කෙසේ භාවිතා වේදැයි පුරෝකථනය කිරීමට අවශ්‍ය තාක්ෂණික දැනුම බහුතරයක් ජනතාවට නොමැත.<br>2. **Unforeseeable AI Correlations:** AI පද්ධති විසින් එහි නිර්මාණකරුවන්ට (Developers) පවා කලින් දැකිය නොහැකි රටා සහ සහසම්බන්ධතා (Patterns and correlations) ඉගෙන ගනී. **"How can users consent to the unknown?" (නොදන්නා දෙයකට පරිශීලකයන් කැමැත්ත දෙන්නේ කෙසේද?)** | Deep Learning මාදිලියක් ඔබේ Keyboard typing වේගයෙන් ඔබට Parkinson's රෝගය වැළඳීමේ අවදානමක් ඇති බව හෙළි කරගන්නා බව Developer වත් මුලදී දන්නේ නැත්නම්, පරිශීලකයා දුන් "Consent" එක කිසිසේත්ම "Informed (දැනුවත්)" එකක් නොවේ! |

### Priority Ranking: Consent පමණක් ප්‍රමාණවත් නොවන විට මූලධර්මවල ප්‍රමුඛතා අනුපිළිවෙළ (`3_privacy.pdf` Slide 11)
"Consent Theatre" (බොරුවට 'I Agree' එබීම) මගින් පෞද්ගලිකත්වය ආරක්ෂා නොවන නිසා, ඉතිරි Data Ethics මූලධර්ම 5 ප්‍රමුඛතාවය (Priority) අනුව පෙළගස්වන ලද අනුපිළිවෙළ Slide 11 හි මෙසේ දක්වා ඇත:

1. **🥇 Rank 1 — Ownership (දත්ත අයිතිය):** දත්තවල පරම අයිතිය සමාගමට නොව පුද්ගලයාටම හිමිවීම (මූලිකම පදනම).
2. **🥈 Rank 2 — Transparency (විනිවිදභාවය):** රහසිගතව දත්ත සැකසීම තහනම් කර, සියලු ක්‍රියාවලීන් විවෘත කිරීම.
3. **🥉 Rank 3 — Accountability (වගවීම):** හානියක් වූ විට "පරිශීලකයා Consent දුන්නා" කියා ඇඟ බේරා ගැනීමට ඉඩ නොදී සමාගම නීතියෙන් වගකීමට බැඳ තැබීම.
4. **Rank 4 — Purpose Limitation (අරමුණු සීමා කිරීම):** එක් අරමුණකට ගත් දත්ත වෙනත් වාණිජ හෝ නිරීක්ෂණ අරමුණුවලට යොදාගැනීම තහනම් කිරීම.
5. **Rank 5 — Minimisation (දත්ත අවම කිරීම):** අනවශ්‍ය දත්ත එකතු කිරීම තාක්ෂණිකවම කපා හැරීම.

---

## 7. දත්ත ආරක්ෂණ නීතිය නිසි ලෙස: EU/UK GDPR සහ ශ්‍රී ලංකාවේ PDPA (`Week2&3` Slide 22)

ආචාර ධර්ම මූලධර්ම (Ethical Principles) සමාගම්වල හොඳ හිතට පමණක් භාර දිය නොහැක. ඒවාට නීතිමය දත් (Legal Bite) ලබා දෙන ප්‍රධාන නීති රාමු දෙකක් Slide 22 හි සංසන්දනය කරයි: **EU/UK GDPR (2018)** සහ **Sri Lanka Personal Data Protection Act (PDPA, 2021/2022)**.

```mermaid
flowchart TB
    subgraph GDPR["EU / UK GDPR (2018) — Global Gold Standard"]
        G1["7 Core Principles:\nLawful & fair · Purpose limitation · Minimisation ·\nAccuracy · Storage limits · Security · Accountability"]
        G2["Data Subject Rights:\nSee data · Correct · Erase · Portability · Object to profiling"]
        G3["Special Category Data:\nBiometrics, Health, Race, Politics need stronger justification"]
        G4["Legal Bite:\nFines up to 4% of global turnover (Meta €1.2bn in 2023)"]
    end
    subgraph SL["Sri Lanka PDPA (2021 / Act No. 9 of 2022)"]
        S1["Core Framework:\nMirrors GDPR principles & Data Subject Rights"]
        S2["Regulator:\nData Protection Authority (DPA) of Sri Lanka"]
        S3["Legal Bite:\nFines up to Rs 10 Million per non-compliance"]
    end
    WEAK["Universal Weak Point Everywhere (Slide 22):\n'Rights only protect people who know they have them!'"]
    GDPR --> WEAK
    SL --> WEAK
    style GDPR fill:#eff6ff,stroke:#2563eb,stroke-width:2px
    style SL fill:#fef3c7,stroke:#d97706,stroke-width:2px
    style WEAK fill:#fee2e2,stroke:#dc2626,stroke-width:2px
```

### 1. EU / UK General Data Protection Regulation (GDPR — 2018)
- **7 Core GDPR Principles (Article 5 මූලධර්ම 7):**
  1. **Lawfulness, Fairness and Transparency:** නීත්‍යානුකූලව, සාධාරණව සහ විනිවිදභාවයෙන් දත්ත සැකසීම.
  2. **Purpose Limitation:** නිශ්චිත, පැහැදිලි අරමුණු සඳහා පමණක් දත්ත එකතු කිරීම.
  3. **Data Minimisation:** අදාළ අරමුණට අත්‍යවශ්‍ය අවම දත්ත පමණක් ගැනීම.
  4. **Accuracy:** දත්ත නිවැරදිව හා යාවත්කාලීනව තබා ගැනීම.
  5. **Storage Limitation:** අරමුණ ඉටු වූ පසු දත්ත අනවශ්‍ය ලෙස දිගු කාලයක් ගබඩා කර නොතැබීම.
  6. **Integrity and Confidentiality (Security):** දත්ත කාන්දු වීම් සහ සයිබර් ප්‍රහාරවලින් ආරක්ෂා කිරීම.
  7. **Accountability:** ඉහත මූලධර්ම 6 ම පිළිපදින බව ඔප්පු කිරීමේ වගකීම Data Controller සතු වීම.
- **Data Subject Rights (පුරවැසියාට හිමි අයිතිවාසිකම් 5 — Slide 22):**
  1. **Right of Access (*See your data*):** සමාගමක් තමන් ගැන තබාගෙන සිටින දත්ත මොනවාදැයි ඉල්ලා බැලීමේ අයිතිය (Subject Access Request - SAR).
  2. **Right to Rectification (*Correct it*):** වැරදි දත්ත නිවැරදි කරවා ගැනීමේ අයිතිය.
  3. **Right to Erasure (*Erase it / Right to be Forgotten*):** තම දත්ත මකා දමන ලෙස ඉල්ලීමේ අයිතිය.
  4. **Right to Data Portability (*Take it elsewhere*):** තම දත්ත තවත් සේවාවකට ගෙන යා හැකි පොදු ආකෘතියකින් ලබා ගැනීමේ අයිතිය.
  5. **Right to Object to Profiling & Automated Decision-Making (Article 21 & 22):** තනිකරම ස්වයංක්‍රීය AI පද්ධතියක් මගින් තමන්ව Profiling කිරීමට සහ ප්‍රධාන තීරණ ගැනීමට විරුද්ධ වීමේ අයිතිය.
- **Special Category Data (Article 9 — අතිශය සංවේදී දත්ත):**
  - **Biometrics (මුහුණු සලකුණු, ඇඟිලි සලකුණු)**, **Health (සෞඛ්‍ය)**, **Race/Ethnicity (ජාතිය/වාර්ගිකත්වය)**, සහ **Political opinions (දේශපාලන මත)** යන දත්ත සැකසීම සාමාන්‍යයෙන් තහනම් වන අතර, ඒ සඳහා ඉතා ප්‍රබල නීතිමය සාධාරණීකරණයක් (Explicit consent හෝ Public health වැනි) අවශ්‍ය වේ.
- **Legal Bite (දැඩි දඬුවම්):**
  - නීතිය කඩ කරන සමාගම්වලට ඔවුන්ගේ ගෝලීය වාර්ෂික පිරිවැටුමෙන් **4% ක් (4% of global annual turnover)** හෝ **€20 Million** (වැඩි අගය) දක්වා දඩ නියම කළ හැකිය.
  - **2023 Meta Fine:** 2023 මැයි මාසයේදී යුරෝපීය පරිශීලක දත්ත නීතිවිරෝධී ලෙස ඇමරිකාවට මාරු කිරීම හේතුවෙන් අයර්ලන්ත Data Protection Commission (DPC) මගින් **Meta සමාගමට යුරෝ බිලියන 1.2 ක (€1.2 Billion) වාර්තාගත දඩයක්** නියම කළේය — GDPR යනු කඩදාසියකට පමණක් සීමා වූ නීතියක් නොවන බවට මෙය හොඳම සාක්ෂියයි!

### 2. Sri Lanka Personal Data Protection Act (PDPA — 2021 Bill / Act No. 9 of 2022)
- දකුණු ආසියාවේ පළමු පුළුල් දත්ත ආරක්ෂණ නීතිය ලෙස ශ්‍රී ලංකාවේ **Personal Data Protection Act (PDPA)** සම්මත විය.
- **ප්‍රධාන ලක්ෂණ (Slide 22):**
  - GDPR හා සමානවම දත්ත ආරක්ෂණ මූලධර්ම, Automated decision-making සීමාවන් සහ පුරවැසි අයිතිවාසිකම් (Data Subject Rights) ඇතුළත් වේ.
  - නීතිය ක්‍රියාත්මක කිරීම සඳහා ස්වාධීන **Data Protection Authority (DPA)** ආයතනයක් පිහිටුවා ඇත.
  - **Fines (දඩ මුදල්):** එක් කඩකිරීමකට **රුපියල් මිලියන 10 ක් (Rs 10 Million)** දක්වා දඩ නියම කළ හැකිය (නැවත නැවත කඩකළහොත් දෙගුණ වේ).

### 3. ලොව පුරාම දත්ත නීතිවල ඇති පොදු දුර්වලතාවය (The Weak Point Everywhere — Slide 22)
> **"The weak point everywhere: rights only protect people who know they have them."**  
> *(කොතැනත් පවතින දුර්වලතාවය නම්: අයිතිවාසිකම් මගින් ආරක්ෂා කරන්නේ තමන්ට එවැනි අයිතිවාසිකම් ඇති බව දන්නා මිනිසුන්ව පමණි!)*

ශ්‍රී ලංකාවේ හෝ UK හි පුරවැසියෙකුට නීති පොතෙන් කොතරම් ඉහළ අයිතිවාසිකම් ලබා දී තිබුණත්, AI පද්ධතියක් තමන්ව රහසිගතව Profile කර ඇති බව ඔහු නොදන්නේ නම් හෝ Subject Access Request එකක් දමන ආකාරය නොදන්නේ නම්, එම නීතියෙන් ප්‍රායෝගික ආරක්ෂාවක් නොලැබේ.

> [!TIP]
> **🔗 Deep-Dive Legal Link:**  
> **GDPR Article 22**, **SCHUFA CJEU (2023)** නඩු තීන්දුව සහ **Sri Lanka PDPA No. 9 of 2022** හි වගන්තිවල සම්පූර්ණ නීතිමය විශ්ලේෂණය සඳහා කියවන්න:  
> 👉 [03_GDPR_Article_22_and_Global_Data_Protection_Architecture.md](../dependencies/Dep_04_Privacy_Enhancing_Technologies_and_Data_Protection_Law/03_GDPR_Article_22_and_Global_Data_Protection_Architecture.md)

---

## 🛠️ Practical Task / Hands-On Exercise (ප්‍රායෝගික අභ්‍යාසය)

### Scenario / Goal
ඔබ ශ්‍රී ලංකාවේ සහ යුරෝපයේ (EU) පරිශීලකයන් ඉලක්ක කරගෙන නිර්මාණය කරන **"MindEase AI"** නමැති Mental Health Support Chatbot යෙදුමේ **Lead AI Ethics & Privacy Auditor** ලෙස කටයුතු කරයි. සංවර්ධන කණ්ඩායම (Dev Team) විසින් පරිශීලකයන්ගෙන් ක්ෂේත්‍ර 10 කින් යුත් JSON Payload එකක් එකතු කිරීමට සැලසුම් කර ඇත.

### Step-by-Step Tasks
1. Dev Team එක යෝජනා කර ඇති ක්ෂේත්‍ර 10 පරීක්ෂා කර, **Data Minimization** සහ **GDPR Article 9 / Sri Lanka PDPA Special Category Data** නීති අනුව ඒවා `KEEP_MINIMISED`, `PSEUDONYMISE_OR_GENERALISE`, හෝ `DROP_VIOLATION` ලෙස වර්ගීකරණය කරන Python Audit Script එකක් ලියන්න.
2. සෘජු හඳුනාගැනීමේ දත්ත (Direct Identifiers) ඉවත් කර, නිශ්චිත උපන්දිනය වෙනුවට **Age Range** ආදේශ කරන Data Minimisation Pipeline එකක් ක්‍රියාත්මක කරන්න.
3. Minimisation පෙර සහ පසු **Privacy Risk Score** එක ගණනය කර සංසන්දනය කරන්න.

### Starter Code & Reference Solution (Python)

```python
import hashlib
from datetime import datetime

# Raw JSON payload proposed by the Junior Dev Team (from Workshop Slides 6-8)
raw_user_payload = {
    "full_name": "Kasun Perera",
    "birth_date": "1998-04-15",
    "gps_coordinates": "6.9271° N, 79.8612° E",
    "sexual_orientation": "Heterosexual",
    "family_mental_history": "Uncle had clinical depression",
    "therapist_session_notes": "Patient discussed childhood trauma with Dr. Silva",
    "language": "Sinhala",
    "emotion_category": "Anxiety",
    "stress_frequency_per_week": 4,
    "sleep_hours_avg": 5.5
}

# Field risk taxonomy based on GDPR Art. 5(1)(c) Minimization & Art. 9 Special Category
FIELD_POLICY = {
    "full_name":               ("PSEUDONYMISE", 8,  "Direct PII — replace with salted hash ID"),
    "birth_date":              ("GENERALISE",   6,  "Quasi-identifier — convert to coarse Age Range"),
    "gps_coordinates":         ("DROP",         9,  "Violates Minimization — mental health chat doesn't need live GPS"),
    "sexual_orientation":      ("DROP",         10, "GDPR Art. 9 Special Category — unnecessary for mood support"),
    "family_mental_history":   ("DROP",         10, "Third-party unconsented genetic/family data (Ownership violation)"),
    "therapist_session_notes": ("DROP",         10, "Violates Contextual Integrity & clinical confidentiality"),
    "language":                ("KEEP",         1,  "Necessary for localised chatbot responses"),
    "emotion_category":        ("KEEP",         4,  "Core functional input (requires explicit consent & encryption)"),
    "stress_frequency_per_week":("KEEP",        3,  "Core functional input for longitudinal stress tracking"),
    "sleep_hours_avg":         ("KEEP",         2,  "Relevant lifestyle metric for mental wellbeing prompts")
}

def minimise_mental_health_payload(payload: dict) -> tuple[dict, int, int]:
    raw_risk = sum(FIELD_POLICY[k][1] for k in payload)
    minimised = {}
    minimised_risk = 0

    for field, value in payload.items():
        action, risk, reason = FIELD_POLICY[field]
        print(f"[{action:<12}] {field:<25} | Risk={risk:<2} | {reason}")
        
        if action == "KEEP":
            minimised[field] = value
            minimised_risk += risk
        elif action == "PSEUDONYMISE":
            # One-way salted hash instead of storing real name
            minimised["user_pseudo_id"] = hashlib.sha256((value + "_salt_2026").encode()).hexdigest()[:12]
            minimised_risk += 1
        elif action == "GENERALISE":
            # Convert exact birth date to coarse Age Range (Slide 6 card: "Age Range")
            birth_year = int(value.split("-")[0])
            age = 2026 - birth_year
            age_band = "18-24" if age < 25 else ("25-34" if age < 35 else "35+")
            minimised["age_range"] = age_band
            minimised_risk += 1
        # DROP fields are completely omitted!

    return minimised, raw_risk, minimised_risk

print("=== AI MENTAL HEALTH APP: DATA MINIMISATION AUDIT ===")
clean_data, before_score, after_score = minimise_mental_health_payload(raw_user_payload)
print("\nMinimised Payload Stored:", clean_data)
print(f"Total Privacy Risk Score Reduced: {before_score} -> {after_score} "
      f"({(1 - after_score/before_score)*100:.1f}% risk reduction!)")
```

### Expected Output
```text
=== AI MENTAL HEALTH APP: DATA MINIMISATION AUDIT ===
[PSEUDONYMISE] full_name                 | Risk=8  | Direct PII — replace with salted hash ID
[GENERALISE  ] birth_date                | Risk=6  | Quasi-identifier — convert to coarse Age Range
[DROP        ] gps_coordinates           | Risk=9  | Violates Minimization — mental health chat doesn't need live GPS
[DROP        ] sexual_orientation        | Risk=10 | GDPR Art. 9 Special Category — unnecessary for mood support
[DROP        ] family_mental_history     | Risk=10 | Third-party unconsented genetic/family data (Ownership violation)
[DROP        ] therapist_session_notes   | Risk=10 | Violates Contextual Integrity & clinical confidentiality
[KEEP        ] language                  | Risk=1  | Necessary for localised chatbot responses
[KEEP        ] emotion_category          | Risk=4  | Core functional input (requires explicit consent & encryption)
[KEEP        ] stress_frequency_per_week | Risk=3  | Core functional input for longitudinal stress tracking
[KEEP        ] sleep_hours_avg           | Risk=2  | Relevant lifestyle metric for mental wellbeing prompts

Minimised Payload Stored: {'user_pseudo_id': '8f4c19e03b2a', 'age_range': '25-34', 'language': 'Sinhala', 'emotion_category': 'Anxiety', 'stress_frequency_per_week': 4, 'sleep_hours_avg': 5.5}
Total Privacy Risk Score Reduced: 63 -> 11 (82.5% risk reduction!)
```

---

## 📝 Summary & Exam Revision Cheat Sheet (විභාග පුනරීක්ෂණ සාරාංශය)

| Topic / Concept | Key Facts, Definitions & Numbers to Remember for the Exam |
| :--- | :--- |
| **Tech Trust vs. Security Polls** | • **Trust Poll:** "I trust literally nobody" = **13/20 (65%)**, Apple = 5, Google = 2, Amazon/Meta/TikTok = **0**.<br>• **Security Trade-off Poll:** **14 Yes (70%)** vs. **6 No (30%)** would trade privacy for security. |
| **Three Pillars of Privacy Theory** | 1. **Right to Be Let Alone (1890, Warren & Brandeis):** Freedom from intrusion; fails against invisible AI inferences (e.g., Smart speakers).<br>2. **Informational Self-Determination (1983, German Court):** Right to control collection/sharing of data (Doctor vs. Employer); requires technical literacy.<br>3. **Contextual Integrity (Nissenbaum) & Chilling Effect:** Role-appropriate flows; being watched changes innocent behaviour. |
| **Five Ways AI Eats Privacy** | **1. Collection** (sensors/loyalty cards) $\rightarrow$ **2. Inference** (predicting health/pregnancy/politics from likes) $\rightarrow$ **3. Identification** (de-anonymising Netflix 2007 dataset) $\rightarrow$ **4. Profiling** (sorting for prices/policing) $\rightarrow$ **5. Persuasion** (psychological manipulation). *"Each step looks legal alone; together, it's surveillance."* |
| **Six Data Ethics Principles & Priority Rank** | When **Consent** (cookie banners) fails due to unseen AI correlations, rank by priority:<br>**1. Ownership** (DNA data) $\rightarrow$ **2. Transparency** (credit loan denial) $\rightarrow$ **3. Accountability** (company vs. algorithm) $\rightarrow$ **4. Purpose Limitation** (fitness app selling steps) $\rightarrow$ **5. Minimisation** (language app asking for GPS). |
| **GDPR (2018) vs. Sri Lanka PDPA (2021/2022)** | • **GDPR:** 7 principles, 5 rights, Special Category data (biometrics, health, race, politics), fines up to **4% global turnover** (**Meta €1.2bn fine in 2023**).<br>• **Sri Lanka PDPA:** Data Protection Authority (DPA), similar rights, fines up to **Rs 10 million**.<br>• **Universal Weak Point:** *"Rights only protect people who know they have them."* |
