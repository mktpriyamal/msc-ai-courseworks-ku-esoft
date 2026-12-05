# Lesson 3.2: Privacy Tensions, Privacy-Enhancing Technologies (PETs) & Surveillance Case Studies (AI පෞද්ගලිකත්වයේ ආචාරධාර්මික ගැටුම්, PETs තාක්ෂණයන් සහ නිරීක්ෂණ සිද්ධි අධ්‍යයන)

> **Module 03:** Data Privacy, Surveillance & Privacy-Enhancing Technologies  
> **Mapped Lecture Sources:**
> - `3_privacy.pdf` (Pages 12–17: Group Case Study Activity, Three Ethical Tensions in AI Privacy — Security, Innovation, Autonomy & Tension Poll)
> - `3.Privacy_Case_Studies.pdf` (Pages 1–3: Full Guiding Questions 1–6 & Academic References for Case 1: Facial Recognition in Public, Case 2: AI in Healthcare, and Case 3: Smart Home Devices)
> - `CI7522 Week2&3 - Ethical Landscape of AI.pdf` (Slides 20–21, 23, 28–30: Cambridge Analytica 2018, Australian Retail Facial Recognition 2024–25, Privacy by Design & PETs — Differential Privacy & Federated Learning, UK Policing Facial Recognition Workshop Evidence Pack, and Regulation Watch across EU, UK & Sri Lanka)

---

> [!TIP]
> **📚 Prerequisite / Dependency Lesson Series (පූර්ව අවශ්‍යතා පාඩම් මාලාව):**  
> මෙම පාඩමේදී ගැඹුරින් සාකච්ඡා කෙරෙන **Differential Privacy (ආන්තරික පෞද්ගලිකත්වය)**, **Federated Learning (ෆෙඩරේටඩ් ඉගෙනුම)**, **Utilitarianism vs. Deontology**, සහ **Biometric Data Protection Laws** පිළිබඳ ගණිතමය හා දාර්ශනික පදනම ප්‍රගුණ කිරීමට පහත Dependency පාඩම් කියවන්න:
> - [02_Differential_Privacy_and_Federated_Learning_From_Scratch.md](../dependencies/Dep_04_Privacy_Enhancing_Technologies_and_Data_Protection_Law/02_Differential_Privacy_and_Federated_Learning_From_Scratch.md)
> - [01_Anonymisation_Failures_Reidentification_and_k_Anonymity.md](../dependencies/Dep_04_Privacy_Enhancing_Technologies_and_Data_Protection_Law/01_Anonymisation_Failures_Reidentification_and_k_Anonymity.md)
> - [03_GDPR_Article_22_and_Global_Data_Protection_Architecture.md](../dependencies/Dep_04_Privacy_Enhancing_Technologies_and_Data_Protection_Law/03_GDPR_Article_22_and_Global_Data_Protection_Architecture.md)
> - [01_Normative_Ethics_Consequentialism_and_Utilitarianism.md](../dependencies/Dep_01_Philosophical_Foundations_and_Normative_Ethics/01_Normative_Ethics_Consequentialism_and_Utilitarianism.md)
> - [02_Kantian_Deontology_and_Rights_Based_Ethics.md](../dependencies/Dep_01_Philosophical_Foundations_and_Normative_Ethics/02_Kantian_Deontology_and_Rights_Based_Ethics.md)

---

## 1. AI පෞද්ගලිකත්වයේ ප්‍රධාන ආචාරධාර්මික ගැටුම් තුන (Three Ethical Tensions in AI Privacy — `3_privacy.pdf` Slides 16–17)

AI පද්ධතිවලදී පෞද්ගලිකත්වය (Privacy) ආරක්ෂා කිරීම සැමවිටම සරල "හොඳ සහ නරක" අතර තේරීමක් නොවේ. බොහෝ විට එය සමාජයේ තවත් වටිනා ඉලක්කයක් සමඟ ගැටෙන **Ethical Tension (ආචාරධාර්මික ආතතියක් / ගැටුමක්)** නිර්මාණය කරයි. `3_privacy.pdf` හි 16 සහ 17 පිටුවල මෙවැනි ප්‍රධාන ගැටුම් 3 ක් සහ ඒ පිළිබඳව සිසුන්ගේ මත විමසුම (Live Poll, $N = 15$) ඉදිරිපත් කර ඇත:

| Ethical Tension (ආචාරධාර්මික ගැටුම) | Core Dilemma (මූලික ගැටලුව — Slide 16) | Student Poll: *"Which tension worries you the most?"* ($N=15$, Slide 17) |
| :--- | :--- | :---: |
| **1. Privacy vs. Security (පෞද්ගලිකත්වය එදිරිව ආරක්ෂාව)** | නිරීක්ෂණ තාක්ෂණයන් (Surveillance tech — උදා: Live Facial Recognition) මගින් අපරාධ සහ ත්‍රස්තවාදය අඩු කළ හැකිය; නමුත් එය නිරන්තර අධීක්ෂණයෙන් නිදහස්ව සිටීමට පුරවැසියාට ඇති අයිතිය (Right to be free from constant monitoring) ඛාදනය කරයි. | **11 Votes (73.3%)** 🔴 *(වැඩිම පිරිසක් බිය වන ගැටුම!)* |
| **2. Privacy vs. Autonomy (පෞද්ගලිකත්වය එදිරිව ස්වාධීනත්වය)** | සමාගම් අපේ පුරුදු (Habits), ආශාවන් (Desires), සහ දුර්වලතා (Weaknesses) ඇතුළු සියල්ලම දන්නේ නම්, අපට ඇත්තටම නිදහස් තීරණ (Free choices) ගත හැකිද? | **4 Votes (26.7%)** 🟠 |
| **3. Privacy vs. Innovation (පෞද්ගලිකත්වය එදිරිව නවෝත්පාදනය)** | AI දියුණු වන්නේ දත්ත මතයි; දත්ත එකතු කිරීම දැඩි ලෙස සීමා කළහොත් සෞඛ්‍ය සේවා (Healthcare), ප්‍රවාහනය (Transport) හෝ පුද්ගලාරෝපිත සේවාවල නවෝත්පාදනයන් මන්දගාමී විය හැකිය. | **0 Votes (0.0%)** ⚪ |

> [!NOTE]
> **Why Did "Privacy vs. Security" Win 73.3% of the Poll?**  
> Innovation මන්දගාමී වීම ගැන කිසිදු සිසුවෙකු (0 votes) කලබල නොවූ අතර, **73.3% ක්ම** වැඩිම අවදානමක් දුටුවේ **Privacy vs. Security** ගැටුම තුළයි. ඊට හේතුව රාජ්‍යයන් සහ පොලීසිය "ජාතික ආරක්ෂාව" හෝ "අපරාධ මැඩලීම" යන නාමයෙන් වරක් හඳුන්වා දෙන Mass Surveillance පද්ධති (Biometric cameras, watchlists) කිසිදාක ආපසු හරවා නොගැනීමයි (Ratchet effect).

![Module 3.2: Privacy Tensions, Privacy-Enhancing Technologies (PETs) & Policing Facial Recognition](images/lesson_3_2_pets_and_policing_facial_recognition.png)

---

## 2. Privacy by Design සහ Privacy-Enhancing Technologies (PETs) (`Week2&3` Slide 23)

දත්ත කාන්දු වීමක් (Data breach) හෝ නීතිමය දඩයක් වැදුණු පසු පැලැස්තර (Patches) දැමීම වෙනුවට, පද්ධතිය නිර්මාණය කරන මුල්ම අවස්ථාවේ සිටම ගෘහ නිර්මාණ ශිල්පය (System Architecture) තුළට පෞද්ගලිකත්වය කාවැද්දීම **Privacy by Design** සහ **Privacy-Enhancing Technologies (PETs)** මගින් සිදු කෙරේ.

### 2.1 Privacy by Design (Ann Cavoukian, 2009) — The 7 Architectural Strategies
1990 ගණන්වල ඔන්ටාරියෝහි Privacy Commissioner වූ Ann Cavoukian විසින් හඳුන්වා දී 2009 දී ජාත්‍යන්තර සම්මතයක් බවට පත් වූ **Privacy by Design** හි මූලික අදහස වන්නේ:  
*"Protection built in from the start — not patched on after the breach."* (ආරක්ෂාව මුල සිටම පද්ධතිය තුළ ගොඩනැගිය යුතුය — අනතුර වූ පසු පැලැස්තර දැමිය යුතු නැත).

Slide 23 හි මෙය ප්‍රායෝගික ඉංජිනේරු උපායමාර්ග (Strategies) 7 කින් සාරාංශ කරයි (Jaap-Henk Hoepman ගේ Privacy Design Strategies):

| Strategy Type | Strategy (උපායමාර්ගය) | Engineering Meaning (ඉංජිනේරුමය තේරුම) |
| :--- | :--- | :--- |
| **Data-Oriented Strategies (දත්ත මත ක්‍රියාත්මක වන)** | **1. Minimise (අවම කරන්න)** | අත්‍යවශ්‍යම දත්ත පමණක් එකතු කරන්න; අනවශ්‍ය ක්ෂේත්‍ර මුලදීම ඉවත් කරන්න. |
| | **2. Hide (සඟවන්න)** | දත්ත Encrypt කිරීම, Pseudonymise කිරීම හෝ අනවසර ඇස්වලට නොපෙනෙන සේ ආවරණය කිරීම. |
| | **3. Separate (වෙන් කරන්න)** | සියලුම දත්ත එකම මධ්‍යගත ගබඩාවක (Central silo) නොතබා, වෙන් වූ පද්ධතිවල හෝ පරිශීලකයාගේ උපාංගයේම (On-device) තබා ගැනීම. |
| | **4. Aggregate (සමූහගත කරන්න)** | තනි පුද්ගල වාර්තා වෙනුවට කණ්ඩායම්වල සාමාන්‍යයන්/එකතුවන් (Group summaries) ලෙස දත්ත සැකසීම. |
| **Process-Oriented Strategies (ක්‍රියාවලි මත ක්‍රියාත්මක වන)** | **5. Inform (දැනුවත් කරන්න)** | දත්ත ගන්නේ ඇයි සහ කරන්නේ කුමක්දැයි පැහැදිලිව පරිශීලකයාට පෙන්වන්න. |
| | **6. Control (පාලනය ලබා දෙන්න)** | තම දත්ත වෙනස් කිරීමට, මකා දැමීමට සහ අනුමැතිය ඉවත් කර ගැනීමට පරිශීලකයාට මෙවලම් දෙන්න. |
| | **7. Demonstrate (ඔප්පු කර පෙන්වන්න)** | Audit logs, DPIAs සහ Privacy certifications මගින් නීතියට අනුකූල බව නියාමකයන්ට ඔප්පු කර පෙන්වන්න. |

---

### 2.2 ප්‍රධාන Privacy-Enhancing Technologies (PETs) දෙක (`Week2&3` Slide 23)

```mermaid
flowchart LR
    subgraph DP["1. Differential Privacy (Calibrated Noise)"]
        D1["Raw Sensitive Database\n(e.g., 2020 US Census)"] --> D2["Mathematical Query f(D)\n+ Calibrated Noise ~ Lap(Δf / ε)"]
        D2 --> D3["Published Statistics:\n• Group trends stay TRUE\n• Single individuals VANISH"]
    end
    subgraph FL["2. Federated Learning (Model Travels to Data)"]
        F1["Central Server\nGlobal Model w_t"] <-->|"Sends model weights w_t\nReceives ONLY gradients Δw"| F2["User Smartphone / Hospital Node\nRaw data NEVER leaves device!"]
    end
    style DP fill:#eff6ff,stroke:#2563eb,stroke-width:2px
    style FL fill:#ecfdf5,stroke:#059669,stroke-width:2px
```

#### A. Differential Privacy (ආන්තරික පෞද්ගලිකත්වය — Calibrated Mathematical Noise)
- **මූලික අදහස (Core Intuition — Slide 23):**  
  *"Differential privacy: calibrated noise — statistics stay true, individuals vanish (2020 US Census)."*  
  දත්ත ගබඩාවකින් සංඛ්‍යාලේඛන ලබා ගන්නා විට හෝ AI Model එකක් පුහුණු කරන විට, ඉතා නිවැරදිව ගණනය කරන ලද **ගණිතමය ඝෝෂාවක් (Calibrated Mathematical Noise — උදා: Laplace හෝ Gaussian Noise)** ප්‍රතිඵලයට එකතු කරනු ලැබේ.
- **ගණිතමය සහතිකය ($\epsilon$-Differential Privacy):**  
  Cynthia Dwork (2006) විසින් හඳුන්වා දුන් සමීකරණයට අනුව, එක් පුද්ගලයෙකුගේ දත්ත ඇතුළත් දත්ත කුලකයක් ($D_1$) සහ එම පුද්ගලයා ඉවත් කළ දත්ත කුලකයක් ($D_2$) මත Randomized Algorithm $\mathcal{M}$ ක්‍රියාත්මක කළ විට:
  $$\Pr[\mathcal{M}(D_1) \in S] \le e^{\epsilon} \cdot \Pr[\mathcal{M}(D_2) \in S]$$
  මෙහි **$\epsilon$ (Epsilon / Privacy Budget)** අගය කුඩා වන තරමට වැඩි Noise ප්‍රමාණයක් එක් වන අතර පුද්ගලයාගේ පෞද්ගලිකත්වය උපරිමයෙන් ආරක්ෂා වේ. සමස්ත ජනගහනයේ සංඛ්‍යාලේඛන (Aggregate statistics) නිවැරදිව පවතින අතර, කිසිදු තනි පුද්ගලයෙකු එම දත්ත කුලකයේ සිටියාද නැද්ද යන්න ප්‍රහාරකයෙකුට සොයාගත නොහැක (Individuals vanish!).
- **Real-World Landmark Application:** **2020 US Census (ඇමරිකානු ජන සංගණනය)** මිලියන 330 ක ජනතාවගේ ජනවිකාස දත්ත Re-identification ප්‍රහාරවලින් ආරක්ෂා කර ප්‍රසිද්ධ කිරීමට Differential Privacy භාවිතා කළේය.

#### B. Federated Learning (ෆෙඩරේටඩ් ඉගෙනුම — The Model Travels to Your Data)
- **මූලික අදහස (Core Intuition — Slide 23):**  
  *"Federated learning: the model travels to your data; raw data never leaves the device."*  
  සාම්ප්‍රදායික Machine Learning වලදී සියලුම පරිශීලකයන්ගේ Raw Data (ඡායාරූප, කෙටි පණිවිඩ, රෝහල් වාර්තා) එක් මධ්‍යගත Cloud Server එකකට එකතු කරයි. **Federated Learning** (Google විසින් 2016–2017 දී හඳුන්වා දුන්) මෙම ක්‍රියාවලිය උඩුයටිකුරු කරයි:
  1. Central Server එක මගින් AI Model එකේ පිටපතක් ඔබේ ජංගම දුරකථනයට හෝ රෝහල් පරිගණකයට එවයි (**The model travels to your data**).
  2. ඔබේ උපාංගය තුළ ඇති දත්ත භාවිතා කරමින් උපාංගය ඇතුළතම Model එක පුහුණු වේ (Local Training).
  3. උපාංගයෙන් පිටතට යන්නේ Model එක ඉගෙන ගත් ගණිතමය බර වෙනස්වීම් (**Weight updates / Gradients $\Delta w$**) පමණි; **ඔබේ මුල් දත්ත (Raw Data) කිසිවිටෙකත් ඔබේ උපාංගයෙන් පිටතට යන්නේ නැත!**

#### C. PETs තාක්ෂණයන්ගේ ව්‍යුහාත්මක සීමාවන් (Structural Limits of Privacy Tech — Slide 23)
තාක්ෂණයෙන් පමණක් Privacy ගැටලුව විසඳිය හැකිද? Slide 23 ඉතා තියුණු යථාර්ථවාදී විවේචනයක් ඉදිරිපත් කරයි:
- **"Limits: privacy tech constrains collectors — it can't stop a determined collector with legal power."**  
  (PETs තාක්ෂණයන් මගින් දත්ත රැස්කරන්නන්ට තාක්ෂණික සීමා පැනවිය හැකි වුවත්, නීතිමය බලය සහිතව හිතාමතාම දත්ත රැස් කිරීමට තීරණය කළ රජයක් හෝ බලවත් ආයතනයක් නැවැත්වීමට තාක්ෂණයට පමණක් නොහැක.)
- **"The real fight: defaults and incentives — systems collect because data is profitable."**  
  (සැබෑ සටන ඇත්තේ **Default Settings (පෙරනිමි සැකසුම්)** සහ **ආර්ථික දිරිගැන්වීම් (Incentives)** තුළයි — පද්ධති දිගින් දිගටම දත්ත එකතු කරන්නේ දත්ත යනු ලාභ උපයන ධන උල්පතක් වන නිසාය!)

> [!TIP]
> **🔗 Deep-Dive Technical Link:**  
> **Laplace Mechanism**, **Randomized Response**, සහ **Federated Averaging (FedAvg)** ඇල්ගොරිතම පියවරෙන් පියවර Python කේත සහිතව ඉගෙන ගැනීමට කියවන්න:  
> 👉 [02_Differential_Privacy_and_Federated_Learning_From_Scratch.md](../dependencies/Dep_04_Privacy_Enhancing_Technologies_and_Data_Protection_Law/02_Differential_Privacy_and_Federated_Learning_From_Scratch.md)

---

## 3. Deep-Dive Analysis of Five Surveillance & Privacy Case Studies (නිරීක්ෂණ සහ පෞද්ගලිකත්ව සිද්ධි අධ්‍යයන 5 ක ගැඹුරු විශ්ලේෂණය)

දැන් අපි `3.Privacy_Case_Studies.pdf` (Pages 1–3), `3_privacy.pdf` (Pages 13–15), සහ `CI7522 Week2&3` (Slides 20–21, 28–30) හි ඇතුළත් **සිද්ධි අධ්‍යයන (Case Studies) 5 ම** සියලුම **Guiding Questions (1–6)** සහ **Academic References** සහිතව 100% ක්ම විශ්ලේෂණය කරමු.

---

### Case 1: Facial Recognition in Public & Policing (ප්‍රසිද්ධ ස්ථානවල සහ පොලිස් සේවයේ මුහුණු හඳුනාගැනීමේ තාක්ෂණය)
> **Academic Reference (`3.Privacy_Case_Studies.pdf` Page 1 & `3_privacy.pdf` Slide 13):**  
> Garvie, C., Bedoya, A., & Frankle, J. (2016). *The Perpetual Line-Up: Unregulated Police Face Recognition in America*. Georgetown Law Center on Privacy & Technology.  
> **Companion Workshop (`Week2&3` Slides 28–30):** *Facial Recognition in Policing? — The Evidence Pack & Regulation Watch.*

#### A. Georgetown Law Report (*The Perpetual Line-Up*, 2016) හි පසුබිම
Georgetown Law පර්යේෂකයන් පෙන්වා දුන්නේ ඇමරිකානු වැඩිහිටි ජනගහනයෙන් අඩකට වඩා වැඩි පිරිසකගේ (මිලියන 117 කට අධික) රියදුරු බලපත්‍ර සහ හැඳුනුම්පත් ඡායාරූප පොලිස් Facial Recognition ජාලවලට ඇතුළත් කර ඇති බවයි. කිසිදු අපරාධයකට සැක නොකළ අහිංසක පුරවැසියන් පවා දිනපතාම නොදැනුවත්වම **"Perpetual Police Line-Up" (සදාකාලික පොලිස් හඳුනාගැනීමේ පෙරට්ටුවක)** සිටුවා ඇත.

#### B. Guiding Questions 1–6 සඳහා සම්පූර්ණ විශ්ලේෂණාත්මක පිළිතුරු (`3.Privacy_Case_Studies.pdf` Page 1)

| # | Guiding Question (`3.Privacy_Case_Studies.pdf` Page 1) | Comprehensive Analytical Answer (විශ්ලේෂණාත්මක පිළිතුර) |
| :-: | :--- | :--- |
| **1** | **Who are the key stakeholders?** *(ප්‍රධාන පාර්ශවකරුවන් කවුරුන්ද?)* | • **Citizens & Passers-by (පුරවැසියන් සහ මගීන්):** කිසිදු දැනුම්දීමකින් හෝ කැමැත්තකින් තොරව තම ජෛවමිතික මුහුණු සලකුණු (Biometric faceprints) ස්කෑන් වන සාමාන්‍ය ජනතාව (විශේෂයෙන්ම ඉහළ False Positive අනුපාතයන්ට ගොදුරු වන වාර්ගික සුළුතර ප්‍රජාවන්).<br>• **Law Enforcement / Police (නීතිය ක්‍රියාත්මක කරන ආයතන):** අවශ්‍ය කරන සැකකරුවන් ඉක්මනින් හඳුනා ගැනීමට තාක්ෂණය භාවිතා කරන පොලිස් නිලධාරීන්.<br>• **Governments & Policy Makers (රජයන්):** මහජන ආරක්ෂාව සහ සිවිල් නිදහස තුලනය කළ යුතු බලධාරීන්.<br>• **Civil Rights & Privacy Groups (සිවිල් අයිතිවාසිකම් සංවිධාන):** Big Brother Watch, Liberty, ACLU වැනි මානව හිමිකම් කණ්ඩායම්.<br>• **Technology Companies / Vendors (තාක්ෂණික සමාගම්):** NEC, Clearview AI වැනි ඇල්ගොරිතම අලෙවි කරන පෞද්ගලික සමාගම්. |
| **2** | **How does constant surveillance affect citizens' privacy, autonomy, and freedom of expression?** *(නිරන්තර නිරීක්ෂණය පුරවැසියන්ගේ පෞද්ගලිකත්වයට, ස්වාධීනත්වයට සහ අදහස් ප්‍රකාශ කිරීමේ නිදහසට බලපාන්නේ කෙසේද?)* | • **Destruction of Public Anonymity:** ප්‍රසිද්ධ වීදියක නිර්නාමිකව ගමන් කිරීමට ඇති හැකියාව සහමුලින්ම අහෝසි කරයි.<br>• **Severe Chilling Effect on Freedom of Expression & Assembly:** සාමකාමී දේශපාලන විරෝධතාවකට (Protest), වෘත්තීය සමිති රැස්වීමකට හෝ සංවේදී සායනයකට සහභාගී වන පුරවැසියන් තම මුහුණු රජයේ දත්ත ගබඩාවක ලියාපදිංචි වේ යැයි බියෙන් එවැනි ප්‍රජාතන්ත්‍රවාදී අයිතිවාසිකම් භාවිතා කිරීමෙන් වැළකී සිටියි.<br>• **Loss of Autonomy:** තමන්ගේ ශරීරයේ අත්හළ නොහැකි ජෛවමිතික ලක්ෂණය (Face) තමන්ට එරෙහිව භාවිතා කරන Barcode එකක් බවට පත්වේ. |
| **3** | **What potential benefits might society gain?** *(සමාජයට ලැබිය හැකි ප්‍රතිලාභ මොනවාද?)* | • **Crime Reduction & Rapid Apprehension:** දරුණු අපරාධකරුවන්, ප්‍රචණ්ඩකාරී වරෙන්තුකරුවන් සහ ත්‍රස්තවාදී සැකකරුවන් ජනාකීර්ණ ස්ථානවලදී තත්පර කිහිපයක් තුළ හඳුනාගත හැකිය.<br>• **Locating Missing / Vulnerable Persons:** අතුරුදහන් වූ ළමුන්, පැහැරගැනීමට ලක්වූවන් හෝ Dementia රෝගීන් ඉක්මනින් සොයා ගැනීමට උපකාරී වේ.<br>• **Resource Efficiency:** පොලිස් මිනිස් ශ්‍රමය ඉතිරි කර ගැනීම. |
| **4** | **Utilitarian Perspective:** *Is it acceptable to reduce individual privacy if the technology significantly increases safety and prevents crime?* | • **Act Utilitarian View (පක්ෂ තර්කය):** මිලියන ගණනකගේ මුහුණු තත්පරයකට ස්කෑන් වීමෙන් සිදුවන සුළු අපහසුතාවයට වඩා, බෝම්බ ප්‍රහාරයක් හෝ මිනීමැරුමක් වැළැක්වීමෙන් ලැබෙන සමස්ත ආරක්ෂාව (Aggregate Utility / Greatest good for the greatest number) ඉහළ නම් එය සාධාරණීකරණය කළ හැකිය.<br>• **Rule Utilitarian Critique (විරුද්ධ තර්කය):** සෑම පුරවැසියෙකුම සැකකරුවෙකු ලෙස සලකන නීතියක් ස්ථාපිත කළ විට, මුළු සමාජය පුරාම ඇතිවන භීතිය, පොලීසිය කෙරෙහි විශ්වාසය බිඳවැටීම සහ කළු ජාතිකයන් වැරදියට අත්අඩංගුවට පත්වීම (False positives) නිසා දිගුකාලීනව සමස්ත සමාජ යහපතට වඩා විශාල හානියක් (Net Disutility) සිදු වේ. |
| **5** | **Deontological Perspective:** *Does constant surveillance violate an individual's right to privacy, even if it keeps society safer?* | • **Strict Violation of Kantian Duty & Rights:** ඔව්! Kantian Deontology අනුව අපරාධ අඩු කිරීම යන යහපත් ප්‍රතිඵලය (Outcome) වෙනුවෙන් නිර්දෝෂී පුරවැසියන්ගේ මූලික අයිතිවාසිකම් සහ **Autonomy** උල්ලංඝනය කළ නොහැක.<br>• **Formula of Humanity:** කිසිදු වරදක් නොකළ මිලියන ගණනක් ජනතාවගේ ජෛවමිතික දත්ත ඔවුන්ගේ කැමැත්තෙන් තොරව පොලිස් දැලකට හසු කර ගැනීම යනු මිනිසුන්ව හුදෙක් ආරක්ෂක අරමුණක් සඳහා **"Mere Means (මාධ්‍යයක් පමණක්)"** ලෙස භාවිතා කිරීමකි. එය **Presumption of Innocence (නිර්දෝෂීභාවයේ පූර්ව නිගමනය)** බිඳ දමයි. |
| **6** | **Verdict & Limits:** *Which perspective better addresses the dilemma, and what limits should be placed?* | • **Best Ethical Resolution:** **Rights-Based / Deontological Constitutional Guardrails** මගින් මූලික සීමාවන් පැනවිය යුතු අතර, එම දැඩි සීමාවන් ඇතුළත පමණක් Utilitarian ආරක්ෂක ප්‍රතිලාභ ලබා ගත යුතුය.<br>• **Mandatory Limits:** (1) ප්‍රසිද්ධ ස්ථානවල සාමාන්‍ය Live Mass Surveillance තහනම් කිරීම; (2) පැහැරගැනීම් හෝ ආසන්න ත්‍රස්ත ප්‍රහාර වැනි බරපතල අපරාධ සඳහා පමණක් **Judicial Warrant (අධිකරණ වරෙන්තුවක්)** මත භාවිතා කිරීම; (3) වරදකරුවන් නොවූ පුද්ගලයන්ගේ ඡායාරූප Watchlist වලින් වහාම ඉවත් කිරීම; (4) ස්වාධීන Demographic Bias Audits අනිවාර්ය කිරීම. |

---

#### C. The UK Policing Workshop: The Evidence Pack (`Week2&3` Slide 29)
එක්සත් රාජධානියේ (UK) පොලිස් බලකායන් (උදා: Metropolitan Police, South Wales Police) විසින් ප්‍රසිද්ධ වීදිවල **Live Facial Recognition (LFR)** භාවිතා කිරීම පිළිබඳ සැබෑ සාක්ෂි ගොනුව (Evidence Pack) Slide 29 හි Fault Lines 5 ඔස්සේ මෙසේ ඉදිරිපත් කරයි:

1. **Bias (පක්ෂග්‍රාහීත්වය):** පොලිස් නිලධාරීන් විසින් භාවිතා කළ **Default Threshold Setting (පෙරනිමි සැකසුම)** මගින් කළු ජාතිකයන්ව (Black people) වැරදියට හඳුනා ගැනීමේ (Misidentification / False Positive) සම්භාවිතාව සුදු ජාතිකයන්ට වඩා ඉහළ මට්ටමක පැවතුණි (National Physical Laboratory පරීක්ෂණ මගින් තහවුරු විය).
2. **Transparency (විනිවිදභාවය):** කැමරාවලින් ස්කෑන් කරනු ලබන බහුතරයක් ජනතාවට ඒ බව කිසිවිටෙකත් දැනුම් දෙන්නේ නැත; තමන්ව ස්කෑන් වූවාදැයි සොයා ගැනීම හිතාමතාම දුෂ්කර කර ඇත.
3. **Accountability (වගවීම):** මේ සඳහා පාර්ලිමේන්තුවෙන් සම්මත කළ විශේෂ පනතක් (**No specific statute**) හෝ අධිකරණ වරෙන්තුවක් (**No warrant**) නොමැත — අධීක්ෂණය සිදුවන්නේ සාමාන්‍ය දත්ත නීති සහ CCTV ආචාර ධර්ම සංග්‍රහයන් (CCTV codes) මගින් පමණි.
4. **Privacy (පෞද්ගලිකත්වය):** UK පොලීසිය විසින් **වසරකට මුහුණු මිලියන 9.25 ක් (9.25 million faces a year)** ස්කෑන් කරනු ලබයි! 2020 දී අභියාචනාධිකරණය (*R (Bridges) v. Chief Constable of South Wales Police*) විසින් එක් පොලිස් බලකායක බලපෑම් තක්සේරුව (DPIA & Equality Impact Assessment) නීතිවිරෝධී සහ දෝෂසහගත (Defective) බවට තීන්දු කළේය.
5. **Human Agency (මානව ස්වාධීනත්වය):** මහමග යන පුරවැසියෙකුට මීට Consent දීමට හෝ ප්‍රතික්ෂේප කිරීමට ක්‍රමයක් නැත; පාර්ලිමේන්තු කමිටු මෙය නීතිමය පදනමක් නොමැති බරපතල අතපෙවීමක් ලෙස හඳුන්වයි. වඩාත්ම භයානක කරුණ නම්, **කිසිදාක අධිකරණයකින් චෝදනා ගොනු නොකළ (People never charged — no court ever saw their case)** පුද්ගලයන්ගේ පොලිස් අත්අඩංගුවේදී ගත් ඡායාරූප (Custody photos) පවා LFR Watchlists වලට ඇතුළත් කර තිබීමයි!

---

#### D. Regulation Watch: Same Machine, Three Jurisdictions (`Week2&3` Slide 30 — Crucial for Learning Outcome 1!)
එකම Facial Recognition යන්ත්‍රය ප්‍රජාතන්ත්‍රවාදී රටවල් තුනක් (EU, UK, Sri Lanka) විසින් නියාමනය කරන්නේ කෙසේද? (මෙය CI7522 විභාගයේ **Learning Outcome 1** සඳහා සෘජුවම අදාළ වන සංසන්දනයයි):

| Jurisdiction (රට / කලාපය) | Legal Status of Police Live Facial Recognition (`Week2&3` Slide 30) | Regulatory Evaluation & Loopholes |
| :--- | :--- | :--- |
| **🇪🇺 European Union (EU AI Act)** | **BANNED in Public since February 2025:**<br>ප්‍රසිද්ධ ස්ථානවල පොලීසිය විසින් සිදුකරන Real-time remote biometric identification **2025 පෙබරවාරි 2 සිට නීතියෙන් තහනම් (Prohibited under Art. 5)** කර ඇත. | **Narrow Exceptions Only:** පැහැරගැනීමට ලක්වූවන් සෙවීම, ආසන්න ත්‍රස්ත ප්‍රහාරයක් වැළැක්වීම හෝ දරුණු අපරාධකරුවෙකු ඉලක්ක කරගත් අධිකරණ වරෙන්තුවක් (Prior judicial authorisation) මත පමණක් දැඩි කොන්දේසි යටතේ අවසර ලැබේ. |
| **🇬🇧 United Kingdom (UK)** | **NO Primary Legislation (Patchwork Governance):**<br>Facial recognition සඳහාම වෙන් වූ පාර්ලිමේන්තු පනතක් නොමැත. Common law පොලිස් බලතල, Data Protection Act 2018 සහ Surveillance Camera Codes මත යැපේ. | කළු ජාතිකයන් වැරදියට හඳුනාගත් Default setting එක නිවැරදි කළේ නීතියකින් නොව හුදු **Operational Guidance (මාර්ගෝපදේශයකින්)** පමණි. පොලීසියටම තමන්ගේ Watchlist තීරණය කිරීමට පුළුල් අභිමතයක් ඇත. |
| **🇱🇰 Sri Lanka** | **NO Facial-Recognition Law Yet:**<br>මුහුණු හඳුනාගැනීමේ තාක්ෂණය සඳහා විශේෂිත නීතියක් නොමැත. **PDPA (2021/2022)** මගින් Biometric දත්ත ආවරණය කරයි. | ජාතික AI උපායමාර්ගයේ (*AI Sri Lanka 2028*) සඳහන් ආරක්ෂණ යෝජනා (Strategy safeguards) තවමත් බලාත්මක නීති (Binding law) බවට පත්ව නැත. ජාතික ආරක්ෂක නිදහස් කිරීම් (National security exemptions) පුළුල් වීමේ අවදානමක් පවතී. |

---

### Case 2: AI in Healthcare & Biomedical Big Data (සෞඛ්‍ය සේවයේ AI සහ වෛද්‍ය දත්ත)
> **Academic Reference (`3.Privacy_Case_Studies.pdf` Page 2 & `3_privacy.pdf` Slide 14):**  
> Mittelstadt, B. D., & Floridi, L. (2016). *The Ethics of Big Data: Current and Foreseeable Issues in Biomedical Contexts*. Science and Engineering Ethics, 22(2), 303–341.

#### Guiding Questions 1–6 සඳහා සම්පූර්ණ විශ්ලේෂණාත්මක පිළිතුරු (`3.Privacy_Case_Studies.pdf` Page 2)

| # | Guiding Question (`3.Privacy_Case_Studies.pdf` Page 2) | Comprehensive Analytical Answer (විශ්ලේෂණාත්මක පිළිතුර) |
| :-: | :--- | :--- |
| **1** | **Who are the key stakeholders?** | • **Patients (රෝගීන්):** තමන්ගේ අතිශය සංවේදී වෛද්‍ය සහ ජානමය වාර්තා (EHRs, DNA, scans) ලබා දෙන පුද්ගලයන්.<br>• **Healthcare Providers (රෝහල් සහ වෛද්‍යවරුන්):** උදා: UK NHS (Royal Free NHS Trust / DeepMind සිදුවීම).<br>• **AI Developers & Tech Giants:** වෛද්‍ය දත්ත මත රෝග විනිශ්චය මාදිලි පුහුණු කරන සමාගම්.<br>• **Insurers & Employers (රක්ෂණ සමාගම් සහ සේවායෝජකයන්):** සෞඛ්‍ය අවදානම් දත්ත වාණිජ වාසි සඳහා භාවිතා කිරීමට උත්සාහ කළ හැකි පාර්ශව.<br>• **Regulators & Society at Large:** සෞඛ්‍ය බලධාරීන්, Data Protection Authorities සහ අනාගත රෝගීන්. |
| **2** | **What privacy risks do patients face when their sensitive health data is shared without their explicit consent?** | • **Stigmatisation & Discrimination:** මානසික රෝග, HIV, පිළිකා හෝ ජානමය රෝග පිළිබඳ දත්ත රක්ෂණ සමාගම් හෝ සේවායෝජකයන් අතට පත් වුවහොත් රැකියා අහිමි වීම හෝ රක්ෂණ වාරික ඉහළ යාම (**Violation of Contextual Integrity**).<br>• **Re-identification of Biomedical Data:** ජානමය දත්ත (DNA) සහ දුර්ලභ රෝග වාර්තා කිසිදාක 100% ක් නිර්නාමික (Anonymous) කළ නොහැක.<br>• **Erosion of Medical Trust (Chilling Effect in Clinics):** තම දත්ත පෞද්ගලික AI සමාගම්වලට යන බව දැනගත් විට රෝගීන් වෛද්‍යවරයාට තම සැබෑ රෝග ලක්ෂණ හෙළි කිරීමට බිය වේ. |
| **3** | **What potential benefits might society gain?** | • **Early & Accurate Diagnostics:** පිළිකා (Retinal/Breast cancer scans), Sepsis හෝ Acute Kidney Injury වැනි තත්ත්වයන් මිනිස් ඇසට පෙනීමට පෙර AI මගින් හඳුනා ගැනීම.<br>• **Personalised Medicine & Drug Discovery:** ජානමය රටා අනුව එක් එක් රෝගියාට ගැළපෙන ප්‍රතිකාර (Improved treatments) සොයා ගැනීම.<br>• **Public Health Insights:** වසංගත පැතිරීමේ රටා කල්තියා පුරෝකථනය කර ජීවිත දහස් ගණනක් බේරා ගැනීම. |
| **4** | **Utilitarian Perspective:** *Is it ethical to bypass individual consent if the outcomes (saving lives, advancing medicine) significantly benefit society?* | • **Utilitarian Argument:** ඔව් — මිලියන ගණනක් රෝගීන්ගෙන් තනි තනිව Consent ගැනීමට ගියහොත් කාලය ගතවන අතර Selection Bias ඇති වේ. පෞද්ගලිකත්වයට සිදුවන සුළු අවදානමකට වඩා පිළිකා කල්තියා හඳුනාගෙන දහස් ගණනකගේ ජීවිත බේරා ගැනීමෙන් ලැබෙන **Aggregate Health Utility** එක අතිවිශාල බැවින් Consent මගහැරීම සාධාරණීකරණය කළ හැකි බව තර්ක කෙරේ. |
| **5** | **Deontological Perspective:** *Do individuals have an absolute right to control their personal health data, even if it slows medical progress?* | • **Deontological Argument:** ඔව්! රෝගියෙකුගේ ශරීරය සහ සෞඛ්‍ය තොරතුරු පිළිබඳ **Informational Self-Determination** සහ **Autonomy** යනු උල්ලංඝනය කළ නොහැකි යුතුකමකි (Moral duty). අනාගත වෛද්‍ය දියුණුව වෙනුවෙන් වත්මන් රෝගීන්ගේ කැමැත්ත නොසලකා හැරීම ඔවුන්ව හුදු පර්යේෂණ මෙවලමක් (**Mere Means**) බවට පත් කරයි. |
| **6** | **Which ethical framework gives a more convincing resolution in this case?** | • **Balanced Resolution (Deontological Consent + PETs):** Mittelstadt & Floridi (2016) පෙන්වා දෙන පරිදි, වෛද්‍ය විශ්වාසය බිඳ වැටුණහොත් කිසිදු Utilitarian ප්‍රතිලාභයක් දිගුකාලීනව ලබාගත නොහැක. එබැවින් **Dynamic Consent** (රෝගියාට පාලනය ඇති) සහ **Federated Learning / Differential Privacy** (රෝහලෙන් පිටතට Raw patient data නොයවා AI පුහුණු කිරීම) භාවිතා කිරීමෙන් Deontological අයිතීන් ආරක්ෂා කරමින්ම Utilitarian ජීවිත බේරාගැනීමේ ඉලක්කය ජයගත හැකිය. |

---

### Case 3: Smart Home Devices & Always-On Voice Assistants (ස්මාර්ට් නිවාස උපාංග සහ හඬ සහායකයන්)
> **Academic Reference (`3.Privacy_Case_Studies.pdf` Page 3 & `3_privacy.pdf` Slide 15):**  
> Lau, J., Zimmerman, B., & Schaub, F. (2018). *Alexa, Are You Listening? Privacy Perceptions, Concerns and Privacy-seeking Behaviors with Smart Speakers*. Proceedings of the ACM on Human-Computer Interaction.

#### Guiding Questions 1–6 සඳහා සම්පූර්ණ විශ්ලේෂණාත්මක පිළිතුරු (`3.Privacy_Case_Studies.pdf` Page 3)

| # | Guiding Question (`3.Privacy_Case_Studies.pdf` Page 3) | Comprehensive Analytical Answer (විශ්ලේෂණාත්මක පිළිතුර) |
| :-: | :--- | :--- |
| **1** | **Who are the key stakeholders?** | • **Households (නිවැසියන්):** උපාංගය මිලදී ගත් පරිශීලකයා මෙන්ම කිසිදු කැමැත්තක් නොදුන් **ළමුන් (Children), පවුලේ සාමාජිකයන් සහ නිවසට පැමිණෙන අමුත්තන් (Bystanders / Guests)**.<br>• **Tech Companies (Amazon, Google, Apple):** හඬ දත්ත (Voice logs) එකතු කර NLP මාදිලි පුහුණු කරන සමාගම්.<br>• **Advertisers (දැන්වීම්කරුවන්):** නිවස තුළ සිදුවන සංවාද සහ ජීවන රටා ඇසුරින් භාණ්ඩ අලෙවි කිරීමට බලා සිටින පාර්ශව.<br>• **Law Enforcement (පොලීසිය):** අපරාධ පරීක්ෂණ සඳහා Smart speaker recordings වරෙන්තු මගින් ඉල්ලා සිටින ආයතන.<br>• **Regulators (නියාමකයන්):** FTC, ICO, Data Protection Authorities. |
| **2** | **How does the constant possibility of being recorded affect individuals' behaviour, autonomy, and sense of control in their own homes?** | • **Erosion of the Sanctity of the Private Home:** මිනිසෙකුට සමාජ වෙස්මුහුණු ගලවා නිදහසේ සිටිය හැකි අවසාන බලකොටුව වන්නේ තමන්ගේ නිවසයි (Private sanctuary). "Always-on" මයික්‍රෆෝනයක් නිසා නිවස තුළ පවා Self-censorship (තමන් කතා කරන දේ පාලනය කර ගැනීම) ඇති වේ.<br>• **Accidental Activations & Human Review:** Lau et al. (2018) පෙන්වා දුන් පරිදි Wake-word ("Alexa" / "Hey Google") වැරදියට හඳුනාගෙන පෞද්ගලික සංවාද පටිගත වීම සහ ඒවා සමාගමේ කොන්ත්‍රාත් සේවකයන් (Human transcribers) විසින් ඇසීම නිවැසියන්ගේ පාලනය (Sense of control) බිඳ දමයි. |
| **3** | **What potential benefits do users and society gain?** | • **Accessibility for Elderly & Disabled Users:** දෘශ්‍යාබාධිත හෝ චලන අපහසුතා ඇති පුද්ගලයන්ට සහ වැඩිහිටියන්ට කටහඬින් නිවසේ උපකරණ පාලනය කිරීමට සහ හදිසි උදව් ඉල්ලීමට ලැබෙන විශාල පහසුව.<br>• **Daily Convenience & Efficiency:** Hands-free timers, smart lighting/heating automation, සහ පුද්ගලාරෝපිත තොරතුරු සේවා. |
| **4** | **Utilitarian Perspective:** *Is it ethical to allow extensive data collection if it improves daily life and accessibility for most users?* | • **Utilitarian Evaluation:** ආබාධිත පුද්ගලයන්ට ලැබෙන Accessibility ප්‍රතිලාභය ඉහළ වුවත්, සාමාන්‍ය පරිශීලකයන් බහුතරයකට ලැබෙන්නේ ඉතා සුළු පහසුවකි (Minor convenience — උදා: සින්දුවක් දැමීම). ඒ වෙනුවෙන් මිලියන ගණනක් නිවෙස්වල රහස්‍යභාවය සහ ළමුන්ගේ/අමුත්තන්ගේ දත්ත වාණිජකරණය කිරීමෙන් සිදුවන හානිය (Disutility) එම සුළු පහසුවට වඩා බෙහෙවින් වැඩිය. |
| **5** | **Deontological Perspective:** *Does surveillance inside private homes inherently violate the right to privacy, regardless of benefits?* | • **Deontological Evaluation:** ඔව් — නිවසේ පෞද්ගලිකත්වය (Sanctity of the home) සහ Bystander Consent (නිවසට එන අමුත්තන් සහ ළමුන් කිසිවිටෙකත් පටිගත වීමට කැමැත්ත දී නැත) උල්ලංඝනය කිරීම සහජයෙන්ම වැරදි ක්‍රියාවකි. |
| **6** | **Which ethical framework better captures the dilemma?** | • **Deontology & Rights-Based Ethics (+ Privacy by Design):** නිවස යනු වාණිජ දත්ත කැණීම් භූමියක් නොවිය යුතු බව Deontology මගින් පැහැදිලිව පෙන්වා දෙයි. විසඳුම ලෙස **Hardware Mute Switches**, **On-Device Voice Processing** (Cloud එකට හඬ නොයැවීම), සහ **Auto-Deletion by Default** අනිවාර්ය කළ යුතුය. |

---

### Case 4: Cambridge Analytica (2018) — "Consent Theatre" & Psychographic Manipulation (`Week2&3` Slide 20)
2018 දී හෙළිදරව් වූ **Cambridge Analytica** සිදුවීම, `Week2&3` Slide 19 හි අප ඉගෙන ගත් *"Five Ways AI Eats Privacy"* (Collection $\rightarrow$ Inference $\rightarrow$ Identification $\rightarrow$ Profiling $\rightarrow$ Persuasion) යන පියවර 5 ම එකම සිදුවීමකින් ඔප්පු කළ ඓතිහාසික නිදසුනයි:

1. **The Harvester App (~270,000 Quiz Users):** පර්යේෂක Aleksandr Kogan විසින් *"This Is Your Digital Life"* නමැති Personality Quiz App එකක් නිර්මාණය කළේය. එයට සහභාගී වූයේ පරිශීලකයන් **270,000 ක්** පමණි.
2. **The Open Gate (Up to 87 Million Profiles Harvested):** එවකට Facebook හි Graph API එක හරහා, Quiz එක කළ පුද්ගලයන්ගේ පමණක් නොව, කිසිදු අනුමැතියක් නොදුන් ඔවුන්ගේ **සියලුම Facebook මිතුරන්ගේද (Friends' profiles)** දත්ත ඇද ගැනීමට ඉඩ ලබා දී තිබුණි. මේ හරහා **පුද්ගලයන් මිලියන 87 කගේ (Up to 87 million profiles)** දත්ත අත්පත් කරගෙන පාරිභෝගික දත්ත සමඟ මුසු කරන ලදී!
3. **The Pitch — "Psychographic" Voter Targeting:** Facebook Likes ඇසුරින් ඡන්දදායකයන්ගේ පෞරුෂත්ව ලක්ෂණ (OCEAN Big Five personality traits) අනුමාන කර, ඔවුන්ගේ මනස වෙනස් කළ හැකි දේශපාලන දැන්වීම් එවීම ඔවුන්ගේ ඉලක්කය විය (2016 US ජනාධිපතිවරණ ව්‍යාපාරය ඇතුළු ගනුදෙනුකරුවන්ට සේවා සැපයූ අතර 2018 දී සමාගම බිඳ වැටුණි).
4. **Regulatory Aftermath (දඩ මුදල් — Slide 20):**
   - **UK Information Commissioner's Office (ICO):** Facebook සමාගමට **£500,000** ක දඩයක් නියම කළේය (GDPR පැමිණීමට පෙර 1998 පනත යටතේ පැනවිය හැකිව තිබූ උපරිම දඩය!).
   - **US Federal Trade Commission (FTC):** Facebook (Meta) සමාගමට **ඇමරිකානු ඩොලර් බිලියන 5 ක ($5 Billion)** දැවැන්ත දඩයක් නියම කළේය.
5. **Core Lecture Lessons (Slide 20):**
   - **Consent Theatre (කැමැත්ත නමැති නාටකය):** මිලියන 87 ක ජනතාවගෙන් කිසිවෙකු සැබෑ තේරීමක් කළේ නැත (*Nobody truly chose*).
   - **Platforms as Gatekeepers:** විශාල වේදිකාවන් (Platforms) යනු අපේ දත්තවල දොරටුපාලකයන්ය — නමුත් එදා එම දොරටුව සම්පූර්ණයෙන්ම ඇර දමා තිබුණි (*And the gate was open*).

---

### Case 5: Your Face at the Checkout — Australian Retail Facial Recognition (2024–25) (`Week2&3` Slide 21)
පොලීසියට පමණක් නොව, සාමාන්‍ය සුපිරි වෙළඳසැල් සහ භාණ්ඩ අලෙවිසැල් තුළටද Facial Recognition නිහඬව ඇතුළු වී ඇති ආකාරය Slide 21 හි විස්තර කෙරේ:

1. **The Deployment:** ඕස්ට්‍රේලියාවේ ප්‍රධානතම වෙළඳසැල් ජාලයන් වන **Kmart**, **Bunnings** (Hardware stores), සහ **Woolworths** විසින් භාණ්ඩ සොරකම් කිරීම සහ කාර්ය මණ්ඩලයට සිදුවන හිංසනයන් වැළැක්වීම ("For loss prevention") යන හේතුව මත තම වෙළඳසැල්වල සහ Self-checkouts වල Facial Recognition කැමරා සවි කරන ලදී.
2. **Coerced Scanning:** භාණ්ඩ මිලදී ගැනීමට පැමිණෙන සෑම පාරිභෝගිකයෙකුගේම මුහුණු සලකුණු (**Shoppers' faceprints**) ස්කෑන් කෙරුණු අතර, තම මුහුණ ස්කෑන් වීම ප්‍රතික්ෂේප කර භාණ්ඩ මිලදී ගැනීමට ප්‍රායෝගික ක්‍රමයක් නොතිබුණි (*No realistic way to refuse and still shop*).
3. **2024–25 Privacy Commissioner Rulings (OAIC):** ඕස්ට්‍රේලියානු පෞද්ගලිකත්ව කොමසාරිස්වරයා (Office of the Australian Information Commissioner - OAIC) විසින් Bunnings සහ Kmart සමාගම් බරපතල ලෙස පෞද්ගලිකත්ව නීති කඩ කර ඇති බවට තීන්දු කළේය — වලංගු කැමැත්තක් නොමැති වීම (**No valid consent**), දොරටුව අසල ඉතා කුඩා නොපෙනෙන දැන්වීම් පමණක් තිබීම (**Poor notices**), සහ භාණ්ඩ සොරකම් වැළැක්වීම සඳහා ලක්ෂ ගණනක් අහිංසක පාරිභෝගිකයන්ගේ Biometric දත්ත රැස් කිරීම **Disproportionate (අසමානුපාතික)** වීම ඊට හේතු විය.
4. **Enforcement Lag:** නියාමන දඬුවම් පැමිණියේ මෙම ක්‍රියාවලිය ආරම්භ වී වසර ගණනාවකට පසුවය (*Enforcement lags deployment*). ලොව පුරා වෙළඳසැල්, ක්‍රීඩාංගණ (Stadiums) සහ පාසල්වලද මෙම රටාව නිහඬව ක්‍රියාත්මක වේ.
5. **Core Lecture Lesson (Slide 21):**
   > **"Lesson: consent is rarely free when the price of refusal is exclusion."**  
   > *(ප්‍රතික්ෂේප කිරීමේ මිල සමාජයෙන් හෝ මූලික සේවාවකින් කොන් වීම (Exclusion) නම්, එතැන ඇති 'කැමැත්ත' කිසිසේත්ම නිදහස් කැමැත්තක් නොවේ!)*

---

## 🛠️ Practical Task / Hands-On Exercise (ප්‍රායෝගික අභ්‍යාසය)

### Scenario / Goal
සෞඛ්‍ය අමාත්‍යාංශය විසින් රෝහල් 5 ක සිටින රෝගීන් අතරින් HIV හෝ මානසික ආතතිය වැනි සංවේදී තත්ත්වයන් ඇති රෝගීන්ගේ සංඛ්‍යාලේඛන ප්‍රසිද්ධ කිරීමට සහ අනාවැකි මාදිලියක් පුහුණු කිරීමට අදහස් කරයි (Case 2: AI in Healthcare). රෝගීන්ගේ පෞද්ගලිකත්වය ආරක්ෂා කිරීම සඳහා ඔබ **Laplace Differential Privacy Mechanism** එක සහ **Federated Learning Aggregation** එක Python මගින් ක්‍රියාත්මක කර පෙන්විය යුතුය.

### Step-by-Step Tasks
1. රෝගීන් 1,000 දෙනෙකුගෙන් සංවේදී රෝග තත්ත්වය ඇති සැබෑ රෝගීන් ගණන ($f(D) = 142$) ආරක්ෂා කිරීම සඳහා $\epsilon \in \{0.1, 0.5, 1.0, 5.0\}$ යන Privacy Budgets යටතේ **Laplace Noise** ($\text{Lap}(\Delta f / \epsilon)$, මෙහි Counting query සඳහා Global Sensitivity $\Delta f = 1$) එකතු කරන ශ්‍රිතයක් ලියන්න.
2. එක් රෝගියෙකු දත්ත ගබඩාවෙන් ඉවත් කළ විට ($D_2$, සැබෑ ගණන $= 141$) ප්‍රහාරකයෙකුට එම තනි රෝගියා හඳුනාගත නොහැකි බව පෙන්වන්න.
3. රෝහල් 3 ක Raw Patient Data පිටතට නොයවා, එක් එක් රෝහලේ Local Model Weights පමණක් එකතු කර **Federated Averaging (FedAvg)** ගණනය කරන්න.

### Starter Code & Reference Solution (Python)

```python
import numpy as np

np.random.seed(42)

# ==========================================================
# PART 1: Differential Privacy (Laplace Mechanism for Census/Health Counts)
# ==========================================================
def laplace_dp_count(true_count: int, epsilon: float, sensitivity: float = 1.0, trials: int = 1000):
    scale = sensitivity / epsilon
    noisy_counts = true_count + np.random.laplace(loc=0.0, scale=scale, size=trials)
    mean_est = np.mean(noisy_counts)
    mae = np.mean(np.abs(noisy_counts - true_count))
    return noisy_counts[0], mean_est, mae, scale

print("=== PART 1: DIFFERENTIAL PRIVACY (LAPLACE NOISE INJECTION) ===")
true_patients_D1 = 142  # Including Patient X
true_patients_D2 = 141  # Without Patient X (Neighboring database)

for eps in [0.1, 0.5, 1.0, 5.0]:
    sample_out, mean_out, mae_err, b_scale = laplace_dp_count(true_patients_D1, eps)
    print(f"Epsilon (ε) = {eps:<3} | Noise Scale (Δf/ε) = {b_scale:<5.2f} | "
          f"Single Released Count = {sample_out:6.1f} | Avg across 1000 runs = {mean_out:6.2f} | MAE = {mae_err:4.2f}")

# ==========================================================
# PART 2: Federated Learning (FedAvg Across 3 Hospitals — Raw Data Stays Local)
# ==========================================================
print("\n=== PART 2: FEDERATED LEARNING (FedAvg ACROSS 3 HOSPITALS) ===")
hospitals = [
    {"name": "Colombo National Hospital", "n_patients": 500, "local_weights": np.array([0.42, -0.18, 0.75])},
    {"name": "Kandy Teaching Hospital",   "n_patients": 300, "local_weights": np.array([0.38, -0.22, 0.70])},
    {"name": "Galle Karapitiya Hospital", "n_patients": 200, "local_weights": np.array([0.45, -0.15, 0.80])},
]

total_samples = sum(h["n_patients"] for h in hospitals)
global_weights = sum((h["n_patients"] / total_samples) * h["local_weights"] for h in hospitals)

for h in hospitals:
    print(f"• {h['name']:<27} (n={h['n_patients']}) sends ONLY weights: {h['local_weights']} [Raw EHRs stay in hospital!]")
print(f"\n-> Aggregated Global Model Weights (FedAvg): {np.round(global_weights, 4)}")
```

### Expected Output
```text
=== PART 1: DIFFERENTIAL PRIVACY (LAPLACE NOISE INJECTION) ===
Epsilon (ε) = 0.1 | Noise Scale (Δf/ε) = 10.00 | Single Released Count =  139.0 | Avg across 1000 runs = 142.10 | MAE = 9.81
Epsilon (ε) = 0.5 | Noise Scale (Δf/ε) = 2.00  | Single Released Count =  143.9 | Avg across 1000 runs = 142.06 | MAE = 1.98
Epsilon (ε) = 1.0 | Noise Scale (Δf/ε) = 1.00  | Single Released Count =  141.4 | Avg across 1000 runs = 142.00 | MAE = 1.00
Epsilon (ε) = 5.0 | Noise Scale (Δf/ε) = 0.20  | Single Released Count =  141.9 | Avg across 1000 runs = 142.00 | MAE = 0.20

=== PART 2: FEDERATED LEARNING (FedAvg ACROSS 3 HOSPITALS) ===
• Colombo National Hospital   (n=500) sends ONLY weights: [ 0.42 -0.18  0.75] [Raw EHRs stay in hospital!]
• Kandy Teaching Hospital     (n=300) sends ONLY weights: [ 0.38 -0.22  0.7 ] [Raw EHRs stay in hospital!]
• Galle Karapitiya Hospital   (n=200) sends ONLY weights: [ 0.45 -0.15  0.8 ] [Raw EHRs stay in hospital!]

-> Aggregated Global Model Weights (FedAvg): [ 0.414 -0.186  0.745]
```

---

## 📝 Summary & Exam Revision Cheat Sheet (විභාග පුනරීක්ෂණ සාරාංශය)

| Case / Topic | Key Facts, Citations & Jurisdictional Comparisons for the Exam |
| :--- | :--- |
| **Three Privacy Tensions** | **1. Privacy vs. Security** (11 votes — highest worry), **2. Privacy vs. Autonomy** (4 votes), **3. Privacy vs. Innovation** (0 votes). |
| **Privacy by Design (2009) & PETs** | • **7 Strategies:** *Minimise · Hide · Separate · Aggregate · Inform · Control · Demonstrate*.<br>• **Differential Privacy:** Calibrated noise ($\Delta f / \epsilon$) — statistics stay true, individuals vanish (2020 US Census).<br>• **Federated Learning:** Model travels to device; raw data never leaves device.<br>• **Limit:** Cannot stop a collector with legal power or profit-driven defaults. |
| **Case 1: Public & Police Facial Recognition** | • *Citation:* Garvie, Bedoya, & Frankle (2016) — *The Perpetual Line-Up*.<br>• *UK Evidence Pack:* Default setting misidentified Black people more often; **9.25M faces/year** scanned; no specific statute/warrant; uncharged custody photos kept on watchlists; *Bridges* ruling found DPIA defective.<br>• *3 Jurisdictions:* **EU** (Banned in public since Feb 2025 with narrow exceptions) vs. **UK** (No primary law; general powers & CCTV codes) vs. **Sri Lanka** (No FRT law; PDPA covers biometrics; AI Strategy not yet law). |
| **Case 2: Healthcare AI** | • *Citation:* Mittelstadt & Floridi (2016). Utilitarian life-saving diagnostics vs. Deontological patient consent/autonomy & insurance discrimination risk. |
| **Case 3: Smart Home Speakers** | • *Citation:* Lau, Zimmerman, & Schaub (2018) — *Alexa, Are You Listening?*. Accessibility/convenience vs. sanctity of the home & unconsented bystander/child recording. |
| **Case 4 & Case 5: Cambridge Analytica & Retail FRT** | • **Cambridge Analytica (2018):** 270k quiz users $\rightarrow$ **87M Facebook profiles** via friends API; UK ICO **£500k** fine, US FTC **$5bn** fine; "Consent Theatre".<br>• **Australian Retail Checkouts (2024–25):** Kmart, Bunnings, Woolworths scanned shoppers' faceprints for loss prevention; OAIC found serious privacy breaches; *"Consent is rarely free when the price of refusal is exclusion."* |
