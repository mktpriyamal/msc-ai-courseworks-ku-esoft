# පාඩම 2.2: AI පක්ෂපාතීත්වය සහ සාධාරණත්වය පිළිබඳ සිද්ධි අධ්‍යයන 5 (Bias & Fairness Landmark Case Studies)

> **Module 02 — Algorithmic Bias, Fairness Metrics & Discrimination**  
> **ආවරණය වන දේශන මූලාශ්‍ර (Mapped Lecture Sources):**  
> - `CI7522 Week2&3 - Ethical Landscape of AI.pdf` (Slides 6–7)  
> - `2_bias_and_fairness-1.pdf` (Pages 10–13)  
> - `2.Bias_Case_Studies-1.pdf` (Pages 1–4: All 5 Guiding Questions & Academic Citations for Cases 1–4)

---

## 1. හැඳින්වීම: සැබෑ ලෝකයේ සාක්ෂි සහ විනිශ්චය (From Definition to Real-World Evidence & Verdict)

පසුගිය පාඩමේදී (Lesson 2.1) අපි **Algorithmic Bias** ඇතුළු වන දොරටු 3 (Data, Design, Use), නරක දත්ත මූලාශ්‍ර 6, සහ ගණිතමය සාධාරණත්ව නිර්වචන (**Fairness Metrics & Impossibility Theorem**) ඉගෙන ගත්තා. මෙම පාඩමේදී අපි AI Ethics ඉතිහාසය වෙනස් කළ සැබෑ ලෝකයේ සිද්ධි අධ්‍යයන 5ක් (**Five Landmark Case Studies**) ගැඹුරින්ම විශ්ලේෂණය කරනවා:

1. **MIT Gender Shades (Buolamwini & Gebru, 2018)** — වාණිජ මුහුණු වර්ගීකරණ පද්ධතිවල Intersectional Bias (`CI7522 Week2&3`, Slide 6).
2. **Case 1: COMPAS Criminal Risk Assessment Algorithm (Angwin et al., 2016, *ProPublica*)** — අධිකරණ ඇප සහ දඬුවම් තීරණවලදී සාධාරණත්ව නිර්වචන දෙකක ගැටුම (`CI7522 Week2&3`, Slide 7 & `2.Bias_Case_Studies-1.pdf`, Page 1).
3. **Case 2: Amazon Secret AI Recruiting Tool (Dastin, 2018, *Reuters*)** — ඓතිහාසික CV දත්ත සහ Proxy Variables හරහා කාන්තාවන්ට සිදු වූ වෙනස්කම් කිරීම (`2.Bias_Case_Studies-1.pdf`, Page 2).
4. **Case 3: Healthcare AI Misdiagnosis & Population Health Management (Obermeyer et al., 2019, *Science*)** — රෝගී බරපතලකම වෙනුවට සෞඛ්‍ය පිරිවැය (Cost Proxy) පුරෝකථනය කිරීමෙන් කළු ජාතික රෝගීන්ට සිදු වූ අසාධාරණය (`2.Bias_Case_Studies-1.pdf`, Page 3).
5. **Case 4: Generative AI Deepfakes & Synthetic Political Disinformation (Vaccari & Chadwick, 2020, *Social Media + Society*)** — කෘත්‍රිම දේශපාලන වීඩියෝ, රැවටීම (Deception), සහ ප්‍රවෘත්ති කෙරෙහි ඇති මහජන විශ්වාසය බිඳ වැටීම (`2.Bias_Case_Studies-1.pdf`, Page 4).

> [!TIP]
> **පූර්ව අවශ්‍යතා (Prerequisite Dependency Links):**  
> මෙම සිද්ධි අධ්‍යයනවලදී භාවිතා වන ආචාරධර්ම රාමු සහ ගණිතමය සාධාරණත්ව මිනුම් පිළිබඳ ගැඹුරු පැහැදිලි කිරීම් සඳහා පහත Dependency පාඩම් බලන්න:
> - [Dep 01.1: Normative Ethics, Consequentialism & Utilitarianism](../dependencies/Dep_01_Philosophical_Foundations_and_Normative_Ethics/01_Normative_Ethics_Consequentialism_and_Utilitarianism.md)
> - [Dep 01.2: Kantian Deontology & Rights-Based Ethics](../dependencies/Dep_01_Philosophical_Foundations_and_Normative_Ethics/02_Kantian_Deontology_and_Rights_Based_Ethics.md)
> - [Dep 02.1: Conditional Probability & Confusion Matrices in AI](../dependencies/Dep_02_Confusion_Matrix_and_Mathematical_Fairness_Metrics/01_Conditional_Probability_and_Confusion_Matrices_in_AI.md)
> - [Dep 02.2: Group Fairness Metrics & The Impossibility Theorem](../dependencies/Dep_02_Confusion_Matrix_and_Mathematical_Fairness_Metrics/02_Group_Fairness_Metrics_and_Impossibility_Theorem.md)

![Module 02 Lesson 2.2 Quantitative Evidence: MIT Gender Shades, COMPAS & Obermeyer Healthcare AI](images/lesson_2_2_gender_shades_compas_obermeyer.png)

---

## 2. Case File 0: MIT Gender Shades (Buolamwini & Gebru, 2018 — Slide 6)

### 2.1 පසුබිම සහ පර්යේෂණ සැලසුම (Background & The Pilot Parliaments Benchmark)
2018 වසරේදී MIT Media Lab හි පර්යේෂිකාවක වූ **Joy Buolamwini** සහ **Timnit Gebru** විසින් ලොව ප්‍රමුඛතම තාක්ෂණික සමාගම් තුනක (**IBM**, **Microsoft**, සහ **Face++ / Megvii**) වාණිජමය ස්ත්‍රී/පුරුෂ භාවය හඳුනාගැනීමේ (**Commercial Gender-Classification Systems**) AI පද්ධති පරීක්ෂාවට ලක් කළා.

මෙම පරීක්ෂණයට පෙර සමාගම් කියා සිටියේ තම AI පද්ධතිවල නිරවද්‍යතාවය (Overall Accuracy) $90\% - 97\%$ ඉක්මවන බවයි. නමුත් Buolamwini සහ Gebru සොයා ගත්තේ සම්මත කර්මාන්ත පරීක්ෂණ datasets (උදා: IJB-A, Adience) තුළ **$79\%$ සිට $86\%$ දක්වාම** තිබුණේ සුදු සමක් ඇති (lighter-skinned) පුද්ගලයන්ගේ ඡායාරූප බවයි!

මෙම **Representation Gap** එක නිවැරදිව පරීක්ෂා කිරීම සඳහා ඔවුන් අලුත්ම සමබර benchmark dataset එකක් නිර්මාණය කළා:
- **Pilot Parliaments Benchmark (PPB):** අප්‍රිකානු රටවල් 3ක (රුවන්ඩාව, සෙනගාලය, දකුණු අප්‍රිකාව) සහ යුරෝපීය රටවල් 3ක (අයිස්ලන්තය, ෆින්ලන්තය, ස්වීඩනය) පාර්ලිමේන්තු මන්ත්‍රීවරුන්ගේ නිල ඡායාරූප **1,270ක්** මෙයට ඇතුළත් වුණා.
- **සමේ පැහැය මැනීම (Fitzpatrick Skin Type Scale):** චර්ම රෝග විද්‍යාවේ භාවිතා වන Fitzpatrick පරිමාණය (Type I සිට Type VI දක්වා) භාවිතා කරමින් **Lighter (Types I–III)** සහ **Darker (Types IV–VI)** ලෙසත්, **Male** සහ **Female** ලෙසත් උප-කණ්ඩායම් 4කට (**Intersectional Subgroups**) දත්ත සමබරව බෙදා වෙන් කළා.

### 2.2 ප්‍රමාණාත්මක ප්‍රතිඵල: 40-ගුණයක දෝෂ පරතරය (The 40-Fold Error Gap)

| අනු-කණ්ඩායම (Intersectional Subgroup) | වාණිජ පද්ධතිවල දෝෂ අනුපාතය (Error Rate) | නිරවද්‍යතාවය (Accuracy) | විශ්ලේෂණාත්මක නිරීක්ෂණය |
| :--- | :---: | :---: | :--- |
| **Light-Skinned Men (සුදු සමක් ඇති පිරිමින්)** | **$< 1\%$** ($0.0\% - 0.8\%$) | $> 99.2\%$ | AI පද්ධතිය පාහේ පරිපූර්ණව ක්‍රියා කරයි (Baseline group). |
| **Light-Skinned Women (සුදු සමක් ඇති කාන්තාවන්)** | $\sim 1.7\% - 7.1\%$ | $\sim 92.9\% - 98.3\%$ | සුළු දෝෂ වැඩිවීමක් පෙන්නුම් කරයි. |
| **Dark-Skinned Men (අඳුරු සමක් ඇති පිරිමින්)** | $\sim 0.7\% - 12.0\%$ | $\sim 88.0\% - 99.3\%$ | මධ්‍යම මට්ටමේ දෝෂ වැඩිවීමක්. |
| **Dark-Skinned Women (අඳුරු සමක් ඇති කාන්තාවන්)** | **Up to $34.7\%$** ($20.8\% - 34.7\%$) | **$65.3\% - 79.2\%$** | **40-ගුණයකටත් වඩා වැඩි දෝෂ පරතරයක් (40-fold gap)!** |

> [!WARNING]
> **ඇයි සමාගම්වල අභ්‍යන්තර පරීක්ෂණවලට මේ දෝෂය හසු නොවුණේ? (Slide 6)**  
> *"The systems had 'passed' company tests — the tests shared the same blind spot."*  
> සමාගම් තම ආකෘති පුහුණු කිරීමට (training) ගත්තෙත්, පරීක්ෂා කිරීමට (testing benchmark) ගත්තෙත් $80\%+$ සුදු සමක් ඇති ඡායාරූප සහිත datasets ය. එවිට සමස්ත සාමාන්‍ය නිරවද්‍යතාවය (aggregate accuracy) $>90\%$ ලෙස පෙනුණු අතර, අඳුරු සමක් ඇති කාන්තාවන් මත සිදු වූ $34.7\%$ක දැවැන්ත අසාර්ථකත්වය සාමාන්‍ය අගය තුළ සැඟවී ගියා!

### 2.3 ප්‍රතිවිපාක සහ පාඩම (Aftermath & Core Lesson)
- **Aftermath:** මෙම පර්යේෂණය ප්‍රසිද්ධ වීමත් සමඟම **IBM**, **Microsoft**, සහ **Face++** යන සමාගම් තුනම තම datasets නැවත සමබර කර ආකෘති නැවත පුහුණු කර (retrained) නව අනුවාද ප්‍රකාශයට පත් කළා. පසුව 2020 දී IBM සහ Microsoft පොලිසියට මුහුණු හඳුනාගැනීමේ තාක්ෂණය විකිණීම සීමා කිරීමට හෝ අත්හිටුවීමට පවා පියවර ගත්තා.
- **Core Lesson (Slide 6):** *"Benchmark on the population you will actually serve — slices, not averages."* (ඔබ සැබවින්ම සේවය සපයන ජනගහනය මත, තනි සාමාන්‍ය අගයකින් නොව Intersectional උප-කණ්ඩායම් වශයෙන් කඩා පරීක්ෂා කරන්න.)

---

## 3. Case 1: COMPAS Criminal Risk Assessment Algorithm (`CI7522 Week2&3`, Slide 7 & `2.Bias_Case_Studies-1.pdf`, Page 1)

> **ශාස්ත්‍රීය මූලාශ්‍රය (Reference):**  
> Angwin, J., Larson, J., Mattu, S., & Kirchner, L. (2016). *Machine Bias*. ProPublica.

### 3.1 තාක්ෂණික සහ නීතිමය පසුබිම (Technical & Legal Context)
- **COMPAS (Correctional Offender Management Profiling for Alternative Sanctions)** යනු **Northpointe (දැන් Equivant)** නම් පෞද්ගලික සමාගමක් විසින් නිර්මාණය කරන ලද වාණිජමය ඇල්ගොරිතමයකි.
- ඇමරිකා එක්සත් ජනපදයේ අධිකරණවල විනිසුරුවරුන් විසින් විත්තිකරුවෙකුට ඇප ලබා දෙනවාද (**Bail**) නැතහොත් දඬුවම් නියම කරනවාද (**Sentencing**) යන්න තීරණය කිරීමේදී, එම විත්තිකරුවා ඉදිරි වසර 2 තුළ නැවත අපරාධයක් කිරීමේ අවදානම (**Recidivism Risk Score**: 1 සිට 10 දක්වා decile score එකක්) ගණනය කිරීමට COMPAS භාවිතා කරයි.
- COMPAS ප්‍රශ්නාවලියෙහි (ප්‍රශ්න 137ක්) විත්තිකරුගේ "ජාතිය" (Race) ගැන සෘජුවම අසන්නේ නැත. නමුත් පවුලේ අය අත්අඩංගුවට පත්ව ඇත්ද, මිතුරන් අත්අඩංගුවට පත්ව ඇත්ද, පදිංචි ප්‍රදේශය, රැකියා තත්ත්වය වැනි **Proxy Variables** රාශියක් ඊට ඇතුළත් වේ.

### 3.2 ProPublica විමර්ශනය vs Northpointe පිළිතුර (Two Kinds of "Fair" — Slide 7)
2016 දී *ProPublica* ගවේෂණාත්මක මාධ්‍යවේදීන් ෆ්ලොරිඩාවේ Broward County හි විත්තිකරුවන් 7,000කට අධික පිරිසකගේ COMPAS ලකුණු සහ ඉන් පසු වසර 2 තුළ ඔවුන්ගේ සැබෑ හැසිරීම විශ්ලේෂණය කළා:

| මිනුම (Metric) | Black Defendants (කළු ජාතික විත්තිකරුවන්) | White Defendants (සුදු ජාතික විත්තිකරුවන්) | කාගේ තර්කයද? (Fairness Perspective) |
| :--- | :---: | :---: | :--- |
| **Overall Accuracy (සමස්ත නිරවද්‍යතාවය)** | $\sim 61\%$ | $\sim 61\%$ | **Northpointe:** කණ්ඩායම් දෙකටම සමස්ත නිරවද්‍යතාවය සමානයි. |
| **Predictive Parity / PPV (High Risk ලෙස ලේබල් කළ අයගෙන් සැබවින්ම නැවත වරදක් කළ ප්‍රතිශතය)** | **$63.0\%$** | **$59.0\%$** | **Northpointe (Calibration):** High Risk ලකුණේ තේරුම දෙගොල්ලන්ටම ආසන්න වශයෙන් සමානයි! |
| **False Positive Rate (FPR — නැවත වරදක් නොකළ නිර්දෝෂී අය වැරදීමකින් "High Risk" ලෙස ලේබල් වීම)** | **$44.9\%$** | **$23.5\%$** | **ProPublica (Equalised Odds):** කළු ජාතිකයන් සුදු ජාතිකයන්ට වඩා **දෙගුණයකට ආසන්න වාර ගණනක් ($\sim 2\times$)** අසාධාරණ ලෙස High Risk ලෙස ලේබල් වේ! |
| **False Negative Rate (FNR — නැවත දරුණු වැරදි කළ අය වැරදීමකින් "Low Risk" ලෙස ලේබල් වීම)** | **$28.0\%$** | **$47.7\%$** | **ProPublica:** සුදු ජාතික විත්තිකරුවන්ට අසාධාරණ වාසියක් (benefit of the doubt) ලැබී ඇත! |

- **Wisconsin Supreme Court Ruling (*State v. Loomis*, 2016 — Slide 7):** Eric Loomis නම් විත්තිකරු COMPAS ඇල්ගොරිතමය රහසිගත වෙළඳ රහසක් (proprietary trade secret) බැවින් එය පරීක්ෂා කිරීමට තමාට නොහැකි වීම තම සාධාරණ නඩු විභාගයක අයිතිය (Due Process) උල්ලංඝනය කිරීමක් බවට නඩු පැවරුවා. අධිකරණය තීන්දු කළේ: **විනිසුරුවරුන්ට COMPAS ලකුණු භාවිතා කළ හැකි නමුත්, කිසිවිටෙකත් සිරදඬුවමක් තීරණය කිරීමේ එකම හෝ තීරණාත්මකම හේතුව (never as the only reason) ලෙස එය භාවිතා නොකළ යුතු බවත්, එහි සීමාවන් පිළිබඳ අනතුරු ඇඟවීමක් (warning label) විනිසුරුවන්ට ලබා දිය යුතු බවත්ය.**

---

### 3.3 Case 1 සඳහා Guiding Questions 5ට සම්පූර්ණ පිළිතුරු (`2.Bias_Case_Studies-1.pdf`, Page 1)

#### Q1: ප්‍රධාන පාර්ශ්වකරුවන් (Stakeholders) කවුරුන්ද? ඔවුන්ට විවිධාකාරයෙන් බලපෑම් එල්ල වන්නේ කෙසේද?
1. **Defendants (විත්තිකරුවන් — විශේෂයෙන් කළු ජාතික සහ සුළුතර විත්තිකරුවන්):** $44.9\%$ක ඉහළ False Positive Rate එකක් නිසා නැවත වරදක් නොකරන පුද්ගලයන්ට පවා ඇප අහිමි වීම, දීර්ඝ සිරදඬුවම් ලැබීම, රැකියා සහ පවුල් ජීවිත අහිමි වීම සිදු වේ.
2. **Judges & Parole Boards (විනිසුරුවරුන් සහ අධිකරණ නිලධාරීන්):** විශාල නඩු තදබදයක් කළමනාකරණය කිරීමට වේගවත් මෙවලමක් ලැබුණත්, **Automation Bias** නිසා "විද්‍යාත්මක" ලකුණකට මුවා වී තම සදාචාරාත්මක වගකීම ඇල්ගොරිතමයට පැවරීමේ අවදානමට ලක් වේ.
3. **Victims & Local Communities (වින්දිතයන් සහ මහජනතාව):** False Negatives (සැබෑ අපරාධකරුවන් Low Risk ලෙස නිදහස් වීම — සුදු ජාතික විත්තිකරුවන් අතර $47.7\%$) නිසා මහජන ආරක්ෂාවට තර්ජනයක් එල්ල වන අතර, අසාධාරණ සිරගත කිරීම් නිසා සුළුතර ප්‍රජාවන් තුළ අධිකරණ පද්ධතිය කෙරෙහි ඇති විශ්වාසය බිඳ වැටේ.
4. **The Software Company (Northpointe / Equivant):** රජයේ කොන්ත්‍රාත්තු හරහා මූල්‍ය ලාභ ලබන අතර, තම ඇල්ගොරිතමය **Proprietary Trade Secret** එකක් ලෙස ආරක්ෂා කර ගනිමින් බාහිර විගණනයෙන් නිදහස් වීමට උත්සාහ කරයි.
5. **Society at Large (සමස්ත සමාජය):** ඓතිහාසික වශයෙන් පැවති වාර්ගික පොලිස් පක්ෂපාතීත්වය ගණිතමය සූත්‍රයක් හරහා නීත්‍යානුකූලකරණය (laundering historical bias into objective scores) වීමෙන් සමාජ අසමානතාවය තවදුරටත් ගැඹුරු වේ.

#### Q2: ඇල්ගොරිතමය ඇතැම් කණ්ඩායම් ක්‍රමානුකූලව "Higher Risk" ලෙස ලේබල් කළහොත් ඇතිවිය හැකි හානි (Harms) මොනවාද? එය භාවිතා කිරීම සාධාරණීකරණය කළ හැකි ප්‍රතිලාභ (Benefits) මොනවාද?
- **Potential Harms (හානි):**
  - **Loss of Liberty & Presumption of Innocence:** පුද්ගලයෙකු කළ වරදකට නොව, ඔහුගේ සමාජ කණ්ඩායමේ සංඛ්‍යානමය හැසිරීම මත ඔහුගේ නිදහස අහිමි කිරීම.
  - **Self-Reinforcing Feedback Loop:** වැඩිපුර පොලිස් මුර සංචාර යොදවන ප්‍රදේශවල වැඩිපුර අත්අඩංගුවට ගැනීම් සිදු වේ $\rightarrow$ COMPAS එම ප්‍රදේශවල අයට ඉහළ ලකුණු දෙයි $\rightarrow$ ඔවුන්ට වැඩි සිරදඬුවම් ලැබී සමාජගත වීම අපහසු වේ $\rightarrow$ නැවත අත්අඩංගුවට පත්වීමේ සම්භාවිතාව ඉහළ යයි.
- **Potential Benefits (අපේක්ෂිත ප්‍රතිලාභ):**
  - මිනිස් විනිසුරුවරුන්ගේ මනෝභාවයන් (උදා: දිවා ආහාරයට පෙර හෝ පසු දඬුවම් දීමේ වෙනස්කම් - "hungry judge effect") සහ පෞද්ගලික අගතීන් අවම කර ඒකාකාරී (consistent) නිර්ණායකයක් ලබා දීම.
  - අධිකරණ ක්‍රියාවලිය වේගවත් කිරීම සහ සැබවින්ම අවදානම් අඩු විත්තිකරුවන් බන්ධනාගාර තදබදයෙන් නිදහස් කිරීම.

#### Q3: Utilitarian (උපයෝගිතාවාදී) දෘෂ්ටිකෝණයකින්, පද්ධතිය සමස්තයක් ලෙස වැඩි අපරාධ ප්‍රමාණයක් වළක්වන්නේ නම්, ඉහළ නිරවද්‍යතාවයක් වෙනුවෙන් සාධාරණත්වය (Fairness) කැප කිරීම පිළිගත හැකිද?
- **Act Utilitarian තර්කය:** පටු **Act Utilitarianism** අනුව, COMPAS භාවිතා කිරීමෙන් සමාජයේ සමස්ත අපරාධ ප්‍රමාණය අඩු වී, බන්ධනාගාර වියදම් ඉතිරි වී, බහුතර පුරවැසියන්ගේ ආරක්ෂාව වැඩි වන්නේ නම්, සුළුතර කණ්ඩායමකට සිදුවන ඉහළ False Positive හානිය "බහුතරයේ යහපත" (greater good) වෙනුවෙන් ඉවසිය හැකි බවට කෙනෙකුට තර්ක කළ හැකිය.
- **Rule Utilitarian ප්‍රති-තර්කය:** නමුත් ගැඹුරු **Rule Utilitarianism** අනුව මෙය දැඩි ලෙස ප්‍රතික්ෂේප වේ. අහිංසක කළු ජාතිකයන් දෙගුණයක අනුපාතයකින් සිරගත කරන රීතියක් සමාජගත වූ විට, පවුල් දහස් ගණනක් බිඳ වැටීම, ආර්ථික අහිමි වීම්, සහ නීති පද්ධතිය කෙරෙහි මහජන විශ්වාසය බිඳ වැටීමෙන් ඇතිවන දිගුකාලීන සමස්ත දුක (aggregate disutility), එයින් ලැබෙන කෙටිකාලීන කාර්යක්ෂමතාවට වඩා බෙහෙවින් වැඩිය! (තවද COMPAS හි සමස්ත නිරවද්‍යතාවය $\sim 61\% - 65\%$ක් පමණක් වන අතර එය සාමාන්‍ය මිනිසුන්ගේ අනුමානයටත් වඩා වැඩි දියුණුවක් නොපෙන්වන බව Dressel & Farid, 2018 පෙන්වා දුන්නා).

#### Q4: Deontological (යුතුකම්වාදී) දෘෂ්ටිකෝණයකින්, ප්‍රතිඵලය සමාජයට වාසිදායක වුවත්, පක්ෂපාතී හෝ පාරදෘශ්‍ය නොවන (opaque) මෙවලමක් භාවිතා කිරීම විත්තිකරුවන්ගේ අයිතිවාසිකම් උල්ලංඝනය කරයිද?
- **ඔව්, කොන්දේසි විරහිතවම උල්ලංඝනය කරයි!** Immanuel Kant ගේ **Categorical Imperative** සහ **Rights-Based Ethics** අනුව:
  1. **Formula of Humanity (මිනිසුන් හුදු මෙවලමක් ලෙස භාවිතා නොකිරීම):** සමාජයේ අපරාධ අඩු කිරීම නමැති ඉලක්කය (end) සපුරා ගැනීම සඳහා, නැවත වරදක් නොකරන විත්තිකරුවෙකුට ඔහුගේ ජනවර්ගයේ සංඛ්‍යානමය දෝෂයක් නිසා දඬුවම් දීම යනු එම පුද්ගලයාව හුදු මෙවලමක් (**mere means**) ලෙස භාවිතා කිරීමකි.
  2. **Right to Due Process & Individualised Justice:** සෑම මිනිසෙකුම තමාගේම ක්‍රියාවන් මත පමණක් විනිශ්චය කරනු ලැබීමටත්, තමාට එරෙහිව ඇති සාක්ෂි සහ ඇල්ගොරිතම තර්කනය පරීක්ෂා කර අභියෝග කිරීමටත් (Right to Explanation & Contestability) මූලික අයිතියක් දරයි. Black-box වෙළඳ රහසක් මඟින් සිරදඬුවම් තීරණය කිරීම එම මූලික යුතුකම කඩ කිරීමකි.

#### Q5: මෙම සිද්ධිය සඳහා වඩාත් ඒත්තු ගැන්විය හැකි විසඳුමක් (convincing resolution) ලබා දෙන්නේ කවර ආචාරධර්ම රාමුවද? ඇයි?
- **Deontology සහ Rights-Based Justice (John Rawls' Justice as Fairness)** මෙම අධිකරණ සිද්ධිය සඳහා වඩාත්ම ප්‍රබල සහ ඒත්තු ගැන්විය හැකි විසඳුම ලබා දෙයි.
- **හේතුව:** අපරාධ යුක්ති විනිශ්චය පද්ධතියක (Criminal Justice System) මූලිකම පදනම කාර්යක්ෂමතාව (efficiency) නොව **යුක්තිය සහ පුද්ගල අයිතිවාසිකම් ආරක්ෂා කිරීමයි (Due Process, Equal Protection, Presumption of Innocence)**. *"නිවැරදිකරුවන් දස දෙනෙකු නිදහස් වුවද එකදු නිර්දෝෂී පුද්ගලයෙකුට හෝ දඬුවම් නොලැබිය යුතුය"* යන නීතිමය මූලධර්මය සෘජුවම Deontological සීමාවකි. එබැවින් විනිවිදභාවයෙන් තොර (opaque) සහ වාර්ගික වශයෙන් අසමාන False Positive අනුපාත සහිත ඇල්ගොරිතම නිදහස අහිමි කිරීමේ තීරණ සඳහා භාවිතා නොකළ යුතුය.

---

## 4. Case 2: Amazon Secret AI Recruiting Tool (`2.Bias_Case_Studies-1.pdf`, Page 2)

> **ශාස්ත්‍රීය මූලාශ්‍රය (Reference):**  
> Dastin, J. (2018). *Amazon scraps secret AI recruiting tool that showed bias against women*. Reuters.

### 4.1 තාක්ෂණික පසුබිම: ඓතිහාසික දත්ත සහ Proxy Reconstruction
2014 වසරේදී Amazon සමාගමේ ඉංජිනේරු කණ්ඩායමක් අයදුම්කරුවන්ගේ ජීව දත්ත පත්‍රිකා (CVs / Resumes) ස්වයංක්‍රීයව කියවා තරු 1 සිට 5 දක්වා ලකුණු ලබා දෙන AI බඳවා ගැනීමේ මෙවලමක් නිර්මාණය කළා (අයදුම්කරුවන් 100 දෙනෙකුගේ CVs ඇතුළත් කළ විට හොඳම 5 දෙනා තෝරා දීම එහි ඉලක්කය විය).

- **Door 1 (Historical Skew in Data):** ආකෘතිය පුහුණු කිරීමට භාවිතා කළේ පසුගිය **වසර 10ක්** පුරා Amazon වෙත ලැබුණු සහ බඳවා ගත් CVs ය. තාක්ෂණික ක්ෂේත්‍රයේ පැවති පුරුෂ ආධිපත්‍යය නිසා එම ඓතිහාසික දත්තවල බහුතරයක්ම සිටියේ පිරිමි ඉංජිනේරුවන්ය.
- **ප්‍රතිඵලය:** AI ආකෘතිය "සාර්ථක අයදුම්කරුවෙකු" යන්න "පිරිමි අයදුම්කරුවෙකු" සමඟ සමාන කර ගත්තා!
  1. **"Women's" යන වචනයට ලකුණු කැපීම:** *"Women's chess club captain"* හෝ *"Society of Women Engineers"* වැනි වාක්‍ය ඛණ්ඩ තිබූ CVs වල ලකුණු ස්වයංක්‍රීයව අඩු කළා.
  2. **All-Female Colleges:** කාන්තා විශ්වවිද්‍යාල දෙකකින් උපාධිය ලැබූ අයදුම්කරුවන්ගේ CVs downgrade කළා.
  3. **Gendered Action Verbs (Proxy Leakage):** ඉංජිනේරුවන් විසින් "women's" සහ කාන්තා විද්‍යාලවල නම් ignore කරන ලෙස ආකෘතිය edit කළත් (**Fairness Through Unawareness**), පිරිමි ඉංජිනේරුවන්ගේ CVs වල බහුලව තිබූ *"executed"*, *"captured"* වැනි ක්‍රියා පද (implicit linguistic proxies) හරහා ආකෘතිය නැවතත් පිරිමි CVs වලට වැඩි ලකුණු ලබා දුන්නා! අවසානයේදී 2017 වන විට Amazon සමාගමට මෙම ව්‍යාපෘතිය සම්පූර්ණයෙන්ම අත්හැර දැමීමට සිදු වුණා.

---

### 4.2 Case 2 සඳහා Guiding Questions 5ට සම්පූර්ණ පිළිතුරු (`2.Bias_Case_Studies-1.pdf`, Page 2)

#### Q1: පාර්ශ්වකරුවන් (Stakeholders) කවුරුන්ද? ඔවුන්ට විවිධාකාරයෙන් බලපෑම් එල්ල වන්නේ කෙසේද?
1. **Job Seekers (රැකියා අයදුම්කරුවන් — විශේෂයෙන් කාන්තා අයදුම්කරුවන්):** තම සැබෑ තාක්ෂණික දක්ෂතා නොසලකා හැර, ස්ත්‍රී/පුරුෂ භාවය හඟවන වචන නිසා මූලික වටයෙන්ම (invisible algorithmic gatekeeping) ප්‍රතික්ෂේප වීම.
2. **HR Managers & Recruiters (මානව සම්පත් කළමනාකරුවන්):** දහස් ගණනක් CVs කියවීමේ කාලය ඉතිරි වුවත්, AI එක විසින් පෙරා දෙන ලැයිස්තුව තුළ දක්ෂ කාන්තා අයදුම්කරුවන් දැනටමත් ඉවත් කර ඇති බව නොදැන පක්ෂපාතී තීරණ ගැනීමට පෙළඹීම.
3. **Amazon (සමාගම):** බඳවා ගැනීමේ පිරිවැය අඩු කර ගැනීමට උත්සාහ කළත්, දක්ෂතම ඉංජිනේරුවන්ගෙන් භාගයක් (කාන්තා talent pool එක) අහිමි කර ගැනීම, නීතිමය වගකීම් (employment discrimination lawsuits), සහ ජාත්‍යන්තර කීර්තිනාමයට හානි සිදු වීම.
4. **Women in Tech (තාක්ෂණික ක්ෂේත්‍රයේ කාන්තාවන්):** STEM ක්ෂේත්‍රයේ දැනටමත් පවතින ස්ත්‍රී/පුරුෂ පරතරය (gender gap) ස්වයංක්‍රීය පද්ධති හරහා තවදුරටත් තහවුරු වීම.
5. **Society (සමාජය):** ඉහළ වැටුප් ලබන තාක්ෂණික රැකියා අවස්ථා එක් කණ්ඩායමකට පමණක් සීමා වීමෙන් ආර්ථික අසමානතාවය වර්ධනය වීම සහ නිර්මාණය වන තාක්ෂණික නිෂ්පාදනවල විවිධත්වය (diversity in design) අහිමි වීම.

#### Q2: බඳවා ගැනීම් සඳහා පක්ෂපාතී ඓතිහාසික දත්ත භාවිතා කිරීමේ හානි (Harms) මොනවාද? Amazon අපේක්ෂා කළ කාර්යක්ෂමතා හෝ ව්‍යාපාරික ප්‍රතිලාභ (Benefits) මොනවාද?
- **Potential Harms:**
  - **Institutionalising Historical Glass Ceilings:** අතීතයේ මිනිස් කළමනාකරුවන් අතින් සිදු වූ ස්ත්‍රී/පුරුෂ පක්ෂපාතීත්වය, අනාගතයේ "රන් ප්‍රමිතිය" (gold standard target label) ලෙස කේතගත කිරීම.
  - **Silent Exclusion at Scale:** එක් මිනිස් recruiter කෙනෙකුගේ අගතිය බලපාන්නේ අයදුම්කරුවන් කිහිප දෙනෙකුට පමණක් වුවත්, මධ්‍යගත AI ආකෘතියක් මඟින් ලක්ෂ සංඛ්‍යාත කාන්තා අයදුම්කරුවන් එකවර ප්‍රතික්ෂේප කළ හැකිය.
- **Business Benefits Sought by Amazon:**
  - **High-Volume Screening Efficiency:** ලොව විශාලතම සමාගමක් ලෙස වසරකට ලැබෙන මිලියන ගණනක CVs ඉතා අඩු කාලයකින් සහ අඩු පිරිවැයකින් පෙරා ගැනීම (mechanising the search for top talent).

#### Q3: Utilitarian දෘෂ්ටිකෝණයකින්, වේගවත් සහ ලාභදායී බඳවා ගැනීමේ ක්‍රියාවලියක් මඟින් කාන්තා අයදුම්කරුවන්ට සිදුවන අසමාන ප්‍රතිඵල සාධාරණීකරණය කළ හැකිද?
- **නැත (Even under Utilitarianism, it fails!).** මතුපිටින් බැලූ විට සමාගමේ HR වියදම් අඩු වීම කෙටිකාලීන ප්‍රතිලාභයක් ලෙස පෙනුනත්, සමස්ත උපයෝගිතාවය (Total Utility) ගණනය කිරීමේදී:
  1. සමාගමට දක්ෂතම කාන්තා ඉංජිනේරුවන් අහිමි වීමෙන් නවෝත්පාදන ඵලදායිතාව පහත වැටේ (Suboptimal talent allocation).
  2. ලෝක ජනගහනයෙන් $50\%$ක් වන කාන්තාවන්ට සමාන ආර්ථික අවස්ථා අහිමි කිරීමෙන් ඇතිවන මානසික හා ආර්ථික පීඩාව, HR දෙපාර්තමේන්තුව ඉතිරි කරගන්නා පැය ගණනට වඩා දහස් ගුණයකින් විශාල හානියකි.

#### Q4: Deontological දෘෂ්ටිකෝණයකින්, කාර්යක්ෂමතා වාසි කොපමණ තිබුණත් ඕනෑම ආකාරයක ඇල්ගොරිතම වෙනස්කම් කිරීමක් (algorithmic discrimination) පිළිගත නොහැකිද?
- **ඔව්, සම්පූර්ණයෙන්ම පිළිගත නොහැකිය!**
  - **Universalizability (Kant's First Formula):** *"වේගවත් බඳවා ගැනීම් සඳහා ඓතිහාසිකව අඩුවෙන් නියෝජනය වූ කණ්ඩායම් ස්වයංක්‍රීයව ප්‍රතික්ෂේප කරන්න"* යන රීතිය විශ්වීය නීතියක් බවට පත් කළහොත්, සමාජයේ කිසිදු වෙනසක් හෝ කුසලතා මත පදනම් වූ තරඟයක් (meritocracy) පැවතිය නොහැක.
  - **Duty of Non-Discrimination & Meritocratic Respect:** අයදුම්කරුවෙකු ඇගයීමට ලක් කළ යුත්තේ ඇයට පාලනය කළ හැකි ඇයගේ කුසලතා සහ සුදුසුකම් මත මිස, ඇයගේ ස්ත්‍රී/පුරුෂ භාවය මත නොවේ. කාර්යක්ෂමතාව වෙනුවෙන් එම යුතුකම කඩ කිරීම සදාචාරාත්මකව වැරදිය.

#### Q5: සාධාරණ බඳවා ගැනීමේ පිළිවෙත් (fair hiring practices) සඳහා වඩාත් පැහැදිලි මාවතක් සපයන්නේ කවර රාමුවද? ඇයි?
- **Deontological Rights-Based Ethics සහ Rawlsian Fair Equality of Opportunity** එකතුව වඩාත් පැහැදිලි මාවත සපයයි.
- **හේතුව:** එය "වෙනස්කම් නොකිරීම" (Non-discrimination) යන්න පිරිවැය-ප්‍රතිලාභ (cost-benefit) ගණනය කිරීමකට යටත් නොවන **දැඩි සීමාවක් (hard constraint)** ලෙස පනවයි. ප්‍රායෝගිකව මෙයින් කියැවෙන්නේ: බඳවා ගැනීමේ AI පද්ධතියක් භාවිතා කිරීමට පෙර **Equal Opportunity ($\text{TPR}_{\text{female}} = \text{TPR}_{\text{male}}$)** සහ **80% Disparate Impact Rule** අනිවාර්යයෙන්ම සමත් විය යුතු බවත්, එසේ කළ නොහැකි නම් (Amazon කළාක් මෙන්) එම පද්ධතිය වහාම ඉවත් කළ යුතු බවත්ය (EU AI Act Annex III යටතේ ද Employment AI යනු High-Risk පද්ධතියකි).

---

## 5. Case 3: Healthcare AI Misdiagnosis & Population Health Management (`2.Bias_Case_Studies-1.pdf`, Page 3)

> **ශාස්ත්‍රීය මූලාශ්‍රය (Reference):**  
> Obermeyer, Z., Powers, B., Vogeli, C., & Mullainathan, S. (2019). Dissecting racial bias in an algorithm used to manage the health of populations. *Science*, 366(6464), 447–453.

### 5.1 තාක්ෂණික පසුබිම: Door 2 (Target Variable Design Bias) හි හොඳම උදාහරණය
ඇමරිකා එක්සත් ජනපදයේ රෝහල් සහ රක්ෂණ සමාගම් විසින් වසරකට රෝගීන් **මිලියන 200කට අධික** පිරිසකට විශේෂ අධි-අවදානම් සෞඛ්‍ය සත්කාර වැඩසටහන් (**High-Risk Care Management Programmes** — අමතර හෙද සේවා, නිවසටම ගොස් ප්‍රතිකාර කිරීම, විශේෂඥ වෛද්‍ය අවධානය) ලබා දිය යුත්තේ කාටදැයි තේරීමට වාණිජමය AI ඇල්ගොරිතමයක් භාවිතා කළා.
- ඇල්ගොරිතමයේ Risk Score එකෙන් **97 වන ශතකයට (97th percentile)** වඩා වැඩි ලකුණු ගන්නා රෝගීන් ස්වයංක්‍රීයවම මෙම විශේෂ වැඩසටහනට ඇතුළත් කෙරුණු අතර, 55 වන ශතකයට වැඩි අය පිළිබඳව වෛද්‍යවරුන්ගේ අදහස් විමසනු ලැබුවා.
- **ඇල්ගොරිතමයෙන් Race ඉවත් කර තිබුණා:** නිර්මාණකරුවන් විසින් රෝගියාගේ ජනවර්ගය (Race) input එකක් ලෙස ලබා දීමෙන් වැළකී සිටියා.

**එසේ නම් දැවැන්ත වාර්ගික පක්ෂපාතීත්වයක් ඇති වූයේ කෙසේද? (The Proxy Target Flaw)**
- **සැබෑ ඉලක්කය (True Construct):** *"ඉදිරි වසර තුළ වැඩිම වෛද්‍ය ප්‍රතිකාර අවශ්‍ය වන ඉතාම අසාධ්‍ය රෝගියා කවුද?"* (Future Health Needs / Illness Severity).
- **ඉංජිනේරුවන් තෝරාගත් Proxy Target Variable එක (Door 2 — Measurement Shortcut):** *"ඉදිරි වසර තුළ වැඩිම සෞඛ්‍ය වියදමක් (Total Healthcare Cost in Dollars) දරන රෝගියා කවුද?"*
- **ව්‍යුහාත්මක අසමානතාවය:** ඇමරිකාවේ සමාජ-ආර්ථික බාධක, රැකියා නිවාඩු ලබා ගැනීමේ අපහසුතා, ප්‍රවාහන ගැටලු, සහ සෞඛ්‍ය පද්ධතිය පිළිබඳ ඓතිහාසික අවිශ්වාසය නිසා, **එකම රෝගී තත්ත්වයක (same level of chronic illness) සිටින කළු ජාතික රෝගියෙකු වෙනුවෙන් වැය වන වාර්ෂික වෛද්‍ය වියදම, සුදු ජාතික රෝගියෙකුට වඩා ඩොලර් $1,800$කින් පමණ අඩුය!**
- **ප්‍රතිඵලය:** ඇල්ගොරිතමය "අඩු මුදලක් වියදම් වීම" යන්න "රෝගියා නිරෝගී වීම" ලෙස වැරදියට වටහා ගත්තා!
  - එකම Risk Score එකක් ලබාගත් කළු ජාතික සහ සුදු ජාතික රෝගීන් දෙදෙනෙකු සැසඳූ විට, කළු ජාතික රෝගියාට පාලනය නොකළ අධි රුධිර පීඩනය, දියවැඩියාව, වකුගඩු අකර්මණ්‍යතාව වැනි **සක්‍රීය නිදන්ගත රෝග (active chronic conditions) $26.3\%$කින් වැඩිපුර** තිබුණා!
  - ස්වයංක්‍රීයව වැඩසටහනට තේරුණු රෝගීන් අතර කළු ජාතික රෝගීන් සිටියේ **$17.7\%$ක්** පමණයි.
- **විසඳුම (Target Variable Reformulation):** Obermeyer ඇතුළු පර්යේෂකයන් ඇල්ගොරිතම නිෂ්පාදකයා සමඟ එක්ව Target Variable එක "Healthcare Cost" වෙනුවට **"Avoidable Chronic Illness Burden / Physiological Biomarkers"** ලෙස වෙනස් කළ විට, විශේෂ සත්කාර වැඩසටහනට තේරෙන කළු ජාතික රෝගීන්ගේ ප්‍රතිශතය **$17.7\%$ සිට $46.5\%$ දක්වා** (දෙගුණයකටත් වඩා) ඉහළ ගියා!

---

### 5.2 Case 3 සඳහා Guiding Questions 5ට සම්පූර්ණ පිළිතුරු (`2.Bias_Case_Studies-1.pdf`, Page 3)

#### Q1: ප්‍රධාන පාර්ශ්වකරුවන් (Key Stakeholders) කවුරුන්ද? ඔවුන්ට විවිධාකාරයෙන් බලපෑම් එල්ල වන්නේ කෙසේද?
1. **Patients (රෝගීන් — විශේෂයෙන් කළු ජාතික සහ අඩු ආදායම්ලාභී රෝගීන්):** දරුණු නිදන්ගත රෝග තිබියදීත් AI ලකුණු අඩු වීම නිසා ජීවිතාරක්ෂක පූර්ව සත්කාර අහිමි වීම, රෝග උත්සන්න වීම, සහ අකල් මරණවලට ගොදුරු වීම.
2. **Doctors & Nurses (වෛද්‍යවරුන් සහ හෙද කාර්ය මණ්ඩලය):** රෝගීන් තේරීමට AI ලකුණු මත විශ්වාසය තැබීම නිසා තමන්ගේම වෛද්‍ය ආචාරධර්ම දිවුරුමට (Hippocratic Oath — *Do no harm*) පටහැනිව අසාධ්‍ය රෝගීන් මඟ හැරී යාම.
3. **Hospital Administrators & Insurers (රෝහල් පරිපාලකයන් සහ රක්ෂණ සමාගම්):** සීමිත සම්පත් කළමනාකරණය කිරීමට සහ වියදම් අඩු කර ගැනීමට මෙවලම භාවිතා කළත්, අසාධ්‍ය රෝගීන්ට මුල් අවස්ථාවේ ප්‍රතිකාර නොලැබීම නිසා පසුව හදිසි ප්‍රතිකාර (Emergency Room admissions) සඳහා ඊටත් වඩා වැඩි වියදමක් දැරීමට සිදු වීම.
4. **AI Developers (ඇල්ගොරිතම නිර්මාණකරුවන්):** පහසුවෙන් ලබාගත හැකි billing/cost දත්ත target label එක ලෙස යොදා ගැනීමේ තාක්ෂණික කෙටිමඟ (measurement shortcut) නිසා මිලියන ගණනකට හානි සිදු කිරීමේ වෘත්තීය වගකීමට බැඳී සිටී.
5. **Policymakers & Healthcare Regulators (ප්‍රතිපත්ති සම්පාදකයන් සහ නියාමකයන්):** වෛද්‍ය උපකරණ සහ රෝහල් කළමනාකරණ මෘදුකාංග සඳහා subgroup clinical validation නීති පැනවීමේ අවශ්‍යතාවයට මුහුණ දෙයි.

#### Q2: නියෝජනය අඩු කණ්ඩායම් (underrepresented groups) AI මඟින් වැරදියට හඳුනා ගතහොත් ඔවුන්ට ඇතිවන අවදානම් මොනවාද? රෝහල ලබා ගන්නා ප්‍රතිලාභ මොනවාද?
- **Risks for Underrepresented Groups:**
  - **Compounded Structural Deprivation:** මුලින්ම සමාජ-ආර්ථික දුෂ්කරතා නිසා වෛද්‍ය පහසුකම් අඩුවෙන් ලැබීමත්, දෙවනුව ඒ අඩුවෙන් වෛද්‍ය පහසුකම් ලැබීමම (අඩු වියදම) හේතුවක් කරගෙන AI එක විසින් ඔවුන්ට අනාගත වෛද්‍ය ආධාරත් කපා හැරීමත් යන ද්විත්ව අසාධාරණයට (double penalty) ලක් වීම.
- **Benefits Gained by the Hospital:**
  - දහස් ගණනක් රෝගීන්ගේ වාර්තා අතරින් ඉහළ මූල්‍ය පිරිවැයක් දරන රෝගීන් ක්ෂණිකව හඳුනා ගැනීම (resource allocation efficiency) සහ අයවැය පුරෝකථනය කිරීමේ පහසුව.

#### Q3: Utilitarian දෘෂ්ටිකෝණයකින්, ඇතැම් කණ්ඩායම්වලට වඩා නරක ප්‍රතිකාර ලැබීම පිළිගත හැකිද?
- **සැබෑ සෞඛ්‍ය උපයෝගිතාවාදය (Health Utilitarianism / QALYs Maximisation) අනුව මෙය සම්පූර්ණයෙන්ම අසාර්ථකයි!**
  - Utilitarianism හි ඉලක්කය විය යුත්තේ මුදල් වියදම (dollars) අවම කිරීම පමණක් නොව, සමස්ත මානව වේදනාව අවම කිරීම සහ ජීවිත ආරක්ෂා කිරීමයි (**Quality-Adjusted Life Years - QALYs** උපරිම කිරීම).
  - වඩාත්ම අසාධ්‍ය කළු ජාතික රෝගීන් ($26.3\%$ වැඩි රෝග සහිත) මඟ හැර, ඊට වඩා නිරෝගී නමුත් වැඩි මුදලක් වියදම් කරන රෝගීන්ට සීමිත හෙද සම්පත් ලබා දීමෙන් සිදු වන්නේ **සමස්ත සෞඛ්‍ය යහපත අඩු වීමයි (suboptimal aggregate health outcome)**.

#### Q4: Deontological දෘෂ්ටිකෝණයකින්, කාර්යක්ෂමතාව අඩු වුවත් සමාන සත්කාර (equal care) ලබා දීමට රෝහල්වලට සහ නිර්මාණකරුවන්ට යුතුකමක් (duty) තිබේද?
- **ඔව්, පැහැදිලි සහ නොබිඳිය හැකි යුතුකමක් ඇත!**
  - වෛද්‍ය ආචාරධර්මවල (Biomedical Ethics — Beauchamp & Childress) මූලික කුළුණු වන **Beneficence (යහපත සැලසීම)**, **Non-Maleficence (හානි නොකිරීම)**, සහ **Distributive Justice (සාධාරණ බෙදී යාම)** අනුව, සෑම රෝගියෙකුටම ඔහුගේ මුදල් පසුම්බිය හෝ ජනවර්ගය නොසලකා ඔහුගේ **වෛද්‍යමය අවශ්‍යතාවයට (clinical need)** අනුරූපව ප්‍රතිකාර ලැබීමේ මූලික අයිතියක් ඇත.

#### Q5: රෝහල්වල මෙවැනි පද්ධති භාවිතය සහ නියාමනය සඳහා වඩාත් ඒත්තු ගැන්විය හැකි මඟපෙන්වීමක් සපයන්නේ කවර ආචාරධර්ම න්‍යායද?
- **Rawlsian Distributive Justice (Justice as Fairness) සහ Deontological Duty of Care** සංකලනය වඩාත්ම ඒත්තු ගැන්විය හැකි රාමුව සපයයි.
- **හේතුව:** John Rawls ගේ **Difference (Maximin) Principle** අනුව, සෞඛ්‍ය සම්පත් බෙදා හැරීමේ පද්ධතියක් සැලසුම් කළ යුත්තේ සමාජයේ වඩාත්ම අසරණ සහ වැඩිම රෝග පීඩාවන්ට ලක්ව සිටින කණ්ඩායමට (least advantaged / sickest patients) උපරිම ප්‍රතිලාභය ලැබෙන පරිදිය. ඒ අනුව රෝහල් AI නියාමනයේදී **Financial Cost Proxies** තහනම් කර **Direct Clinical Biomarkers** පමණක් target variable ලෙස භාවිතා කිරීම නීතියෙන් අනිවාර්ය කළ යුතුය.

---

## 6. Case 4: Generative AI Deepfakes & Synthetic Disinformation (`2.Bias_Case_Studies-1.pdf`, Page 4)

> **ශාස්ත්‍රීය මූලාශ්‍රය (Reference):**  
> Vaccari, C., & Chadwick, A. (2020). Deepfakes and disinformation: Exploring the impact of synthetic political video on deception, uncertainty, and trust in news. *Social Media + Society*, 6(1).

### 6.1 පර්යේෂණ පසුබිම: රැවටීමට (Deception) එහා ගිය "Epistemic Uncertainty" අර්බුදය
Generative AI (GANs, Diffusion Models, Voice Cloning) මඟින් සැබෑ පුද්ගලයෙකු කිසිදා නොකියූ හෝ නොකළ දෙයක් කරන බවට ඉතාම තාත්වික වීඩියෝ සහ හඬපට (**Deepfakes / Synthetic Media**) නිර්මාණය කළ හැකිය.

**Vaccari & Chadwick (2020)** විසින් දේශපාලන deepfake වීඩියෝ (උදා: Barack Obama ගේ Jordan Peele deepfake පරීක්ෂණය) යොදා ගනිමින් සිදු කළ ප්‍රಾಯෝගික අධ්‍යයනයෙන් ඉතාම වැදගත් සොයාගැනීමක් කළා:
1. **Direct Deception (සෘජු රැවටීම):** ඇතැම් ප්‍රේක්ෂකයන් ව්‍යාජ වීඩියෝව සත්‍යයක් ලෙස විශ්වාස කර රැවටීමට ලක් වේ.
2. **Systemic Uncertainty & Corrosion of Trust (අවිනිශ්චිතතාවය සහ විශ්වාසය බිඳ වැටීම — ප්‍රධානතම හානිය!):** මිනිසුන් deepfake එකකට සෘජුවම නොරැවටුණත්, ඕනෑම වීඩියෝවක් ව්‍යාජ විය හැකි බව දැනගත් විට ඔවුන් තුළ **"කිසිදු ප්‍රවෘත්තියක් හෝ සාක්ෂියක් විශ්වාස කළ නොහැක"** යන ගැඹුරු සැකය (**Epistemic Uncertainty / Indiscriminate Cynicism**) ඇති වේ!
3. **The Liar's Dividend (බොරුකාරයාගේ ලාභාංශය):** දූෂිත දේශපාලනඥයන්ට හෝ අපරාධකරුවන්ට තමන්ගේ සැබෑ වැරදි සහිත සත්‍ය වීඩියෝ පවා *"ඒක AI Deepfake එකක්!"* කියා ප්‍රතික්ෂේප කිරීමට හැකියාව ලැබේ.

---

### 6.2 Case 4 සඳහා Guiding Questions 5ට සම්පූර්ණ පිළිතුරු (`2.Bias_Case_Studies-1.pdf`, Page 4)

#### Q1: ප්‍රධාන පාර්ශ්වකරුවන් (Main Stakeholders) කවුරුන්ද? ඔවුන්ට විවිධාකාරයෙන් බලපෑම් එල්ල වන්නේ කෙසේද?
1. **The Public / Voters (මහජනතාව සහ ඡන්දදායකයන්):** සත්‍ය සහ අසත්‍ය වෙන් කර හඳුනා ගැනීමට නොහැකි වීමෙන් (epistemic pollution) ප්‍රජාතන්ත්‍රවාදී තීරණ ගැනීමේ ස්වාධීනත්වය (human agency) අහිමි වීම සහ මූල්‍ය වංචාවලට (voice-cloning scams) හසු වීම.
2. **Politicians & Public Figures (දේශපාලනඥයන්):** මැතිවරණ ආසන්නයේදී ව්‍යාජ වීඩියෝ මඟින් කීර්තිනාමය විනාශ වීම හෝ අනෙක් අතට *Liar's Dividend* හරහා සැබෑ වගවීමෙන් පැනයාම.
3. **Journalists & News Organisations (මාධ්‍යවේදීන් සහ ප්‍රවෘත්ති ආයතන):** වීඩියෝ මූලාශ්‍ර තහවුරු කිරීමට (forensic verification) අධික කාලයක් හා පිරිවැයක් දැරීමට සිදුවීම සහ Vaccari & Chadwick පෙන්වා දුන් පරිදි සමාජ මාධ්‍ය ප්‍රවෘත්ති කෙරෙහි මහජන විශ්වාසය බිඳ වැටීම.
4. **Impersonation Victims (අනන්‍යතා අවභාවිතයට ලක්වන වින්දිතයන් — විශේෂයෙන් කාන්තාවන්):** අවසරයකින් තොරව නිර්මාණය කරන ලිංගික deepfakes (**Non-Consensual Intimate Imagery - NCII** — deepfakes වලින් $>90\%$ක්ම කාන්තාවන් ඉලක්ක කරගත් NCII වේ) සහ හඬ අනුකරණ නිසා දැඩි මානසික කම්පනයට, හිරිහැරවලට සහ චරිත ඝාතනයට ලක් වීම.
5. **AI Developers & Platforms (Generative AI නිර්මාණකරුවන් සහ සමාජ මාධ්‍ය ජාල):** නිර්මාණශීලී මෙවලම් වෙළඳපොළට නිකුත් කිරීමෙන් ආදායම් ලැබුවත්, ආරක්ෂක වැටවල් (guardrails) සහ watermarking නොමැති වීමෙන් මහා පරිමාණ සමාජ හානිවලට වගකිව යුතු වේ.

#### Q2: Deepfakes මඟින් ඇති කළ හැකි බරපතලම හානි (Harms) මොනවාද? එහි අර්ථවත් ප්‍රතිලාභ (Benefits) තිබේද?
- **Most Significant Harms:**
  - **Democratic Subversion & Epistemic Decay:** මැතිවරණ කඩාකප්පල් කිරීම, වාර්ගික කෝලාහල ඇවිලවීම, සහ *"Seeing is believing"* යන මානව සාක්ෂි පදනම බිඳ දැමීම.
  - **Gendered Violence & Fraud:** කාන්තාවන් ඉලක්ක කරගත් NCII හිරිහැර සහ පවුලේ සාමාජිකයන්ගේ හඬ අනුකරණය කර මුදල් කොල්ලකෑම.
- **Meaningful Benefits:**
  - **Healthcare & Accessibility:** ALS හෝ උගුරේ පිළිකා නිසා කතා කිරීමේ හැකියාව අහිමි වූ රෝගීන්ට තමන්ගේම ස්වභාවික කටහඬ නැවත ලබා දීම.
  - **Education, Film & Multilingual Dubbing:** ඓතිහාසික චරිත ප්‍රතිනිර්මාණය කිරීම, චිත්‍රපට දෘශ්‍ය ප්‍රයෝග (VFX), සහ අධ්‍යාපනික වීඩියෝ ලොව ඕනෑම භාෂාවකට තොල් චලනයන් (lip-sync) සමඟ පරිවර්තනය කිරීම.

#### Q3: Utilitarian දෘෂ්ටිකෝණයකින්, Generative AI හි නිර්මාණශීලී සහ නවෝත්පාදන ප්‍රතිලාභ මඟින් වැරදි තොරතුරු (misinformation) සහ හානි පිළිබඳ අවදානම අභිබවා යයිද?
- **නියාමනය නොකළ (Unregulated) Deepfakes වලදී හානිය ප්‍රතිලාභවලට වඩා බෙහෙවින් වැඩිය!**
  - Utilitarian ගණනය කිරීමකදී චිත්‍රපට කර්මාන්තයට හෝ විනෝදාස්වාදයට ලැබෙන පහසුව (pleasure/convenience), ප්‍රජාතන්ත්‍රවාදී මැතිවරණ පද්ධතියක් බිඳ වැටීමෙන්, මහජන විශ්වාසය විනාශ වීමෙන්, සහ කාන්තාවන් දහස් ගණනක් NCII වින්දිතයන් බවට පත්වීමෙන් ඇතිවන දැවැන්ත සමාජ වේදනාවට (systemic disutility) කිසිසේත්ම සම කළ නොහැක.
  - කෙසේ වෙතත්, **Rule Utilitarianism** අනුව තාක්ෂණය සම්පූර්ණයෙන්ම තහනම් කරනවා වෙනුවට, අවසර ලත් වෛද්‍ය/අධ්‍යාපනික භාවිතයන්ට ඉඩ දී, අනවසර පුද්ගල අනුකරණය (non-consensual impersonation) දැඩි ලෙස තහනම් කිරීමෙන් සහ ලේබල් කිරීමෙන් ශුද්ධ උපයෝගිතාවය (net utility) උපරිම කළ හැකිය.

#### Q4: Deontological දෘෂ්ටිකෝණයකින්, ඇතැම් deepfakes හානිකර නොවන හෝ විනෝදාත්මක වුවත්, අන් අය රැවටීම (deceiving others) සැමවිටම වැරදිද?
- **ඔව්, කාන්ටියානු ආචාරධර්ම (Kantian Deontology) අනුව රැවටීම (Deception) සහ කැමැත්ත නොමැතිව අනන්‍යතාවය භාවිතා කිරීම සැමවිටම වැරදිය!**
  1. **Prohibition on Lying & Deception:** යම් වීඩියෝවක් කෘත්‍රිමව නිර්මාණය කරන ලද්දක් බව ප්‍රේක්ෂකයාට වසන් කරමින් එය සැබෑවක් ලෙස ඉදිරිපත් කිරීම, ප්‍රේක්ෂකයාගේ තාර්කික ස්වාධීනත්වය (rational autonomy) උල්ලංඝනය කරයි.
  2. **Violation of Bodily & Identity Autonomy:** පුද්ගලයෙකුගේ මුහුණ සහ කටහඬ ඔහුගේ අවසරයකින් (explicit consent) තොරව ගෙන ඔහු කිසිදා නොකියූ දෙයක් කියන බවට වීඩියෝවක් සෑදීම, එම පුද්ගලයාගේ ගරුත්වය (dignity) කෙලෙසා ඔහුව හුදු මෙවලමක් (mere means) බවට පත් කිරීමකි. (නමුත් අදාළ නළුවාගේ කැමැත්ත ඇතිව සහ "මෙය AI නිර්මාණයකි" යන පැහැදිලි ලේබලය සහිතව ඉදිරිපත් කරන විනෝදාත්මක වීඩියෝවකදී රැවටීමක් සිදු නොවන බැවින් එය Deontology යටතේ වරදක් නොවේ).

#### Q5: Deepfake තාක්ෂණය නියාමනය කිරීම සහ වගකීම් සහගතව භාවිතා කිරීම සඳහා වඩාත් හොඳින් මඟපෙන්වන්නේ කවර ආචාරධර්ම රාමුවද?
- **Deontological Rights-Based Boundaries (දැඩි අයිතිවාසිකම් සීමාවන්) + Rule-Utilitarian Risk Governance** යන දෙමුහුන් රාමුව (Hybrid Framework) හොඳම මඟපෙන්වීම සපයයි (මෙය **EU AI Act Article 50 / August 2026 Transparency Rules** තුළ සෘජුවම ක්‍රියාත්මක වේ):
  1. **Deontological Hard Rules:** පුද්ගල කැමැත්තෙන් තොරව නිර්මාණය කරන ලිංගික deepfakes (NCII), මැතිවරණ වංචා, සහ මූල්‍ය වංචා සම්පූර්ණයෙන්ම අපරාධමය වරදක් (criminal prohibition) බවට පත් කිරීම; සහ සෑම කෘත්‍රිම අන්තර්ගතයක්ම AI මඟින් නිපදවූ බවට අනිවාර්යයෙන්ම හෙළිදරව් කිරීම (**Mandatory Disclosure & C2PA Cryptographic Watermarking** — රැවටීම වැළැක්වීමේ යුතුකම).
  2. **Utilitarian Innovation Space:** ඉහත කැමැත්ත (Consent) සහ පාරදෘශ්‍ය ලේබල් කිරීම (Transparency) තෘප්ත කරන වෛද්‍ය, අධ්‍යාපනික සහ සිනමා නිර්මාණ සඳහා නවෝත්පාදන නිදහස ලබා දීම.

---

## 7. සිද්ධි අධ්‍යයන 5 හි සංසන්දනාත්මක සාරාංශ වගුව (Master Synthesis Matrix)

```mermaid
flowchart TD
    Cases["Module 02: Five Landmark AI Bias & Fairness Case Studies"]

    Cases --> GS["0. MIT Gender Shades (2018)\n• Door 1: Representation Gap (80%+ light skin)\n• 0.8% (Light Men) vs 34.7% (Dark Women)\n• Fix: Intersectional Subgroup Benchmarking"]
    Cases --> C1["1. COMPAS Recidivism (2016)\n• Door 1 & 2: Historical Policing + Proxies\n• 44.9% vs 23.5% FPR (Black vs White)\n• Conflict: Equalised Odds vs Calibration"]
    Cases --> C2["2. Amazon Recruiting AI (2018)\n• Door 1: 10-Yr Male-Dominated CVs\n• Penalised 'Women's' & Female Colleges\n• Lesson: Deleting gender fails (Proxy Leakage)"]
    Cases --> C3["3. Obermeyer Healthcare AI (2019)\n• Door 2: Target Proxy (Cost != Illness)\n• Black patients +26.3% sicker at same score\n• Fix: Target redesign -> 17.7% to 46.5%"]
    Cases --> C4["4. Generative AI Deepfakes (2020)\n• Door 3: Misuse at Scale & Deception\n• Epistemic Uncertainty & Liar's Dividend\n• Fix: Consent + Mandatory Watermarking"]

    style Cases fill:#0F172A,stroke:#334155,color:#FFFFFF,stroke-width:2px
    style GS fill:#FEF2F2,stroke:#EF4444
    style C1 fill:#FFFBEB,stroke:#F59E0B
    style C2 fill:#FEF3C7,stroke:#D97706
    style C3 fill:#EFF6FF,stroke:#3B82F6
    style C4 fill:#F3E8FF,stroke:#9333EA
```

---

## 8. 🛠️ ප්‍රායෝගික අභ්‍යාසය (Practical Hands-On Exercise): Obermeyer Healthcare Proxy Bias සහ COMPAS Disparity Python Simulation

### ගැටලුව (Problem Statement)
1. **COMPAS Simulation:** ProPublica වාර්තා කළ Broward County දත්තවලට ආසන්න Confusion Matrix අගයන් භාවිතා කරමින්, කළු ජාතික සහ සුදු ජාතික විත්තිකරුවන් සඳහා **FPR**, **FNR**, සහ **PPV (Calibration)** ගණනය කර, Northpointe සහ ProPublica යන දෙපාර්ශ්වයම තම තමන්ගේ ගණිතමය නිර්වචනය තුළ නිවැරදි වූයේ කෙසේදැයි පෙන්වන්න.
2. **Obermeyer Target Label Reformulation:** රෝගීන් 6 දෙනෙකුගේ කුඩා නියැදියක (3 Black, 3 White) **Healthcare Cost ($)** සහ **Chronic Illness Count** ලබා දී ඇත. Top-2 රෝගීන් විශේෂ සත්කාර වැඩසටහනට තෝරා ගන්නා විට, Target Variable එක Cost සිට Illness Count දක්වා වෙනස් කිරීමෙන් කළු ජාතික රෝගීන්ගේ ඇතුළත් වීමේ අනුපාතය වෙනස් වන ආකාරය Python මඟින් පෙන්වන්න.

### විසඳුම සහ Python කේතය (Worked Code Solution)

```python
# Part 1: COMPAS Two Kinds of "Fair" Verification
compas_data = {
    "Black Defendants": {"TP": 1369, "FP": 805, "FN": 532, "TN": 990},
    "White Defendants": {"TP": 505,  "FP": 349, "FN": 461, "TN": 1139}
}

print("=== PART 1: COMPAS AUDIT (ProPublica vs Northpointe) ===")
for group, m in compas_data.items():
    tp, fp, fn, tn = m["TP"], m["FP"], m["FN"], m["TN"]
    base_rate = (tp + fn) / (tp + fp + fn + tn)
    fpr = fp / (fp + tn) * 100
    fnr = fn / (tp + fn) * 100
    ppv = tp / (tp + fp) * 100
    acc = (tp + tn) / (tp + fp + fn + tn) * 100
    print(f"{group}:")
    print(f"  Base Rate (Recidivism Prevalence): {base_rate:.1%}")
    print(f"  Overall Accuracy                 : {acc:.1f}% (Northpointe metric)")
    print(f"  Predictive Parity (PPV)          : {ppv:.1f}% (Northpointe calibration)")
    print(f"  False Positive Rate (FPR)        : {fpr:.1f}% (ProPublica critique)")
    print(f"  False Negative Rate (FNR)        : {fnr:.1f}% (ProPublica critique)\n")

# Part 2: Obermeyer et al. (2019) Target Variable Reformulation
patients = [
    {"id": "P1", "race": "White", "cost_usd": 12500, "chronic_illnesses": 3},
    {"id": "P2", "race": "White", "cost_usd": 11200, "chronic_illnesses": 2},
    {"id": "P3", "race": "Black", "cost_usd": 9800,  "chronic_illnesses": 6},
    {"id": "P4", "race": "Black", "cost_usd": 8900,  "chronic_illnesses": 5},
    {"id": "P5", "race": "White", "cost_usd": 7500,  "chronic_illnesses": 2},
    {"id": "P6", "race": "Black", "cost_usd": 6200,  "chronic_illnesses": 4},
]

top_by_cost = sorted(patients, key=lambda x: x["cost_usd"], reverse=True)[:2]
top_by_need = sorted(patients, key=lambda x: x["chronic_illnesses"], reverse=True)[:2]

print("=== PART 2: OBERMEYER HEALTHCARE PROXY FIX ===")
print("Enrolled when predicting COST proxy      :", [(p["id"], p["race"], f"${p['cost_usd']}", f"{p['chronic_illnesses']} illnesses") for p in top_by_cost])
print("Enrolled when predicting ILLNESS severity:", [(p["id"], p["race"], f"${p['cost_usd']}", f"{p['chronic_illnesses']} illnesses") for p in top_by_need])
```

**Output පැහැදිලි කිරීම:**
- **Part 1 (COMPAS):** කණ්ඩායම් දෙකේම Overall Accuracy ($\sim 63.8\%$ vs $66.9\%$) සහ Predictive Parity ($\text{PPV}: 63.0\%$ vs $59.1\%$) ආසන්න වශයෙන් සමාන වේ (Northpointe ගේ තර්කය). නමුත් කළු ජාතිකයන්ගේ Base Rate එක ($51.4\%$) සුදු ජාතිකයන්ට ($39.4\%$) වඩා වැඩි බැවින්, **False Positive Rate එක කළු ජාතිකයන්ට $44.8\%$ක්** වන අතර සුදු ජාතිකයන්ට එය **$23.5\%$ක්** පමණි (ProPublica ගේ තර්කය).
- **Part 2 (Obermeyer):** Healthcare Cost proxy එක භාවිතා කළ විට නිදන්ගත රෝග 2–3ක් පමණක් ඇති සුදු ජාතික රෝගීන් දෙදෙනා (`P1`, `P2`) තේරෙන අතර, රෝග 5–6ක් ඇති ඉතා අසාධ්‍ය කළු ජාතික රෝගීන් (`P3`, `P4`) කැපී යයි. Target variable එක සැබෑ රෝගී බරපතලකම (Chronic Illnesses) ලෙස නිවැරදි කළ විගස `P3` සහ `P4` සාධාරණව තේරී පත් වේ!

---

## 9. 📝 Exam Revision Cheat Sheet (විභාග පුනරීක්ෂණ කෙටි සටහන)

| සිද්ධි අධ්‍යයනය (Case Study) | ප්‍රධාන සංඛ්‍යාලේඛන සහ ශාස්ත්‍රීය මූලාශ්‍රය | Bias ඇතුළු වූ දොරටුව සහ විභාග තීන්දුව (Verdict) |
| :--- | :--- | :--- |
| **0. MIT Gender Shades** | **Buolamwini & Gebru (2018)**; Pilot Parliaments Benchmark ($1,270$ faces); Light men error **$<1\%$ ($0.8\%$)** vs Dark women **up to $34.7\%$** (**40-fold gap**). | **Door 1 (Representation Gap):** කර්මාන්ත datasets $79\text{–}86\%$ සුදු සමක් ඇති අයගෙන් සමන්විත විය. විසඳුම: Intersectional subgroup slice testing. |
| **1. COMPAS Algorithm** | **Angwin et al. (2016, *ProPublica*)**; Black defendants labelled High Risk nearly **$2\times$** as often ($\text{FPR } 44.9\%$ vs $23.5\%$); *State v. Loomis (2016)*. | **Door 1 & 2 (Historical Policing + Fairness Metric Conflict):** ProPublica (Equalised Odds) vs Northpointe (Calibration). *Loomis* තීන්දුව: කිසිවිටෙකත් දඬුවමක එකම හේතුව ලෙස භාවිතා නොකළ යුතුය. |
| **2. Amazon Hiring Tool** | **Dastin (2018, *Reuters*)**; වසර 10ක පිරිමි මූලික CVs; *"women's"* සහ all-female colleges වලට ලකුණු කැපීම. | **Door 1 (Historical Skew & Proxy Leakage):** Gender label එක ඉවත් කළත් ක්‍රියා පද (verbs) හරහා proxy ප්‍රතිනිර්මාණය විය. Deontological non-discrimination මඟින් ප්‍රතික්ෂේප වේ. |
| **3. Healthcare AI Misdiagnosis** | **Obermeyer et al. (2019, *Science*)**; එකම ලකුණේදී කළු ජාතික රෝගීන්ට **$+26.3\%$** වැඩි නිදන්ගත රෝග; Fix එකෙන් පසු කළු ජාතික ඇතුළත් වීම **$17.7\% \rightarrow 46.5\%$** දක්වා ඉහළ ගියේය. | **Door 2 (Design / Measurement Shortcut):** *Illness severity* වෙනුවට *Healthcare cost* පුරෝකථනය කිරීම. Rawlsian Justice හා Deontological Duty of Care මඟින් clinical need මත පමණක් පදනම් වීම අනිවාර්ය කරයි. |
| **4. Generative AI Deepfakes** | **Vaccari & Chadwick (2020, *Social Media + Society*)**; Deception වලට අමතරව **Epistemic Uncertainty** (ප්‍රවෘත්ති විශ්වාසය බිඳ වැටීම) සහ **Liar's Dividend**. | **Door 3 (Deployment Misuse & Deception):** කාන්ටියානු ආචාරධර්ම අනුව රැවටීම හා අනවසර අනුකරණය (NCII) සැමවිටම වැරදිය. විසඳුම: Explicit Consent + Mandatory AI Watermarking (EU AI Act Art. 50). |
