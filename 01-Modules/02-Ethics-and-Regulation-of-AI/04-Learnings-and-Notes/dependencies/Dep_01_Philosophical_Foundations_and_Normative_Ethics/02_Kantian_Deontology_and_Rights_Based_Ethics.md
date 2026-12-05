# Dependency Lesson 02: Kantian Deontology & Rights-Based Ethics in AI

> [!NOTE]
> **🎯 Purpose of This Zero-to-Hero Dependency Guide:**
> පසුගිය පාඩමෙන් අපි දුටුවා **Utilitarianism (උපයෝගිතාවාදය)** මඟින් "බහුතරයේ යහපත" වෙනුවෙන් සුළුතරයේ අයිතිවාසිකම් බිල්ලට දීමේ අවදානමක් ඇති බව. එසේනම්, ප්‍රතිඵලය කුමක් වුවත් **කිසිම හේතුවක් මත කඩ නොකළ යුතු සදාචාරාත්මක යුතුකම් (Moral Duties)** සහ **මානව අයිතිවාසිකම් (Human Rights)** පදනම් කරගත් ආචාර ධර්ම පද්ධතිය කුමක්ද? මෙම පාඩමෙන් අපි **Immanuel Kant** ගේ **Deontology (යුතුකම්වාදය)**, **Categorical Imperative (නිරපේක්ෂ ආඥාව)** සහ **Rights-Based Ethics (අයිතිවාසිකම් පදනම් කරගත් ආචාර ධර්ම)** මුල සිටම සරලව ඉගෙන ගනිමු.

---

## 1. Deontology (යුතුකම්වාදය) යනු කුමක්ද?

**Deontology (යුතුකම්වාදය)** යන වචනය බිඳී ඇත්තේ ග්‍රීක භාෂාවේ *"Deon"* (Duty / යුතුකම) සහ *"Logos"* (Science / අධ්‍යයනය) යන වචන දෙකෙනි.
- **Consequentialism** අසන්නේ: *"මෙම ක්‍රියාවෙන් ලැබෙන අවසාන ප්‍රතිඵලය (Outcome) හොඳද?"* කියායි.
- **Deontology** අසන්නේ: *"ප්‍රතිඵලය කුමක් වුවත්, මෙම ක්‍රියාවම (The Action Itself) සදාචාරාත්මක රීතියකට හෝ යුතුකමකට එකඟද?"* කියායි.

> [!IMPORTANT]
> **Deontological Moral Constraints (යුතුකම්වාදී සීමාවන්):**
> Deontology වලට අනුව සමහර ක්‍රියාවන් (උදා: බොරු කීම, වංචා කිරීම, අහිංසක පුද්ගලයෙකුට දඬුවම් කිරීම, කැමැත්තකින් තොරව පුද්ගලික දත්ත සොරකම් කිරීම) **Intrinsically Wrong (සහජයෙන්ම වැරදි)** වේ. එවැනි ක්‍රියාවකින් ලාභයක් හෝ බහුතරයකට වාසියක් ලැබුණත් එය සදාචාරාත්මකව අනුමත කළ නොහැක!

---

## 2. Immanuel Kant (1724–1804) සහ Good Will (යහපත් චේතනාව / යුතුකම)

ජර්මානු දාර්ශනික **Immanuel Kant** 1785 දී රචනා කළ ***Groundwork of the Metaphysics of Morals*** කෘතිය නූතන යුතුකම්වාදයේ සහ යුරෝපීය නීති පද්ධතියේ (විශේෂයෙන්ම **GDPR** සහ **EU AI Act** හි මූලික පදනම) මුල්ගල ලෙස සැලකේ.

Kant පෙන්වා දුන්නේ:
1. **Good Will & Duty (*Pflicht*):** යම් ක්‍රියාවකට සැබෑ සදාචාරාත්මක වටිනාකමක් ලැබෙන්නේ එය වාසියක් බලාපොරොත්තුවෙන් නොව, **Duty (යුතුකම)** උදෙසාම සිදු කළ විට පමණි.
2. **Hypothetical Imperative (කොන්දේසි සහිත ආඥාව) vs. Categorical Imperative (නිරපේක්ෂ ආඥාව):**
   - **Hypothetical Imperative:** *"ඔබට $X$ අවශ්‍ය නම්, $Y$ කරන්න"* (උදා: *"ඔබට EU AI Act දඩයෙන් බේරීමට අවශ්‍ය නම්, Bias Audit එකක් කරන්න"*). මෙය ලාභය හෝ බිය මත පදනම් වූවකි.
   - **Categorical Imperative (CI):** *"කිසිදු කොන්දේසියකින් තොරව, සෑම බුද්ධිමත් ජීවියෙකුම අනිවාර්යයෙන්ම පිළිපැදිය යුතු නිරපේක්ෂ සදාචාරාත්මක නීතිය."*

![Normative Ethics Overview](images/dep_01_normative_ethics_overview.png)

---

## 3. Kant ගේ Categorical Imperative (නිරපේක්ෂ ආඥාව) හි ප්‍රධාන සූත්‍ර 2

AI පද්ධතියක් හෝ ඇල්ගොරිතමයක් Kantian Deontology පරීක්ෂණයෙන් සමත් වේදැයි බැලීමට Kant ගේ ප්‍රධාන සූත්‍ර දෙක (**Formulations**) භාවිතා කරයි:

```mermaid
flowchart TD
    CI["Kant's Categorical Imperative (නිරපේක්ෂ ආඥාව)"] --> F1["Formula 1: Universalizability Principle<br/>(විශ්වීයකරණ මූලධර්මය)<br/>'Can your algorithm's rule be applied universally to EVERYONE without logical contradiction?'"]
    CI --> F2["Formula 2: Formula of Humanity<br/>(මනුෂ්‍යත්වයේ මූලධර්මය)<br/>'Does your AI treat humans as ENDS in themselves, or merely as MEANS / statistical tools?'"]

    F1 --> Ex1["Ofqual 2020 Test:<br/>If every school were a new school with no historical data, the algorithm grades NOBODY! -> FAILS Formula 1"]
    F2 --> Ex2["Ofqual 2020 & Clearview AI Test:<br/>Downgrading students to hit macro inflation targets or scraping faces without consent -> FAILS Formula 2"]
```

### 3.1 Formula 1: The Principle of Universalizability (විශ්වීයකරණ මූලධර්මය)
> *"Act only according to that maxim whereby you can at the same time will that it should become a universal law."*
> (ඔබ ක්‍රියා කරන රීතිය හෙවත් **Maxim** එක, ලෝකයේ සෑම කෙනෙකුටම සහ සෑම අවස්ථාවකටම අදාළ වන **විශ්වීය නීතියක් (Universal Law)** බවට පත් වුවහොත්, එය තර්කානුකූලව පරස්පර විරෝධී නොවී පැවතිය හැකිදැයි පරීක්ෂා කරන්න.)

#### Step-by-Step Kantian Universalizability Test in AI:
1. **Step 1 (State the Maxim / Algorithmic Rule):** ඔබගේ AI පද්ධතිය අනුගමනය කරන මූලික රීතිය ලියන්න.
2. **Step 2 (Universalize It):** ලෝකයේ සෑම පුද්ගලයෙකුම, සෑම සමාගමක්ම, හෝ සෑම පාසලක්ම එම රීතියට යටත් වන බව සිතන්න.
3. **Step 3 (Check for Contradiction):** එවිට එම පද්ධතිය තර්කානුකූලව බිඳ වැටෙනවාද (**Contradiction in Conception**)?

#### Real AI Proofs Using Formula 1:
- **Case A — Fake AI Content & Deepfakes:**
  - *Maxim:* *"මගේ දේශපාලන හෝ මූල්‍ය වාසිය සඳහා මම AI Deepfakes භාවිතා කර මහජනතාව රවටමි."*
  - *Universalization:* සෑම කෙනෙකුම සෑම විටම AI Deepfakes හරහා බොරු ප්‍රචාරය කළහොත්, කිසිවෙකු කිසිදු වීඩියෝවක් හෝ ප්‍රවෘත්තියක් විශ්වාස නොකරන තත්ත්වයක් (**Epistemic Collapse**) උදා වේ. කිසිවෙකු වීඩියෝ විශ්වාස නොකරන ලෝකයක Deepfake එකකින් කිසිවෙකුව රැවටිය නොහැක! එබැවින් එය තර්කානුකූලව ස්වයං-පරස්පර විරෝධී (**Self-contradictory**) වේ.
- **Case B — UK Ofqual 2020 Grading Algorithm (Slide 8 Capstone Proof):**
  - *Maxim:* *"සිසුවෙකුට ලකුණු ලබා දිය යුත්තේ ඔහුගේ පෞද්ගලික දක්ෂතාවය මත නොව, ඔහුගේ පාසල පසුගිය වසර 3 තුළ (2017–2019) ලබාගත් ඓතිහාසික ප්‍රතිඵල ව්‍යාප්තිය ($H_s(g)$) මතය."*
  - *Universalization:* මෙම රීතිය විශ්වීය නීතියක් කළහොත් — එනම්, සෑම පාසලක්ම ඓතිහාසික දත්ත නොමැති අලුත් පාසලක් වුවහොත් හෝ ඓතිහාසික විභාග කිසිදා නොතිබුණි නම් — **කිසිදු සිසුවෙකුට කිසිදා ලකුණක් ලබා දිය නොහැක!** තවද, කුඩා පන්ති ($n < 5$) වලට ගුරුවරයාගේ ලකුණු (**CAG**) ලබා දී විශාල පන්ති ($n > 15$) වලට පමණක් ඇල්ගොරිතමය ක්‍රියාත්මක කිරීමෙන් Ofqual ආයතනය තමන්ගේම රීතිය සියලු සිසුන්ට එකසේ අදාළ කළ නොහැකි (**Non-universalizable**) බව පිළිගත්තේය!

---

### 3.2 Formula 2: The Formula of Humanity (මනුෂ්‍යත්වයේ මූලධර්මය / End-in-Itself Principle)
> *"Act in such a way that you treat humanity, whether in your own person or in the person of any other, never merely as a means to an end, but always at the same time as an end."*
> (ඕනෑම මිනිසෙකු දෙස බැලිය යුත්තේ ඔහුටම ආවේණික වටිනාකමක් සහ ගරුත්වයක් ඇති **අවසාන ඉලක්කයක් (An End in Himself)** ලෙස මිස, ඔබගේ වෙනත් අරමුණක් ඉටු කර ගැනීමට පාවිච්චි කරන **හුදු මෙවලමක් හෝ ඉත්තෙකු (Merely as a Means)** ලෙස නොවේ.)

මෙහි **"Merely (හුදෙක්)"** යන වචනය ඉතා වැදගත්:
- අපි එදිනෙදා ජීවිතයේදී බස් රියදුරෙකු හෝ වෛද්‍යවරයෙකු ගේ සේවය ලබා ගන්නා විට ඔවුන්ව "Means (මාධ්‍යයක්)" ලෙස භාවිතා කරයි. නමුත් අපි ඔවුන්ට නිසි ගරුත්වය, ගාස්තුව, සහ ඔවුන්ගේ කැමැත්ත (**Informed Consent**) මත කටයුතු කරන නිසා ඔවුන්ව "Merely as a means" ලෙස සලකන්නේ නැත.
- යම් පුද්ගලයෙකුගේ **Autonomy (ස්වාධීන තීරණ ගැනීමේ හැකියාව)** සහ **Consent (කැමැත්ත)** උදුරා ගනිමින්, ඔහුව ඔබගේ ඉලක්කයකට ඉත්තෙකු කර ගන්නේ නම්, එය Kant ගේ දෙවන සූත්‍රය බරපතල ලෙස උල්ලංඝනය කිරීමකි!

#### Real AI Proofs Using Formula 2:
1. **Ofqual 2020 Grading Algorithm:** A* මට්ටමේ දක්ෂතාවයක් තිබූ රජයේ පාසලක සිසුවෙකුගේ ලකුණ B හෝ C දක්වා කප්පාදු කළේ ඇයි? එම සිසුවාගේ වරදක් නිසා නොව, **"ජාතික මට්ටමේ ලකුණු උද්ධමනය (National Grade Inflation) පාලනය කිරීම"** නමැති රජයේ සංඛ්‍යානමය ඉලක්කය සපුරා ගැනීම සඳහාය. එනම්, එම සිසුවාව රජයේ සංඛ්‍යාලේඛන ලස්සන කර ගැනීමට **හුදු සංඛ්‍යානමය ඉත්තෙකු (Merely a statistical means to a macro-policy end)** ලෙස භාවිතා කරන ලදී!
2. **Clearview AI & Unconsented Data Scraping:** මිලියන ගණනක මිනිසුන්ගේ ඡායාරූප ඔවුන්ගේ දැනුවත්භාවයෙන් හෝ කැමැත්තෙන් තොරව scrape කර වාණිජ Facial Recognition මॉडलයක් තැනීම, මිනිසුන්ව හුදු "Raw Training Data" ලෙස භාවිතා කිරීමකි.
3. **Opaque AI Credit Scoring / Automated Firing:** පුද්ගලයෙකුගේ ණය ඉල්ලුම්පතක් හෝ රැකියාවක් Black-box AI එකකින් ප්‍රතික්ෂේප කර, ඊට හේතුව (**Explanation**) හෝ අභියාචනා කිරීමේ අවස්ථාව (**Right to Contest**) ලබා නොදීම මඟින් ඔහුගේ **Rational Agency (තාර්කික පුද්ගලභාවය)** අහෝසි කරයි.

---

## 4. Rights-Based Ethics (අයිතිවාසිකම් පදනම් කරගත් ආචාර ධර්ම)

Kant ගේ Deontology සහ **John Locke** ගේ දර්ශනය මත පදනම්ව ගොඩනැගුණු **Rights-Based Ethics** මඟින් පෙන්වා දෙන්නේ සෑම මිනිසෙකුටම උපතින්ම හිමිවන, රජයකට හෝ ඇල්ගොරිතමයකට උදුරා ගත නොහැකි **Fundamental Human Rights (මූලික මිනිස් අයිතිවාසිකම්)** පවතින බවයි.

දාර්ශනිකව සහ නීතිමය වශයෙන් අයිතිවාසිකම් ප්‍රධාන වර්ග 2 කට බෙදේ:

| Type of Right (අයිතිවාසිකම් වර්ගය) | Philosophical Meaning (දාර්ශනික තේරුම) | AI & Regulatory Examples (AI සහ නීතිමය උදාහරණ) |
| :--- | :--- | :--- |
| **1. Negative Rights (නිഷേධනාත්මක / බාධා නොකිරීමේ අයිතිවාසිකම්)** | අන් අය හෝ රජය තමාගේ නිදහසට අනවශ්‍ය ලෙස මැදිහත් නොවී සිටීමේ අයිතිය (**Right to non-interference / "Right to be let alone"**). | • **Freedom from mass biometric surveillance** (මහජන ස්ථානවල Real-time Facial Recognition තහනම් කිරීම — EU AI Act Art. 5).<br/>• **Freedom from unconsented data harvesting** (GDPR Art. 6).<br/>• **Freedom from algorithmic discrimination** (Non-discrimination right). |
| **2. Positive Rights (ධනාත්මක / හිමිකම් ලැබීමේ අයිතිවාසිකම්)** | පුද්ගලයෙකුට තම ගරුත්වය ආරක්ෂා කර ගැනීම සඳහා ආයතනයකින් හෝ රජයකින් යම් ක්‍රියාමාර්ගයක්/සේවාවක් ලබා ගැනීමට ඇති අයිතිය (**Right to provision / action**). | • **Right to Obtain Human Intervention** (GDPR Art. 22(3) — ස්වයංක්‍රීය තීරණයක් මිනිසෙකු ලවා නැවත පරීක්ෂා කරවා ගැනීමේ අයිතිය).<br/>• **Right to Explanation** (තීරණයට හේතු දැන ගැනීමේ අයිතිය).<br/>• **Right to Contest / Appeal** (වැරදි AI තීරණයකට එරෙහිව අභියාචනා කිරීමේ අයිතිය). |

---

## 5. Utilitarianism vs. Kantian Deontology in AI Dilemmas

විභාග ප්‍රශ්නවලදී (විශේෂයෙන්ම **LO2** සහ **LO3** සඳහා) එකම AI සිදුවීමක් Utilitarianism සහ Deontology යන කෝණ දෙකෙන්ම විශ්ලේෂණය කිරීමට ලැබේ:

| AI Dilemma (ගැටලුව) | Utilitarian Perspective (උපයෝගිතාවාදී විග්‍රහය) | Kantian / Rights-Based Perspective (යුතුකම්වාදී විග්‍රහය) |
| :--- | :--- | :--- |
| **1. Autonomous Vehicle Trolley Problem** (මගීන් 1 දෙනෙකු බේරීමට පදිකයින් 5 දෙනෙකු යට කරනවාද, නැතිනම් පදිකයින් 5 දෙනා බේරීමට මගියාව බිල්ලට දෙනවාද?) | **Save the 5 pedestrians:** $5 \text{ lives} > 1 \text{ life}$. මුළු ජීවිත හානිය අවම කිරීම ($\min \text{Deaths}$) හරි තීරණයයි. (නමුත් Rule Utilitarianism අනුව තමන්ව මරා දමන මෝටර් රථ කිසිවෙකු මිලදී නොගන්නා නිසා මුළු AV තාක්ෂණයම අසාර්ථක විය හැක). | **Never intentionally kill the passenger as a means:** මගියාව පදිකයින් 5 දෙනා බේරා ගැනීමේ "මෙවලමක් (Means)" ලෙස හිතාමතාම බිල්ලට දීම Formula of Humanity උල්ලංඝනය කරයි. මිනිස් ජීවිත ගණිතමය වශයෙන් හුවමාරු කළ නොහැක. |
| **2. Amazon AI Hiring Tool (2018)** (ඓතිහාසික දත්ත මත පදනම්ව කාන්තා අයදුම්පත් ලකුණු අඩු කිරීම) | සමාගමට දහස් ගණනක් CV පරීක්ෂා කිරීමේ කාලය සහ පිරිවැය ඉතිරි වුවද, දක්ෂ කාන්තා ඉංජිනේරුවන් අහිමි වීමෙන් සහ සමාජ අසමානතාවය වැඩි වීමෙන් සමස්ත Utility එක අඩු වේ. | **Strict Moral Violation:** පුද්ගලයෙකුගේ පාලනයෙන් තොර ලක්ෂණයක් (Gender) මත ඇගයීම **Universalizability** සහ **Respect for Persons** සෘජුවම උල්ලංඝනය කරයි. කොතරම් මුදල් ඉතිරි වුවත් එය භාවිතා කිරීම තහනම්ය. |
| **3. Predictive Policing & Facial Recognition** | අපරාධ අනුපාතය $15\%$ කින් අඩු වේ නම්, සුළු පිරිසක් වැරදි ලෙස පරීක්ෂාවට ලක්වීම (**False Positives**) ඉවසිය හැකි බව තර්ක කළ හැක. | **Inviolable Rights Breach:** නිර්දෝෂී පුරවැසියෙකුව (උදා: **Robert Williams**) අසත්‍ය ඇල්ගොරිතමයක් මත අත්අඩංගුවට ගැනීම සහ මහජනතාවගේ **Negative Right to Privacy** උල්ලංඝනය කිරීම කිසිදු අපරාධ අඩු කිරීමේ ප්‍රතිශතයකින් සාධාරණීකරණය කළ නොහැක. |

---

## 🛠️ Practical Task / Hands-On Exercise (ප්‍රායෝගික අභ්‍යාසය)

### Scenario / Goal
ඔබ රජයේ අධ්‍යාපන අමාත්‍යාංශයකට උපදෙස් දෙන AI Ethics Consultant කෙනෙකි. විශ්වවිද්‍යාල ප්‍රවේශය සඳහා යෝජිත **AI Grading & Admission Policy Options 3 ක්** පහත දැක්වේ:
- **Policy 1 (Pure Historical Quota):** පාසලේ පසුගිය වසර 3 ක ඓතිහාසික ප්‍රතිඵල මත පමණක් සිසුන්ගේ ලකුණු සීමා කිරීම (Individual appeal අයිතියක් නැත, Informed consent නැත).
- **Policy 2 (Opaque Black-Box Neural Network):** සිසුවාගේ පෞද්ගලික ලකුණු සහ පවුලේ ආදායම/තැපැල් කේතය (**Postcode**) භාවිතා කර ලකුණු පුරෝකථනය කිරීම (Individual appeal අයිතිය ඇත, නමුත් Black-box නිසා Explanation එකක් නැත).
- **Policy 3 (Transparent Individual Merit + Human Appeal):** සිසුවාගේ පෞද්ගලික විභාග/ඇගයීම් සාක්ෂි මත පමණක් විනිවිද පෙනෙන ලෙස ලකුණු ලබා දීම, පූර්ණ පැහැදිලි කිරීමක් (**Right to Explanation**) සහ ස්වාධීන මිනිස් අභියාචනා ක්‍රියාවලියක් (**Meaningful Human Review**) ලබා දීම.

### Step-by-Step Tasks
1. Kantian Deontology සහ Rights-Based Ethics පරීක්ෂා කිරීම සඳහා පහත Python Rule-Checker ශ්‍රිතය (`kantian_audit`) සම්පූර්ණ කරන්න.
2. පරීක්ෂා කළ යුතු කොන්දේසි 4:
   - `universalizable`: සෑම පාසලකටම (අලුත් පාසල් ඇතුළුව) එකසේ ක්‍රියාත්මක කළ හැකිද?
   - `treats_as_end`: සිසුවාව හුදු සංඛ්‍යානමය ඉත්තෙකු නොකර ඔහුගේ පෞද්ගලික කුසලතාවය මත පමණක් ඇගයීමට ලක් කරයිද?
   - `has_explanation`: තීරණයට හේතු දැන ගැනීමේ අයිතිය තිබේද?
   - `has_human_appeal`: අභියාචනා කිරීමේ අයිතිය තිබේද?

### Starter Code
```python
policies = {
    "Policy_1_Historical_Quota": {
        "universalizable": False,
        "treats_as_end": False,
        "has_explanation": False,
        "has_human_appeal": False,
    },
    "Policy_2_Opaque_Postcode_NN": {
        "universalizable": True,
        "treats_as_end": False,
        "has_explanation": False,
        "has_human_appeal": True,
    },
    "Policy_3_Individual_Merit_with_Appeal": {
        "universalizable": True,
        "treats_as_end": True,
        "has_explanation": True,
        "has_human_appeal": True,
    }
}

# TODO: Write a function that checks if a policy passes ALL Kantian & Rights constraints
```

### Reference Solution & Expected Output
```python
def kantian_rights_audit(policy_name, attrs):
    violations = [k for k, v in attrs.items() if not v]
    passed = len(violations) == 0
    status = "PASS (Ethically Permissible)" if passed else f"FAIL (Violates: {', '.join(violations)})"
    print(f"{policy_name:38s} -> {status}")

for name, attrs in policies.items():
    kantian_rights_audit(name, attrs)
```

**Expected Output:**
```text
Policy_1_Historical_Quota              -> FAIL (Violates: universalizable, treats_as_end, has_explanation, has_human_appeal)
Policy_2_Opaque_Postcode_NN            -> FAIL (Violates: treats_as_end, has_explanation)
Policy_3_Individual_Merit_with_Appeal  -> PASS (Ethically Permissible)
```

---

## 📝 Exam Revision Cheat Sheet

| Kantian / Rights Concept | Core Definition | Classic AI Violation Example |
| :--- | :--- | :--- |
| **Deontology (යුතුකම්වාදය)** | Actions are inherently right or wrong based on moral duties, regardless of consequences. | Using an accurate AI model built on stolen medical records. |
| **Categorical Imperative — Formula 1 (Universalizability)** | Act only on maxims that can become universal laws without logical contradiction. | **Ofqual 2020:** Grading by historical school data fails if all schools were new schools. |
| **Categorical Imperative — Formula 2 (Formula of Humanity)** | Never treat humans *merely* as a means to an end, but always as ends in themselves. | **Ofqual 2020:** Downgrading students merely to prevent national grade inflation. |
| **Negative vs. Positive Rights** | Freedom from interference (Privacy) vs. Entitlement to action (Explanation & Appeal). | **Clearview AI** violates Negative Rights; denying **GDPR Art. 22** human review violates Positive Rights. |

---

## 🔗 Bidirectional Links to Course Modules

- **Previous Lesson:** [01_Normative_Ethics_Consequentialism_and_Utilitarianism.md](01_Normative_Ethics_Consequentialism_and_Utilitarianism.md)
- **Next Lesson:** [03_Virtue_Ethics_Rawlsian_Justice_and_Moral_Relativism.md](03_Virtue_Ethics_Rawlsian_Justice_and_Moral_Relativism.md)
- **Connected Core Module Lessons:**
  - [Lesson 1.2: Foundations of Ethics, Morals, Law & Normative Theories](../../Module_01_Foundations_and_Ethical_Theories/Lesson_1.2_Foundations_of_Ethics_Morals_Law_and_Normative_Theories.md)
  - [Lesson 2.2: Bias and Fairness Case Studies](../../Module_02_Bias_and_Fairness_in_AI/Lesson_2.2_Bias_and_Fairness_Case_Studies.md)
  - [Lesson 3.1: Privacy Foundations, Data Ethics & Data Protection Laws](../../Module_03_Privacy_and_Data_Protection_in_AI/Lesson_3.1_Privacy_Foundations_Data_Ethics_and_Data_Protection_Laws.md)
  - [Lesson 6.3: Capstone Case Study — The Exam Nobody Took (Ofqual 2020)](../../Module_06_Sectoral_International_Regulation_and_Ofqual_Case_Study/Lesson_6.3_Capstone_Case_Study_The_Exam_Nobody_Took_Ofqual_2020.md)
