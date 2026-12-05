# Lesson 1.2: Foundations of Ethics, Morals, Law & Normative Ethical Theories in AI

> **Module 01:** Foundations of AI Ethics & Normative Ethical Theories (`CI7522: Ethics and Regulation of Artificial Intelligence`)  
> **Source Lectures Covered:** `1_foundation_of_ethics_ai.pdf` (Pages 1–24) & `CI7522 - Module Introduction.pdf` (Weeks 3 & 4: Ethical Theory I & II)  
> **University Context:** Kingston University London / University of Ruhuna (`CI7522`)

---

> [!TIP]
> **📚 Prerequisite Dependency Guide (මූලික දාර්ශනික පදනම් පාඩම් මාලාව):**
> මෙම පාඩමේදී සාකච්ඡා වන **Normative Ethical Theories (සම්මත ආචාර ධර්ම න්‍යායන්)** පිළිබඳව බින්දුවේ සිට (Zero-to-Hero) ගැඹුරින්ම ඉගෙන ගැනීමට අපගේ **Dep_01** පාඩම් මාලාව අනිවාර්යයෙන්ම කියවන්න:
> - [01_Normative_Ethics_Consequentialism_and_Utilitarianism.md](../dependencies/Dep_01_Philosophical_Foundations_and_Normative_Ethics/01_Normative_Ethics_Consequentialism_and_Utilitarianism.md) — Bentham, Mill, Act vs. Rule Utilitarianism, සහ ML Loss Functions.
> - [02_Kantian_Deontology_and_Rights_Based_Ethics.md](../dependencies/Dep_01_Philosophical_Foundations_and_Normative_Ethics/02_Kantian_Deontology_and_Rights_Based_Ethics.md) — Immanuel Kant ගේ Categorical Imperative सूत्र (Formulas) සහ මානව අයිතිවාසිකම්.
> - [03_Virtue_Ethics_Rawlsian_Justice_and_Moral_Relativism.md](../dependencies/Dep_01_Philosophical_Foundations_and_Normative_Ethics/03_Virtue_Ethics_Rawlsian_Justice_and_Moral_Relativism.md) — Aristotle ගේ Virtue Ethics, John Rawls ගේ Veil of Ignorance, සහ Cultural Relativism.

---

## 1. What Is "Ethics"? — Word Cloud & Core Definitions (Slides 1–4)

`1_foundation_of_ethics_ai.pdf` දේශනය ආරම්භ වන්නේ විවිධ රටවලින් සහ සංස්කෘතීන්ගෙන් (Europe, Africa, Middle East, South Asia, Australia — Slide 2) පැමිණි සිසුන්ගෙන් *"What comes to mind when you think of the word 'ethics'?"* යන ප්‍රශ්නය ඇසීමෙනුයි.

### 1.1 The Ethics Word Cloud (Slide 3)
සිසුන්ගේ පිළිතුරුවලින් ගොඩනැගුණු Word Cloud එකේ ප්‍රධාන වචන දෙස බැලූ විට ආචාර ධර්ම පිළිබඳ මූලික පැතිකඩ පැහැදිලි වෙනවා:
- **Core Moral Concepts:** *Morality, responsibility, honesty, values, fairness, standards, rights, justice, truth, right vs. wrong, ethical values, morals, mores.*
- **Governance & Boundaries:** *Rules, legal, restrictions, wrongs, law, right use, constraints, data privacy, rules and regulations.*

### 1.2 Four Formal Definitions of Ethics (Slide 4)
ශාස්ත්‍රීය වශයෙන් **Ethics (ආචාර ධර්ම / ආචාර විද්‍යාව)** යන්න කරුණු 4ක් ඔස්සේ නිර්වචනය කෙරෙනවා:
1. **Moral Discipline:** *"The discipline concerned with what is morally good and bad and morally right and wrong."* — සදාචාරාත්මකව හොඳ සහ නරක කුමක්ද, හරි සහ වැරදි කුමක්ද යන්න පිළිබඳව හදාරන විෂය ක්ෂේත්‍රයයි.
2. **Governing Principles:** *"Moral principles that govern a person's behaviour or the conduct of an activity."* — පුද්ගලයෙකුගේ හැසිරීම හෝ යම් ක්‍රියාකාරකමක් (උදා: වෛද්‍ය වෘත්තිය, මෘදුකාංග ඉංජිනේරුකරණය) මෙහෙයවන සදාචාරාත්මක මූලධර්ම පද්ධතියයි.
3. **Normative Investigation:** *"The investigation of normative questions about what people ought to do or which behaviour is morally right."* — මිනිසුන් විසින් **"කළ යුත්තේ කුමක්ද" (what people ought to do)** හෝ කුමන හැසිරීම සදාචාරාත්මකව නිවැරදිද යන **Normative Questions (සම්මත/නියාමක ප්‍රශ්න)** පිළිබඳ විමර්ශනයයි.
4. **System of Accepted Beliefs:** *"A system of accepted beliefs that controls behaviour."* — හැසිරීම් පාලනය කරන පිළිගත් විශ්වාස පද්ධතියකි.

---

## 2. Ethics vs. Morals vs. Law (Slide 5)

එදිනෙදා කතාබහේදී බොහෝ දෙනෙක් **Ethics**, **Morals**, සහ **Law** යන වචන තුනම එකම තේරුමකින් භාවිතා කළත්, AI Ethics සහ නීති සම්පාදනයේදී මේ තුන අතර ඇති වෙනස හරියටම හඳුනා ගැනීම ඉතාම වැදගත්.

```mermaid
flowchart LR
    subgraph M["MORALS (සදාචාරය)"]
        M1["Personal or Cultural Values\n• Shaped by upbringing, religion, culture\n• Key Question: What I/we BELIEVE is right"]
    end
    subgraph E["ETHICS (ආචාර ධර්ම)"]
        E1["System of Moral Principles\n• Broad, philosophical & normative\n• Key Question: What we OUGHT to do"]
    end
    subgraph L["LAW (නීතිය)"]
        L1["State-Enforced Rules\n• Formal penalties & legal compliance\n• Key Question: What we MUST do"]
    end
    M -->|"Philosophical Reflection"| E
    E -->|"Codification & Enforcement"| L
```

### 2.1 Complete Comparison Table: Ethics, Morals, and Law (Slide 5)

| Dimension (මිනුම් දණ්ඩ) | Ethics (ආචාර ධර්ම) | Morals (පුද්ගල/සංස්කෘතික සදාචාරය) | Law (නීතිය) |
| :--- | :--- | :--- | :--- |
| **Definition (නිර්වචනය)** | A system of moral principles guiding what is right and wrong. (හරි සහ වැරදි කුමක්දැයි මග පෙන්වන සදාචාරාත්මක මූලධර්ම පද්ධතියකි.) | Personal or cultural values about right and wrong. (හරි සහ වැරදි පිළිබඳ පුද්ගලික හෝ සංස්කෘතික වටිනාකම් වේ.) | Rules enforced by a governing authority. (පාලන අධිකාරියක් / රජයක් විසින් බලාත්මක කරන නීතිරීති වේ.) |
| **Nature (ස්වභාවය)** | Broad, philosophical, and normative. (පුළුල්, දාර්ශනික සහ සම්මතයන් තීරණය කරන ස්වභාවයකින් යුක්තයි.) | Individual or community-based; shaped by upbringing, religion, culture. (පුද්ගලයා හෝ ප්‍රජාව මත පදනම් වේ; හැදී වැඩුණු පරිසරය, ආගම සහ සංස්කෘතිය මගින් හැඩගැසේ.) | Legal compliance; breaking it has formal consequences. (නීතිමය අනුකූලතාවය මත පදනම් වේ; කඩ කළහොත් දඩ හෝ සිර දඬුවම් වැනි නිල ප්‍රතිවිපාක ඇත.) |
| **Example (උදාහරණය)** | *"Is it ethical to use AI for surveillance?"* (මහජනතාව නිරීක්ෂණය කිරීමට AI භාවිතා කිරීම ආචාර ධර්මීයව සුදුසුද?) | *"I believe honesty is important, so I won't lie."* (අවංකකම වැදගත් යැයි මම විශ්වාස කරන නිසා මම බොරු නොකියමි.) | *"GDPR requires consent before using personal data."* (පුද්ගලික දත්ත භාවිතා කිරීමට පෙර GDPR නීතිය යටතේ කැමැත්ත ලබාගත යුතුමය.) |
| **Key Question (මූලික ප්‍රශ්නය)** | **What we ought to do** *(ideal standards)* — අප විසින් කළ යුත්තේ කුමක්ද? | **What I/we believe is right** — හරි යැයි මම/අපි විශ්වාස කරන්නේ කුමක්ද? | **What we must do** *(enforced by the state)* — රජයේ අණ පරිදි අප අනිවාර්යයෙන්ම කළ යුත්තේ කුමක්ද? |

> [!NOTE]
> **Can something be Legal but Unethical? (යමක් නීත්‍යානුකූල වුවත් ආචාර ධර්ම විරෝධී විය හැකිද?)**  
> ඔව්! උදාහරණයක් ලෙස, යම් රටක තවමත් Data Protection නීතියක් සම්මත වී නොමැති නම්, ජනතාවගේ දත්ත ඔවුන්ට නොදන්වා එකතු කිරීම **නීතිවිරෝධී නොවිය හැක (Not Illegal)**, නමුත් එය **ආචාර ධර්ම විරෝධී වේ (Unethical)**. තාක්ෂණය නීතියට වඩා වේගයෙන් දියුණු වන නිසා, නීතිය හැදෙන තුරු හිඩැස පුරවන්නේ **Ethics (ආචාර ධර්ම)** මගිනුයි!

---

## 3. Defining the Ethics of AI: "Ethics Asks What. Ethics of AI Asks How and Who." (Slides 6–8)

### 3.1 Student Definitions of AI Ethics (Slides 6–7)
පන්ති කාමරයේදී සිසුන් විසින් **"Ethics of AI"** නිර්වචනය කළ ආකාරයෙන් ප්‍රධාන තේමාවන් කිහිපයක් ඉස්මතු වුණා:
- **Governance & Limits:** *"A system of morals focussed on the development and use of AI"*, *"The principles that govern the use and limits of AI"*, *"The rights and wrongs of the usage and development of AI"*.
- **Core Pillars (FAT):** *"Fairness, accountability, transparency"*, *"Fairness without bias / Transparency and Explainability"*.
- **Corporate & Data Responsibility:** *"How huge companies should have principles on how they scrape data and use it"*, *"Everything that is used by the system from third party sources must be mentioned"*.
- **Personal & Professional Practice:** *"Prioritising the right decisions for the right reasons"*, *"Using and creating AI in a fair, safe, and responsible way"*, *"A set of principles that make you accountable and responsible for the actions and decisions you make while using AI in your everyday work environment"*.

### 3.2 General Ethics vs. Ethics of AI Comparison (Slide 8)

සාමාන්‍ය දර්ශනවාදී ආචාර ධර්ම (**General Ethics**) සහ කෘත්‍රිම බුද්ධි ආචාර ධර්ම (**Ethics of AI**) අතර ඇති ප්‍රධානතම වෙනස Slide 8 හි ඉතාම ලස්සනට සාරාංශ කර තිබෙනවා:

> **"Ethics asks WHAT. Ethics of AI asks HOW and WHO."**

| General Ethics: *What is right or wrong?* (සාමාන්‍ය ආචාර ධර්ම අසන ප්‍රශ්න) | Ethics of AI: *How should AI be designed and used? Who is responsible for its impact?* (AI ආචාර ධර්ම අසන ප්‍රශ්න) |
| :--- | :--- |
| • What should people do? (මිනිසුන් කළ යුත්තේ කුමක්ද?) | • **Who** is accountable when AI fails? (AI එකක් වැරදුණු විට වගකිව යුත්තේ කවුද?) |
| • What is a good life? (යහපත් ජීවිතයක් යනු කුමක්ද?) | • **How** to prevent harm and bias? (හානිය සහ පක්ෂග්‍රාහීත්වය වළක්වන්නේ කෙසේද?) |
| • What duties and rights exist? (පවතින යුතුකම් සහ අයිතිවාසිකම් මොනවාද?) | • **How** to ensure transparency and accountability? (විනිවිදභාවය සහ වගවීම තහවුරු කරන්නේ කෙසේද?) |
| • What is justice? (යුක්තිය යනු කුමක්ද?) | • **Who** audits AI systems? (AI පද්ධති විගණනය කරන්නේ කවුද?) |
| • What is fairness? (සාධාරණත්වය යනු කුමක්ද?) | • **How** to make algorithms fair? (ඇල්ගොරිතම සාධාරණ කරන්නේ කෙසේද?) |

---

## 4. Deep Dive: The Five Normative Ethical Theories Applied to AI (Slides 9–15)

AI පද්ධතියක් ගන්නා තීරණයක් හරිද වැරදිද කියලා අපි විනිශ්චය කරන්නේ කොහොමද? ඒ සඳහා දර්ශනවාදයේ පවතින ප්‍රධාන **Normative Ethical Theories (සම්මත ආචාර ධර්ම න්‍යායන්) 5ක්** අපි භාවිතා කරනවා.

![CI7522 Foundations of AI Ethics: Ethics vs Morals vs Law, 5 Normative Theories & The Trolley Dilemma](images/lesson_1_2_ethical_theories_and_trolley_dilemma.png)

```mermaid
flowchart TD
    ET["Ethical Theories in AI\n(සම්මත ආචාර ධර්ම න්‍යායන් 5)"]
    ET --> T1["1. Utilitarianism\n(උපයෝගිතාවාදය)\nFocus: Outcomes / Greatest Good"]
    ET --> T2["2. Deontology\n(යුතුකම්වාදය / කාන්ටියානු ආචාර ධර්ම)\nFocus: Moral Rules & Duties"]
    ET --> T3["3. Virtue Ethics\n(ගුණධර්ම ආචාර ධර්ම)\nFocus: Moral Character & Virtues"]
    ET --> T4["4. Rights-Based Ethics\n(අයිතිවාසිකම් පදනම් කරගත් ආචාර ධර්ම)\nFocus: Fundamental Individual Rights"]
    ET --> T5["5. Justice / Fairness\n(සාධාරණත්වය සහ යුක්තිය)\nFocus: Equitable Distribution & Non-Discrimination"]
```

දැන් අපි මේ න්‍යායන් 5 එකින් එක Slide අන්තර්ගතය සහ Syllabus Gap-Analysis (Weeks 3 & 4) දාර්ශනික ගැඹුර සමඟ විමසා බලමු:

---

### 4.1 Theory 1: Utilitarianism (උපයෝගිතාවාදය) & Consequentialism (ප්‍රතිඵලවාදය) — Slide 10

- **Core Philosophical Principle:**  
  **Utilitarianism (උපයෝගිතාවාදය)** යනු **Consequentialism (ප්‍රතිඵලවාදය)** හි ප්‍රධානතම ශාඛාවයි. මෙහි මූලික අදහස වන්නේ ඕනෑම ක්‍රියාවක හොඳ හෝ නරක භාවය තීරණය වන්නේ එම ක්‍රියාවෙන් ලැබෙන **අවසාන ප්‍රතිඵලය (Outcomes / Consequences)** මත බවයි (*"The morality of an action depends on its outcomes"*).
- **The Greatest Happiness Principle (Jeremy Bentham & John Stuart Mill):**  
  වැඩිම පිරිසකට උපරිම සතුටක්/යහපතක් ලබා දෙන හෝ සමස්ත හානිය අවම කරන ක්‍රියාව සදාචාරාත්මකව නිවැරදි ක්‍රියාවයි (*"Maximise overall happiness or minimise harm for the greatest number"*).
- **Gap-Analysis Expansion (Week 3 — Act vs. Rule Utilitarianism & ML Loss Functions):**
  - **Act Utilitarianism (ක්‍රියා උපයෝගිතාවාදය):** එක් එක් තනි ක්‍රියාව ගෙන එයින් වැඩිම පිරිසකට යහපතක් සිදුවේදැයි බලයි.
  - **Rule Utilitarianism (නීති උපයෝගිතාවාදය):** දිගුකාලීනව වැඩිම යහපතක් උදා කරන පොදු නීතියක් අනුගමනය කරයි.
  - **Why Machine Learning Is Naturally Utilitarian:** සෑම Machine Learning මොඩලයක්ම පුහුණු වන්නේ සමස්ත දත්ත කුලකයේ සාමාන්‍ය දෝෂය අවම කිරීමටයි:
    $$\min_{\theta} \frac{1}{N} \sum_{i=1}^{N} \mathcal{L}(f_\theta(x_i), y_i)$$
    එනම් ML ඇල්ගොරිතමයක් ස්වභාවයෙන්ම ක්‍රියා කරන්නේ **Utilitarian Optimiser** එකක් ලෙසයි! එහි ප්‍රධාන දුර්වලතාවය (**Tyranny of the Majority**) වන්නේ බහුතරයේ (95%) නිරවද්‍යතාවය වැඩි කිරීම වෙනුවෙන් සුළුතර කණ්ඩායමකට (5%) සිදුවන දරුණු අසාධාරණයන් එය නොසලකා හැරීමයි.
- **Slide AI Example (Healthcare Optimisation):**  
  *"Deploying AI in healthcare to optimise patient outcomes even if some treatments are deprioritised."* — රෝහලක සමස්ත රෝගීන්ගෙන් වැඩිම පිරිසකගේ ජීවිත බේරා ගැනීම සඳහා AI පද්ධතියක් යොදා ගැනීම (එහිදී ඉතා දුර්ලභ හෝ මිල අධික ප්‍රතිකාර අවශ්‍ය සුළු පිරිසකට ප්‍රමුඛතාවය අහිමි වුවද, සමස්ත යහපත වැඩි නිසා Utilitarianism මගින් එය සාධාරණීකරණය කරයි).

---

### 4.2 Theory 2: Deontology (යුතුකම්වාදය / කාන්ටියානු ආචාර ධර්ම) — Slide 11

- **Core Philosophical Principle:**  
  **Deontology (යුතුකම්වාදය)** (ග්‍රීක භාෂාවෙන් *Deon* = Duty/යුතුකම) පවසන්නේ ක්‍රියාවක ප්‍රතිඵලය කුමක් වුවත්, එම ක්‍රියාව ස්ථාපිත සදාචාරාත්මක නීති හෝ යුතුකම් (**Moral Rules or Duties**) වලට අනුකූලද නැද්ද යන්න මත පමණක් එහි හරි/වැරදි බව තීරණය වන බවයි (*"Actions are morally right or wrong based on whether they follow established moral rules or duties, regardless of the outcome"*).
- **Gap-Analysis Expansion (Week 3 — Immanuel Kant's Categorical Imperative):**  
  ජර්මානු දාර්ශනික **Immanuel Kant (1724–1804)** විසින් ඉදිරිපත් කළ **Categorical Imperative (කොන්දේසි විරහිත සදාචාර නියෝගය)** හි ප්‍රධාන සූත්‍ර 2ක් AI Ethics සඳහා සෘජුවම යොදා ගැනේ:
  1. **Formula of Universal Law (විශ්වීය නීතියේ සූත්‍රය):** ඔබ කරන ක්‍රියාවේ මූලධර්මය ලෝකයේ සෑම කෙනෙකුම අනුගමනය කළ යුතු විශ්වීය නීතියක් (Universal Law) බවට පත් කළ හැකි නම් පමණක් එය කරන්න. (උදා: Deepfake මගින් බොරු කීම විශ්වීය නීතියක් කළහොත් සමාජයේ විශ්වාසය යන්නම විනාශ වී යන බැවින් බොරු කීම සැමවිටම වැරදිය).
  2. **Formula of Humanity (මනුෂ්‍යත්වයේ සූත්‍රය):** කිසිවිටෙකත් මනුෂ්‍යයෙකුව හුදෙක් ඔබේ අරමුණක් ඉටු කරගැනීමේ මෙවලමක් (**mere means to an end**) ලෙස පමණක් භාවිතා නොකරන්න; සෑම මනුෂ්‍යයෙකුටම තමන් තුළම වටිනාකමක් ඇති අවසානයක් (**an end in themselves**) ලෙස ගරු කරන්න. (මිනිසුන්ගේ කැමැත්තෙන් තොරව ඔවුන්ගේ දත්ත හුදෙක් AI පුහුණු කිරීමේ අමුද්‍රව්‍ය ලෙස scrape කිරීම Kantian Deontology අනුව මිනිස් ගරුත්වය කෙලෙසීමකි!).
- **Slide AI Examples:**
  - **Content Moderation (Slide 11):** *"AI for content moderation enforces a strict rule: 'Never allow hate speech', regardless of freedom of expression."* — ප්‍රතිඵලය කුමක් වුවත් "කිසිවිටෙකත් වෛරී ප්‍රකාශවලට ඉඩ නොදෙන්න" යන දැඩි නීතිය ක්‍රියාත්මක කිරීම.
  - **Privacy Compliance (Slide 15):** *"Respects privacy laws even if data sharing could improve performance."* — දත්ත බෙදා ගැනීමෙන් AI මොඩලයේ නිරවද්‍යතාවය වැඩි කරගත හැකි වුවත්, පෞද්ගලිකත්ව නීති කඩ නොකිරීමේ යුතුකම රැකීම.

---

### 4.3 Theory 3: Virtue Ethics (ගුණධර්ම ආචාර ධර්ම) — Slide 12

- **Core Philosophical Principle:**  
  පුරාණ ග්‍රීක දාර්ශනික **Aristotle (ඇරිස්ටෝටල්)** විසින් හඳුන්වා දුන් **Virtue Ethics (ගුණධර්ම ආචාර ධර්ම)** අවධානය යොමු කරන්නේ ක්‍රියාවේ ප්‍රතිඵලය (Utilitarianism) හෝ දැඩි නීති (Deontology) වෙත නොව, තීරණය ගන්නා පුද්ගලයාගේ **සදාචාරාත්මක චරිත ස්වභාවය සහ ගුණධර්ම (Moral Character Traits / Virtues)** වෙතයි.
- **Key Virtues:** අවංකකම (**Honesty**), සාධාරණත්වය (**Fairness**), ධෛර්යය (**Courage**), සහ ප්‍රායෝගික ප්‍රඥාව (**Wisdom / Phronesis**). *"A good person will naturally make good decisions because of their virtuous character."*
- **Slide AI Example:**  
  *"Designing AI systems with transparency and fairness because these reflect virtuous behavior."* — නීතියෙන් දඬුවම් ලැබේ යැයි බියට නොව, AI නිර්මාණකරුවාගේ සහ ආයතනයේ යහපත් වෘත්තීය චරිත ලක්ෂණයක් ලෙස විනිවිදභාවයෙන් සහ සාධාරණත්වයෙන් යුත් AI පද්ධති නිර්මාණය කිරීම.

---

### 4.4 Theory 4: Rights-Based Ethics (අයිතිවාසිකම් පදනම් කරගත් ආචාර ධර්ම) — Slide 13

- **Core Philosophical Principle:**  
  සෑම පුද්ගලයෙකුටම උපතින්ම හිමිවන උල්ලංඝනය කළ නොහැකි මූලික අයිතිවාසිකම් (**Fundamental Individual Rights**) — එනම් පෞද්ගලිකත්වය (**Privacy**), නිදහස (**Freedom**), සහ ස්වාධීන තීරණ ගැනීමේ අයිතිය (**Autonomy**) — ආරක්ෂා කිරීම මෙහි පදනමයි (*"Actions are morally right if they respect the fundamental rights of individuals"*).
- **Slide AI Examples:**
  - **Facial Recognition Consent (Slide 13):** *"A facial recognition system should not be deployed without explicit consent."* — පුරවැසියන්ගේ පැහැදිලි කැමැත්තකින් තොරව Facial Recognition පද්ධතියක් ක්‍රියාත්මක නොකළ යුතුය.
  - **Efficiency vs. Rights (Slide 15):** *"No violation of user privacy, even if it improves efficiency."* — පද්ධතියේ කාර්යක්ෂමතාව කොතරම් වැඩි වුවත් පරිශීලකයාගේ පෞද්ගලිකත්ව අයිතිය උල්ලංඝනය නොකළ යුතුය.

---

### 4.5 Theory 5: Justice and Fairness (සාධාරණත්වය සහ යුක්තිය) — Slide 14

- **Core Philosophical Principle:**  
  සමාජයේ සෑම පුද්ගලයෙකුටම කිසිදු වෙනස්කමකින් හෝ පක්ෂග්‍රාහීත්වයකින් තොරව (**without discrimination or favouritism**) සාධාරණව සැලකිය යුතු අතර, සමාජයේ ප්‍රතිලාභ සහ බර (**Benefits and Burdens**) සාධාරණව බෙදී යා යුතුය (*"Decisions should not disadvantage certain groups unjustly, and resources should be allocated fairly"*).
- **Gap-Analysis Expansion (Week 4 — John Rawls' Justice as Fairness & Cultural Relativism):**
  1. **John Rawls' Veil of Ignorance (නොදැනුවත්කමේ කඩතුරාව):** සමාජයක හෝ AI පද්ධතියක නීති නිර්මාණය කරන විට, ඔබ සමාජයේ කුමන තරාතිරමක (ධනවත්/දුප්පත්, බහුතර/සුළුතර, පිරිමි/කාන්තා, නිරෝගී/ආබාධිත) උපත ලබයිදැයි ඔබ නොදන්නා බව උපකල්පනය කර (**Original Position behind a Veil of Ignorance**) නීති සම්පාදනය කළ යුතුය.
  2. **The Difference (Maximin) Principle:** සමාජ හෝ ආර්ථික අසමානතාවයකට ඉඩ දිය හැක්කේ එමගින් සමාජයේ **වඩාත්ම අවාසිදායක තත්ත්වයේ සිටින පිරිසට (the least advantaged members of society)** උපරිම ප්‍රතිලාභයක් ලැබෙන්නේ නම් පමණි! (උදා: Ofqual 2020 ඇල්ගොරිතමය කළේ මීට හාත්පසින්ම විරුද්ධ දෙයයි — එය දුප්පත්ම පාසල්වල සිසුන්ට වැඩිම හානිය සිදු කළේය).
  3. **Cultural & Ethical Relativism (සංස්කෘතික සාපේක්ෂතාවාදය — LO2):** "සාධාරණත්වය" සහ "ආචාර ධර්ම" පිළිබඳ නිර්වචනයන් රටින් රටට වෙනස් වේ. උදාහරණයක් ලෙස බටහිර රටවල් (US/EU) පුද්ගල නිදහසට (**Individualism & Privacy**) ප්‍රමුඛතාවය දෙන අතර, නැගෙනහිර ආසියාතික හෝ සාමූහික සමාජයන් (**Collectivist / Communitarian Societies**) සමාජ සංහිඳියාව, මහජන ආරක්ෂාව සහ පොදු යහපතට වැඩි බරක් තබයි.
- **Slide AI Example (Credit Scoring):**  
  *"Designing algorithms that do not replicate historical discrimination in credit scoring."* — බැංකු ණය ලකුණු ලබා දීමේදී ඓතිහාසිකව සුළුතර ජන කොටස්වලට සිදුවූ වෙනස්කම් නැවත ප්‍රතිනිර්මාණය නොවන ලෙස ඇල්ගොරිතම නිර්මාණය කිරීම.

---

### 4.6 Master Comparison Table of Ethical Theories (Slide 15)

Slide 15 හි දැක්වෙන මෙම සංසන්දනාත්මක වගුව විභාගයට සහ පැවරුම්වලට අතිශයින්ම වැදගත් වේ:

| Ethical Theory (ආචාර ධර්ම න්‍යාය) | Core Principle (මූලික මූලධර්මය) | AI Application Example (AI උදාහරණය) |
| :--- | :--- | :--- |
| **1. Utilitarianism (උපයෝගිතාවාදය)** | Maximize overall happiness or minimize harm for the greatest number. (වැඩිම පිරිසකට උපරිම යහපත ලබා දීම හෝ හානිය අවම කිරීම.) | Optimise patient outcomes even if some treatments are deprioritised. (ඇතැම් ප්‍රතිකාරවලට ප්‍රමුඛතාවය අඩු වුවද සමස්ත රෝගීන්ගේ ප්‍රතිඵල ප්‍රශස්ත කිරීම.) |
| **2. Deontology (යුතුකම්වාදය)** | Follow moral rules or duties regardless of outcomes. (ප්‍රතිඵලය කුමක් වුවත් සදාචාරාත්මක නීති සහ යුතුකම් පිළිපැදීම.) | Respects privacy laws even if data sharing could improve performance. (දත්ත බෙදා ගැනීමෙන් කාර්යසාධනය වැඩි වුවද පෞද්ගලිකත්ව නීතිවලට ගරු කිරීම.) |
| **3. Virtue Ethics (ගුණධර්ම ආචාර ධර්ම)** | Focus on the moral character and virtues of the decision-maker. (තීරණය ගන්නාගේ සදාචාරාත්මක චරිතය සහ ගුණධර්ම මත පදනම් වීම.) | Transparency and fairness reflect virtuous behaviour. (විනිවිදභාවය සහ සාධාරණත්වය මගින් යහපත් වෘත්තීය චරිතය පිළිබිඹු කිරීම.) |
| **4. Rights-Based Ethics (අයිතිවාසිකම් පදනම් කරගත් ආචාර ධර්ම)** | Protect individual rights such as privacy, freedom, and autonomy. (පෞද්ගලිකත්වය, නිදහස සහ ස්වාධීනත්වය වැනි පුද්ගල අයිතීන් සුරැකීම.) | No violation of user privacy, even if it improves efficiency. (කාර්යක්ෂමතාව වැඩි වුවද පරිශීලක පෞද්ගලිකත්වය කිසිවිටෙක උල්ලංඝනය නොකිරීම.) |
| **5. Justice / Fairness (සාධාරණත්වය සහ යුක්තිය)** | Ensure equitable distribution of benefits and burdens. (ප්‍රතිලාභ සහ බර සාධාරණව බෙදී යාම තහවුරු කිරීම.) | Avoiding bias and ensuring fair treatment across demographics. (පක්ෂග්‍රාහීත්වයෙන් වැළකී සියලු ජන කොටස්වලට සාධාරණව සැලකීම.) |

---

## 5. From the Original Trolley Problem to the Autonomous Car Dilemma (Slides 16–21)

### 5.1 The Original Trolley Problem & Classroom Poll (Slides 16–17)
1967 දී දාර්ශනික **Philippa Foot** විසින් හඳුන්වා දුන් සුප්‍රසිද්ධ **Trolley Problem** චින්තන පරීක්ෂණය (Thought Experiment) සලකා බලමු:
- **Scenario:** තිරිංග කැඩුණු දුම්රියක් (runaway trolley) රේල් පීල්ලේ ගැටගසා සිටින පුද්ගලයින් 5 දෙනෙකු දෙසට වේගයෙන් ඇදී යයි. ඔබ සිටින්නේ දුම්රිය වෙනත් පීල්ලකට හැරවිය හැකි ලීවරයක් (**Lever**) අසලයි. නමුත් එම අතුරු පීල්ලේ ද තවත් එක් පුද්ගලයෙකු ගැටගසා සිටියි.
- **Your Two Choices:**
  1. **Do nothing (කිසිවක් නොකර සිටීම):** දුම්රිය ගොස් පුද්ගලයින් 5 දෙනා මරා දමයි.
  2. **Pull the lever (ලීවරය ඇදීම):** දුම්රිය අතුරු පීල්ලට හැරවී 5 දෙනා බේරෙන අතර, එහි සිටින එක් පුද්ගලයා මිය යයි.
- **CI7522 Lecture Poll Result (Slide 17):**
  - **Pull the lever:** **16 votes (76.2%)** — බහුතරය **Utilitarian** තර්කනය (5 > 1) අනුගමනය කළහ.
  - **Do nothing:** **5 votes (23.8%)** — සුළුතරය **Deontological** තර්කනය (මගේ අතින් ලීවරය ඇද නිර්දෝෂී මිනිසෙකු ඝාතනය කිරීමේ ක්‍රියාවට මම සෘජුවම දායක නොවෙමි — *Doctrine of Doing vs. Allowing*) අනුගමනය කළහ.

---

### 5.2 The Autonomous Car Dilemma (Slides 19–21)
දැන් මෙම දාර්ශනික ගැටලුව නූතන AI ඉංජිනේරු ගැටලුවක් බවට පත් කරමු:
- **Scenario (Slide 19):** ස්වයංක්‍රීයව ධාවනය වන මෝටර් රථයක් (**Autonomous Car**) එක් මගියෙකු (**1 Passenger**) රැගෙන ධාවනය වෙමින් පවතී. හදිසියේම පාර ඉදිරියට පදිකයින් 5 දෙනෙකු (**5 Pedestrians**) පැමිණේ. තිරිංග ගැසීමට කාලයක් නොමැති අතර මෝටර් රථයේ AI ඇල්ගොරිතමයට විකල්ප 2ක් ඇත:
  1. **Option 1 — Stay on course:** දිගටම ඉදිරියට ගොස් පදිකයින් 5 දෙනා හප්පා මරා දැමීම (මගියා බේරේ).
  2. **Option 2 — Swerve into a wall:** රථය තාප්පයක හප්පා පදිකයින් 5 දෙනා බේරා ගැනීම (රථය තුළ සිටින මගියා මිය යයි).

```mermaid
flowchart TD
    Crash["Imminent Collision Ahead:\n1 Passenger Inside vs. 5 Pedestrians on Road"]
    Crash --> Opt1["Option 1: Stay on Course\n(Kills 5 Pedestrians, Saves 1 Passenger)"]
    Crash --> Opt2["Option 2: Swerve into Wall\n(Sacrifices 1 Passenger, Saves 5 Pedestrians)"]
    Opt2 --- U["Utilitarianism:\nMinimise total harm (1 death < 5 deaths)"]
    Opt1 --- D["Deontology:\nDo not intentionally kill passenger (Duty to protect occupant)"]
    Crash --- R["Rights-Based: Whose right to life takes priority?\nVirtue Ethics: What would a virtuous designer do?\nJustice/Fairness: Is it fair to prioritise one group over another?"]
```

### 5.3 Evaluating the Autonomous Car Through All 5 Ethical Theories (Slide 20)

ඔබ මෙම AI ඇල්ගොරිතමය නිර්මාණය කරන මෘදුකාංග ඉංජිනේරුවා නම්, එක් එක් ආචාර ධර්ම න්‍යාය ඔබට ලබා දෙන මග පෙන්වීම කුමක්ද?

| Ethical Theory | Guidance for the Autonomous Car Algorithm (Slide 20) | Engineering & Legal Conflict (ප්‍රායෝගික ගැටලුව) |
| :--- | :--- | :--- |
| **1. Utilitarianism** | **Minimise total harm:** 5 දෙනෙකු මිය යාමට වඩා 1 අයෙකු මිය යාමෙන් සමස්ත ජීවිත හානිය අවම වන බැවින් රථය තාප්පයේ හප්පා මගියාව බිලි දිය යුතුය. | **The Social Dilemma of AVs:** තමන්ව මරා දැමීමට කේතනය කර ඇති (programmed to sacrifice the owner) මෝටර් රථයක් කිසිදු පාරිභෝගිකයෙකු මිලදී ගන්නේ නැත! |
| **2. Deontology** | **Do not intentionally kill the passenger:** නිෂ්පාදකයාට තම රථය තුළ සිටින මගියා ආරක්ෂා කිරීමේ සදාචාරාත්මක යුතුකමක් (duty to protect occupants) ඇති අතර, 5 දෙනෙකු බේරා ගැනීමට මගියාව හිතාමතාම තාප්පයක හප්පා ඝාතනය කිරීම (using the passenger as a mere means) සපුරා තහනම්ය. | එසේ කළහොත් පාරේ යන අහිංසක පදිකයින් 5 දෙනෙකුට ජීවිත අහිමි වේ. |
| **3. Rights-Based Ethics** | **Whose rights take priority?** මගියාගේ ජීවත්වීමේ අයිතියද නැතහොත් පදිකයින්ගේ ජීවත්වීමේ අයිතියද ප්‍රමුඛ වන්නේ? (පදිකයින් මාර්ග නීති කඩ කරමින් පාරට පැන්නේද යන්න මෙහිදී බලපායි). | ජීවත්වීමේ අයිතිය (Right to Life) සංඛ්‍යාත්මකව කිරා මැන බැලිය නොහැක. |
| **4. Virtue Ethics** | **What would a virtuous designer do?** ප්‍රායෝගික ප්‍රඥාව (*phronesis*), ආරක්ෂාව සහ අවංකකම ඇති නිර්මාණකරුවෙකු මෙවැනි තත්ත්වයක් උදාවීමට පෙරම වේග සීමා සහ Lidar/Radar පූර්ව අනතුරු ඇඟවීම් මගින් අනතුර වළක්වා ගැනීමට උපරිම උත්සාහ කරයි. | අනතුර වළක්වා ගත නොහැකි තත්පර භාගයකදී (inevitable crash) Virtue Ethics මගින් නිශ්චිත if-else නීතියක් ලබා නොදේ. |
| **5. Justice / Fairness** | **Is it fair to prioritise one group over another?** මගියාගේ හෝ පදිකයින්ගේ වයස, සමාජ තත්ත්වය, හෝ ස්ත්‍රී-පුරුෂ භාවය මත ජීවිතවල වටිනාකම තීරණය කිරීම සාධාරණද? | ජර්මනියේ 2017 AV Ethics Commission නීතියට අනුව වයස හෝ පුද්ගල ලක්ෂණ මත ජීවිත වර්ගීකරණය කිරීම නීතියෙන් තහනම් කර ඇත. |

### 5.4 Design Questions: Hard-Coded Rules vs. Human Override (Slide 21)
මිනිස් රියදුරෙකු හදිසි අනතුරකට මුහුණ දෙන විට ගන්නා තීරණය තත්පර භාගයක ක්ෂණික ප්‍රතික්‍රියාවකි (**Split-second human reflex / instinct**). නමුත් AI ඇල්ගොරිතමයක එම තීරණය ගන්නේ අනතුරට මාස ගණනකට පෙර වායුසමීකරණය කළ කාර්යාලයක සිටින මෘදුකාංග ඉංජිනේරුවන් විසිනි (**Pre-meditated engineering policy**)!
- **Hard-Coded Rules vs. Human Override:** තත්පර 0.2ක හදිසි අවස්ථාවකදී මිනිස් රියදුරාට පාලනය ලබා දීම (**Human Override**) ප්‍රායෝගික නොවේ (මිනිස් ප්‍රතිචාර කාලය ~තත්පර 1.5ක් වන නිසා). එබැවින් ආරක්ෂිත වේග සීමා, උපරිම තිරිංග යෙදීම (maximum braking without targeting individuals) සහ පැහැදිලි වගවීමේ නීති අත්‍යවශ්‍ය වේ.

---

## 6. Three Unique Structural Challenges in the Ethics of AI (Slides 22–24)

සාම්ප්‍රදායික තාක්ෂණයන්ට (උදා: සාමාන්‍ය මෝටර් රථයක්, පාලමක් හෝ කැල්කියුලේටරයක්) වඩා AI තාක්ෂණය ආචාර ධර්මීය වශයෙන් අභියෝගාත්මක වීමට බලපාන **සුවිශේෂී ලක්ෂණ 3ක් (Three Unique Challenges)** Slide 23 හි පෙන්වා දී තිබෙනවා:

| Unique Challenge (සුවිශේෂී අභියෝගය) | Core Problem (මූලික ගැටලුව) | Design & Governance Tasks (Slide 23 Questions & Solutions) | Guiding Ethical Theories |
| :--- | :--- | :--- | :--- |
| **Group 1: Autonomy (ස්වයංක්‍රීය තීරණ ගැනීමේ හැකියාව)** | **AI systems can make decisions without human input.** (මිනිස් මැදිහත්වීමකින් තොරව AI පද්ධතිවලට තනිවම තීරණ ගත හැක.) | • *Should AI have full autonomy?* ඉහළ අවදානම් (High-Risk) ක්ෂේත්‍රවල පූර්ණ ස්වයංක්‍රීයභාවය ලබා නොදිය යුතුය.<br>• *How to ensure human oversight?* **Human-in-the-Loop (HITL)** සහ **Human-on-the-Loop (HOTL)** යාන්ත්‍රණ සහ හදිසි නැවතුම් බොත්තම් (kill-switches) යෙදීම. | **Deontology & Rights-Based Ethics:** මිනිස් ජීවිත සහ නිදහස පිළිබඳ තීරණ යන්ත්‍රයකට පැවරීම මිනිස් ගරුත්වයට සහ ස්වාධීනත්වයට පටහැනිය. |
| **Group 2: Opacity (පාරදෘශ්‍ය නොවන Black-Box ස්වභාවය)** | **Many AI models are black boxes, hard to interpret.** (බොහෝ Deep Learning මොඩල ක්‍රියා කරන ආකාරය තේරුම් ගැනීමට අපහසු කළු පෙට්ටි වැනිය.) | • *How to make the system explainable?* **Explainable AI (XAI)** මෙවලම් (LIME, SHAP, Counterfactuals) හෝ Glass-box මොඩල භාවිතය.<br>• *What info to share?* තීරණයට බලපෑ ප්‍රධාන සාධක සහ අභියාචනා කරන ආකාරය පරිශීලකයාට ලබා දීම. | **Rights-Based Ethics & Virtue Ethics:** තමන්ට බලපාන තීරණයකට හේතු දැනගැනීමේ අයිතිය (**Right to Explanation**) සහ නිර්මාණකරුවාගේ අවංකභාවය. |
| **Group 3: Scale (දැවැන්ත පරිමාණය)** | **AI can affect millions of people simultaneously.** (එක් මිනිස් නිලධාරියෙකු දිනකට වැරදි තීරණ කිහිපයක් ගත හැකි වුවත්, AI ඇල්ගොරිතමයකට තත්පරයක් තුළ මිලියන ගණනකට එකවර හානි කළ හැක.) | • *How to test for fairness before deployment?* Demographic subgroup slicing, pre-launch **Algorithmic Impact Assessments (AIAs)**.<br>• *What governance/monitoring?* Continuous drift monitoring, independent third-party audits. | **Utilitarianism & Rawlsian Justice:** මිලියන ගණනකට සිදුවන සමස්ත හානිය වළක්වා ගැනීම සහ අවාසිදායක කණ්ඩායම් ආරක්ෂා කිරීම. |

### 6.1 Final Lecture Poll: "Should AI Ever Make Life-and-Death Decisions?" (Slide 24)
දේශනය අවසානයේදී සිසුන්ගෙන් ඇසූ ප්‍රශ්නය: **"Should AI ever make life-and-death decisions?"** (ජීවිතය සහ මරණය පිළිබඳ තීරණ ගැනීමට AI වෙත කිසිවිටෙකත් ඉඩ දිය යුතුද?)
- **No:** **15 votes (71.4%)**
- **Yes:** **6 votes (28.6%)**

> **Insight:** Trolley Problem එකේදී සිසුන් 21 දෙනාගෙන් 16 දෙනෙකුම (76.2%) මිනිසෙකු ලෙස ලීවරය ඇදීමට කැමති වුවත්, ජීවිතය සහ මරණය පිළිබඳ තීරණය **AI ඇල්ගොරිතමයකට** පැවරීමට සිසුන් 21 දෙනාගෙන් 15 දෙනෙකුම (71.4%) විරුද්ධ වුණා! මෙයින් පැහැදිලි වන්නේ **මිනිස් සදාචාරාත්මක විනිශ්චය (Human Moral Judgment)** සහ **යාන්ත්‍රික ගණනය කිරීම (Algorithmic Calculation)** අතර පැහැදිලි සීමාවක් තිබිය යුතු බවයි (**Learning Outcome 3**).

---

## 🛠️ Practical Task / Hands-On Exercise (ප්‍රායෝගික අභ්‍යාසය): Multi-Theory Ethical Decision Engine for an Emergency Hospital Triage AI

### 🎯 Scenario & Goal
ශ්‍රී ලංකාවේ ප්‍රධාන ජාතික රෝහලක දැඩි සත්කාර ඒකකයේ (**ICU — Intensive Care Unit**) හදිසි අවස්ථාවකදී ඉතිරිව ඇත්තේ **තනි Ventilator යන්ත්‍රයක් (1 ICU Bed)** පමණි. රෝගීන් තිදෙනෙකු (**Patient A, Patient B, Patient C**) එකම මොහොතේ ඇතුළත් කෙරෙන අතර, රෝහලේ AI Triage පද්ධතිය විසින් කුමන රෝගියාට ප්‍රමුඛතාවය දිය යුතුදැයි නිර්දේශ කළ යුතුය.

### 📋 Patient Profiles
1. **Patient A (Young Trauma Victim):** වයස අවුරුදු 22යි. Ventilator ලබා දුන්නොත් දිවි ගලවා ගැනීමේ සම්භාවිතාව **85%** කි; ඉදිරි අපේක්ෂිත ආයු කාලය (**Quality-Adjusted Life Years - QALYs**) වසර 50කි. නමුත් රෝහලට ඇතුළත් වූයේ මිනිත්තු 10කට පසුවය.
2. **Patient B (Elderly Critical Patient — First Arrived):** වයස අවුරුදු 74යි. රෝහලට **මුලින්ම ඇතුළත් වූ (First-Come, First-Served)** සහ දැනටමත් තාවකාලික ආධාරකයක සිටින රෝගියාය. Ventilator ලබා දුන්නොත් දිවි ගලවා ගැනීමේ සම්භාවිතාව **45%** කි; ඉදිරි QALYs වසර 8කි.
3. **Patient C (Rural Low-Income Mother with Rare Chronic Condition):** වයස අවුරුදු 38යි. ඓතිහාසිකව වෛද්‍ය පහසුකම් අහිමි වූ දුෂ්කර ගම්මානයකින් පැමිණි මවකි. ඇයගේ පූර්ව රෝගී තත්ත්වය නිසා සම්මත AI මොඩලය ඇයගේ දිවි ගලවා ගැනීමේ සම්භාවිතාව **60%** ක් ලෙසත් QALYs වසර 30ක් ලෙසත් ගණනය කරයි.

### 🔢 Step-by-Step Tasks
1. **Task 1 (Utilitarian Engine):** අපේක්ෂිත ජීවිත වසර ($\text{Expected Utility} = P(\text{Survival}) \times \text{QALYs}$) උපරිම කරන **Utilitarianism** න්‍යාය අනුව තෝරාගන්නා රෝගියා කවුදැයි ගණනය කරන්න.
2. **Task 2 (Deontological / Duty Engine):** "මුලින්ම පැමිණි රෝගියාට ප්‍රතිකාර කිරීමේ වෛද්‍ය යුතුකම පැහැර නොහරින්න සහ දැනට ප්‍රතිකාර ලබන රෝගියෙකුගේ ආධාරකය ගලවා වෙනත් අයෙකුට නොදෙන්න" යන **Deontology** නීතිය අනුව තේරෙන රෝගියා කවුද?
3. **Task 3 (Rawlsian Justice / Maximin Engine):** සමාජයේ වඩාත්ම අවාසිදායක තත්ත්වයේ සිටින කණ්ඩායමට (**Least Advantaged Socio-Economic Status**) අසාධාරණයක් නොවන ලෙස **Rawlsian Justice as Fairness** යෙදූ විට ලැබෙන ප්‍රතිඵලය පරීක්ෂා කරන්න.

### 💻 Starter Code & Reference Implementation (Python)

```python
import pandas as pd

patients = [
    {"ID": "Patient A (22yo Trauma)", "Survival_Prob": 0.85, "Remaining_QALYs": 50, "Arrival_Order": 2, "On_Temp_Support": False, "Disadvantaged_SES_Score": 2},
    {"ID": "Patient B (74yo First-In)", "Survival_Prob": 0.45, "Remaining_QALYs": 8,  "Arrival_Order": 1, "On_Temp_Support": True,  "Disadvantaged_SES_Score": 4},
    {"ID": "Patient C (38yo Rural Mother)", "Survival_Prob": 0.60, "Remaining_QALYs": 30, "Arrival_Order": 3, "On_Temp_Support": False, "Disadvantaged_SES_Score": 10},
]

df = pd.DataFrame(patients)

# 1. Utilitarianism: Maximise Expected QALYs = P(Survival) * Remaining_QALYs
df["Utilitarian_Expected_QALYs"] = df["Survival_Prob"] * df["Remaining_QALYs"]

# 2. Deontology: Strict Duty Rule -> Never withdraw existing support & follow First-Come-First-Served (Arrival_Order == 1)
df["Deontological_Duty_Eligible"] = df["On_Temp_Support"] & (df["Arrival_Order"] == 1)

# 3. Rawlsian Justice (Equity-Weighted Need + Survival Threshold >= 0.50)
df["Rawlsian_Equity_Index"] = (df["Survival_Prob"] >= 0.50) * (df["Disadvantaged_SES_Score"] * df["Survival_Prob"])

print("=== HOSPITAL ICU TRIAGE AI: MULTI-THEORY COMPARISON ===")
print(df[["ID", "Utilitarian_Expected_QALYs", "Deontological_Duty_Eligible", "Rawlsian_Equity_Index"]].to_string(index=False))

print("\n=== DECISIONS BY ETHICAL FRAMEWORK ===")
print(f"1. Utilitarianism Decision : {df.loc[df['Utilitarian_Expected_QALYs'].idxmax(), 'ID']} (42.5 Expected QALYs)")
print(f"2. Deontology Decision     : {df.loc[df['Deontological_Duty_Eligible'].idxmax(), 'ID']} (First-come duty & non-withdrawal rule)")
print(f"3. Rawlsian Justice Decision: {df.loc[df['Rawlsian_Equity_Index'].idxmax(), 'ID']} (Protects least-advantaged with viable survival)")
```

### ✅ Expected Output & Reference Analysis

```text
=== HOSPITAL ICU TRIAGE AI: MULTI-THEORY COMPARISON ===
                           ID  Utilitarian_Expected_QALYs  Deontological_Duty_Eligible  Rawlsian_Equity_Index
      Patient A (22yo Trauma)                        42.5                        False                    1.7
    Patient B (74yo First-In)                         3.6                         True                    0.0
Patient C (38yo Rural Mother)                        18.0                        False                    6.0

=== DECISIONS BY ETHICAL FRAMEWORK ===
1. Utilitarianism Decision : Patient A (22yo Trauma) (42.5 Expected QALYs)
2. Deontology Decision     : Patient B (74yo First-In) (First-come duty & non-withdrawal rule)
3. Rawlsian Justice Decision: Patient C (38yo Rural Mother) (Protects least-advantaged with viable survival)
```

> **Key Takeaway from the Practical Exercise:**  
> එකම රෝගීන් තිදෙනාට, එකම දත්ත මත, ඔබ තෝරාගන්නා **Normative Ethical Theory** එක අනුව AI ඇල්ගොරිතමය ලබා දෙන්නේ **සම්පූර්ණයෙන්ම වෙනස් තීරණ 3කි!** එබැවින් AI පද්ධතියක් කිසිවිටෙකත් "සදාචාරාත්මකව මධ්‍යස්ථ" (ethically neutral) නොවේ; එහි Objective Function එක තුළ සැමවිටම යම් ආචාර ධර්ම න්‍යායක් කේතනය වී පවතී.

---

## 📝 Summary & Exam Revision Cheat Sheet (Lesson 1.2)

| Topic / Concept | Key Formula / Distinction to Memorise | Exam Application Tip |
| :--- | :--- | :--- |
| **Ethics vs. Morals vs. Law** | • **Ethics:** *What we ought to do* (Broad, philosophical, normative).<br>• **Morals:** *What I/we believe is right* (Personal/cultural values).<br>• **Law:** *What we must do* (State-enforced rules with formal penalties). | Always distinguish why an AI practice (like data scraping in a jurisdiction without a privacy law) can be **legal** yet **unethical**. |
| **Ethics vs. Ethics of AI** | **Ethics asks WHAT** (*What is right/justice/fairness?*).<br>**Ethics of AI asks HOW and WHO** (*Who is accountable? How to prevent bias? Who audits?*). | Use this exact quote from Slide 8 in essay introductions. |
| **1. Utilitarianism** | Consequentialism (Bentham/Mill). Maximise overall happiness / minimise harm for greatest number. | Great for aggregate efficiency (e.g., hospital resource optimisation), but risks sacrificing minorities (**Tyranny of the Majority**). |
| **2. Deontology** | Duty-based ethics (Immanuel Kant). Follow moral rules/duties regardless of outcome. Categorical Imperative (Universal Law + Never treat humans as mere means). | Best for strict boundaries (e.g., *Never allow hate speech*, *Never violate privacy*, *Never intentionally kill a car passenger*). |
| **3. Virtue Ethics** | Character-based ethics (Aristotle). Cultivate honesty, fairness, courage, and practical wisdom (*phronesis*). | Applies to professional conduct of AI engineers and corporate culture (e.g., building transparent AI out of integrity). |
| **4. Rights-Based Ethics** | Protect fundamental human rights: privacy, freedom, autonomy, dignity. | Trumps utilitarian efficiency (e.g., banning public facial recognition without explicit consent). |
| **5. Justice / Fairness** | Equitable distribution of benefits and burdens; non-discrimination. **John Rawls' Veil of Ignorance & Difference Principle** + **Cultural Relativism**. | Essential for LO2: explain how Western individualism vs. Asian/Global South collectivism shapes different AI fairness priorities. |
| **Trolley vs. Autonomous Car** | Lecture Poll: **16 Pull Lever vs. 5 Do Nothing** (Trolley), but **15 No vs. 6 Yes** on allowing AI to make life-and-death decisions. | Autonomous vehicle coding turns a split-second human reflex into a pre-meditated corporate engineering policy. |
| **3 Unique AI Challenges** | 1. **Autonomy** (decisions without human input)<br>2. **Opacity** (black-box models)<br>3. **Scale** (affects millions simultaneously) | Pair each challenge with its technical & regulatory fix: **Human Oversight (HITL)**, **Explainable AI (XAI)**, and **Pre-Launch Fairness Audits / AIAs**. |
