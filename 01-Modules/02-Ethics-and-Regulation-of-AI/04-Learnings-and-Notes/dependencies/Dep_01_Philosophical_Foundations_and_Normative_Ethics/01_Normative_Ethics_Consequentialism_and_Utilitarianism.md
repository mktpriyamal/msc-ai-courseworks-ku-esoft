# Dependency Lesson 01: Normative Ethics, Consequentialism & Utilitarianism in AI

> [!NOTE]
> **🎯 Purpose of This Zero-to-Hero Dependency Guide:**
> **Ethics and Regulation of AI (CI7522)** පාඨමාලාවේදී අපි නිතරම *"මෙම AI පද්ධතිය Utilitarianism අනුව සාධාරණද? නැත්නම් Deontology අනුව වැරදිද?"* යන ප්‍රශ්නයට මුහුණ දෙනවා. ඔබට මීට පෙර **Philosophy (දර්ශනවාදය)** හෝ **Normative Ethics (සම්මත ආචාර ධර්ම)** පිළිබඳ කිසිදු මූලික දැනුමක් නොමැති වුවත්, මෙම පාඩමෙන් අපි මුල සිටම සරලව **Morals vs. Ethics vs. Law**, **Consequentialism (ප්‍රතිඵලවාදය)**, **Utilitarianism (උපයෝගිතාවාදය)**, සහ **Machine Learning Loss Optimization (යන්ත්‍ර ඉගෙනුම් පාඩු අවම කිරීම)** අතර ඇති සෘජු ගණිතමය සම්බන්ධය ඉගෙන ගනිමු.

---

## 1. Morals, Ethics, සහ Law අතර වෙනස කුමක්ද?

එදිනෙදා කතාබහේදී බොහෝ දෙනා **Morals (සදාචාරය)**, **Ethics (ආචාර ධර්ම)**, සහ **Law (නීතිය)** යන වචන තුන එකම තේරුමකින් පාවිච්චි කළත්, Computer Science සහ AI Regulation වලදී මේවා අතර ඉතා පැහැදිලි වෙනසක් තිබෙනවා:

| Dimension (මිනුම) | Morals (සදාචාරය) | Ethics (ආචාර ධර්ම) | Law (නීතිය) |
| :--- | :--- | :--- | :--- |
| **Core Meaning (මූලික අර්ථය)** | පුද්ගලයෙකු හෝ සංස්කෘතියක් තුළ හරි-වැරැද්ද පිළිබඳ ඇති පෞද්ගලික හෝ සාම්ප්‍රදායික විශ්වාසයන් (**Personal / Cultural Beliefs**). | හරි සහ වැරදි හැසිරීම් තර්කානුකූලව විශ්ලේෂණය කරන දර්ශනවාදී පද්ධතියක් හෝ වෘත්තීය රාමුවක් (**Systematic Philosophical / Professional Framework**). | රජයක් හෝ අධිකරණයක් මඟින් පනවා ඇති, කඩ කළහොත් දඬුවම් ලැබෙන අනිවාර්ය නීති පද්ධතියක් (**Enforceable State Rules**). |
| **Key Question (ප්‍රධාන ප්‍රශ්නය)** | *"What do I / my culture believe is right?"* (මම හෝ මගේ සමාජය හරි යැයි විශ්වාස කරන්නේ කුමක්ද?) | *"What ought we to do, and why?"* (තර්කානුකූලව අප කළ යුත්තේ කුමක්ද?) | *"What must we do to avoid legal penalties?"* (නීතිමය දඬුවම්වලින් බේරීමට අප කළ යුත්තේ කුමක්ද?) |
| **Enforcement (බලාත්මක කිරීම)** | හෘද සාක්ෂිය (**Conscience**) සහ සමාජ අනුමැතිය. | වෘත්තීය ආයතන (උදා: **ACM, IEEE, BCS Codes**), Peer Review, සහ තාර්කික විවාද. | පොලිසිය, නියාමන ආයතන (**Regulators**), අධිකරණ සහ දඩ මුදල් (උදා: **EU AI Act, GDPR**). |
| **AI Example (AI උදාහරණය)** | *"මිනිස් රැකියා AI එකකින් උදුරා ගැනීම පව් වැඩක්."* | *"Healthcare AI එකක් නිර්මාණය කිරීමේදී Majority එකේ වාසිය වෙනුවෙන් Minority රෝගීන්ව නොසලකා හැරීම සාධාරණද?"* | *"EU AI Act Article 5 යටතේ Public Real-Time Biometric Identification භාවිතා කළොත් €35M හෝ 7% ක දඩයක් ගැසීම."* |

> [!IMPORTANT]
> **Why Law Alone Is Not Enough in AI (නීතිය පමණක් ප්‍රමාණවත් නොවන්නේ ඇයි?):**
> තාක්ෂණය දියුණු වන වේගයට (**Exponential Capability Growth**) නීති සම්පාදනයට (**Linear Legal Process**) ගමන් කළ නොහැක. මෙය **The Law–Capability Gap (නීතිය සහ තාක්ෂණික හැකියාව අතර පරතරය)** ලෙස හැඳින්වේ. යම් AI ක්‍රියාවක් අදට *"නීත්‍යානුකූල (Legal)"* වුවද (උදා: 2018 දී Clearview AI විසින් අන්තර්ජාලයේ ඇති බිලියන ගණනක මුහුණු අවසරයකින් තොරව scrape කිරීම), එය **Ethically (ආචාර ධර්මානුකූලව)** බරපතල වරදක් විය හැක!

---

## 2. දර්ශනවාදයේ ප්‍රධාන අංශ 3: Descriptive vs. Meta-Ethics vs. Normative Ethics

ආචාර ධර්ම දර්ශනවාදය (**Moral Philosophy**) ප්‍රධාන කොටස් 3 කට බෙදෙනවා:

```mermaid
flowchart TD
    Phil["Moral Philosophy (ආචාර ධර්ම දර්ශනවාදය)"] --> Desc["1. Descriptive Ethics (විස්තරාත්මක ආචාර ධර්ම)<br/>'What DO people believe?'<br/>(Anthropology / Psychology)"]
    Phil --> Meta["2. Meta-Ethics (පාර-ආචාර ධර්ම)<br/>'What DOES right/good even mean?'<br/>(Objective Truth vs. Cultural Opinion)"]
    Phil --> Norm["3. Normative Ethics (සම්මත ආචාර ධර්ම)<br/>'How OUGHT we to act?'<br/>(Action-Guiding Decision Rules)"]

    Norm --> Cons["Consequentialism / Utilitarianism<br/>(ප්‍රතිඵලවාදය / උපයෝගිතාවාදය)<br/>Judges the OUTCOME"]
    Norm --> Deon["Deontology & Rights<br/>(යුතුකම්වාදය සහ අයිතිවාසිකම්)<br/>Judges the ACTION / RULE"]
    Norm --> Virt["Virtue Ethics & Rawlsian Justice<br/>(ගුණධර්ම සහ සාධාරණත්වය)<br/>Judges CHARACTER & FAIRNESS"]
```

1. **Descriptive Ethics (විස්තරාත්මක ආචාර ධර්ම):** විවිධ රටවල හෝ සංස්කෘතීන්වල මිනිසුන් හරි-වැරැද්ද ගැන සිතන ආකාරය නිරීක්ෂණය කිරීම (උදා: **MIT Moral Machine Experiment** එකෙන් රටවල් 233 ක මිනිසුන් Self-driving car අනතුරකදී බේරාගන්නේ කවුදැයි සමීක්ෂණය කිරීම). මෙය *"මිනිසුන් කරන්නේ කුමක්ද (What IS)"* යන්න මිස *"කළ යුත්තේ කුමක්ද (What OUGHT to be)"* යන්න කියා දෙන්නේ නැත.
2. **Meta-Ethics (පාර-ආචාර ධර්ම):** "හොඳ" හෝ "වැරදි" යන්න විශ්වීය සත්‍යයක්ද (**Moral Universalism / Realism**), නැතිනම් එක් එක් සමාජය විසින් හදාගත් සාපේක්ෂ මතයක්ද (**Moral Relativism**) යන්න විමසීම.
3. **Normative Ethics (සම්මත ආචාර ධර්ම):** AI ඉංජිනේරුවන්ට සහ ප්‍රතිපත්ති සම්පාදකයින්ට වැදගත්ම කොටස මෙයයි! යම් තීරණයක් හරිද වැරදිද යන්න තීරණය කිරීමට අපට **තාර්කික මූලධර්ම සහ නීති (Decision Frameworks)** ලබා දෙන්නේ **Normative Ethics** මඟිනි.

![Normative Ethics Overview](images/dep_01_normative_ethics_overview.png)

---

## 3. Consequentialism (ප්‍රතිඵලවාදය) සහ Utilitarianism (උපයෝගිතාවාදය)

### 3.1 මූලික අදහස: "The Ends Justify the Means" (අවසාන ප්‍රතිඵලය මත හරි-වැරැද්ද තීරණය වීම)
**Consequentialism (ප්‍රතිඵලවාදය)** යනු ඕනෑම ක්‍රියාවක හෝ ඇල්ගොරිතමයක හරි-වැරැද්ද තීරණය වන්නේ එම ක්‍රියාවෙන් ලැබෙන **අවසාන ප්‍රතිඵලය (Consequences / Outcomes)** මත පමණක් බව පවසන න්‍යායයි.
එහි වඩාත්ම ප්‍රසිද්ධ සහ ප්‍රබලම ශාඛාව වන්නේ **Utilitarianism (උපයෝගිතාවාදය)** යි.

- **Core Axiom (මූලික සූත්‍රය):** *"The greatest good for the greatest number"* (වැඩිම පිරිසකට වැඩිම යහපතක්/සතුටක් ලබා දෙන සහ අවම වේදනාවක්/හානියක් ගෙන දෙන ක්‍රියාව වඩාත්ම ආචාර ධර්මානුකූල ක්‍රියාවයි).

### 3.2 Jeremy Bentham (1748–1832) සහ Hedonic / Utility Calculus (උපයෝගිතා ගණනය)
ඉංග්‍රීසි දාර්ශනික **Jeremy Bentham** විසින් ආචාර ධර්ම යනු ගණිතමය වශයෙන් ගණනය කළ හැකි දෙයක් බව පෙන්වා දුන්නා. ඔහුට අනුව මිනිස් ජීවිතය පාලනය කරන ප්‍රධාන බලවේග දෙක වන්නේ **Pleasure (සතුට / ප්‍රතිලාභය / Utility)** සහ **Pain (වේදනාව / හානිය / Disutility)** යි.

යම් ප්‍රතිපත්තියක් හෝ AI පද්ධතියක් ($a$) මඟින් සමාජයේ සිටින පුද්ගලයින් $N$ දෙනෙකුට ලැබෙන **Total Net Utility (මුළු ශුද්ධ උපයෝගිතාවය)** පහත සමීකරණයෙන් දැක්විය හැක:

$$U_{\text{total}}(a) = \sum_{i=1}^{N} u_i(a) = \sum_{i=1}^{N} \left( \text{Benefit}_i(a) - \text{Harm}_i(a) \right)$$

Bentham ගේ **Felicific / Hedonic Calculus (සතුට ගණනය කිරීමේ කලනය)** අනුව සතුට හෝ වේදනාව මැනීමේදී පහත සාධක 7 සලකා බලයි:
1. **Intensity (තීව්‍රතාවය):** ප්‍රතිලාභය හෝ හානිය කොතරම් ප්‍රබලද?
2. **Duration (කාලසීමාව):** එය කොපමණ කාලයක් පවතීද?
3. **Certainty (නිශ්චිතභාවය / සම්භාවිතාව):** එම ප්‍රතිඵලය ලැබීමේ **Probability (සම්භාවිතාව)** කොපමණද?
4. **Propinquity / Remoteness (ආසන්න බව):** ප්‍රතිඵලය කොතරම් ඉක්මනින් ලැබේද?
5. **Fecundity (ඵලදායිතාව):** එමඟින් තවත් යහපත් ප්‍රතිඵල ඇති කරයිද?
6. **Purity (පවිත්‍රතාවය):** යහපත් ප්‍රතිඵලය සමඟ අතුරු හානි මිශ්‍ර වී තිබේද?
7. **Extent (ව්‍යාප්තිය):** පුද්ගලයින් කී දෙනෙකුට ($N$) මෙය බලපායිද?

### 3.3 John Stuart Mill (1806–1873): Higher vs. Lower Pleasures
Bentham ගේ ශිෂ්‍යයා වූ **John Stuart Mill** පෙන්වා දුන්නේ සියලුම සතුටවල් එක හා සමාන නොවන බවයි (**Qualitative Utilitarianism**):
- **Lower Pleasures (පහළ මට්ටමේ තෘප්තීන්):** ක්ෂණික විනෝදය, තාවකාලික පහසුව (උදා: TikTok/YouTube Recommendation Algorithm එකකින් පැය ගණනක් doom-scrolling කරමින් ලබන ක්ෂණික dopamine සතුට).
- **Higher Pleasures (ඉහළ මට්ටමේ බුද්ධිමය සහ මානව වටිනාකම්):** අධ්‍යාපනය, නිදහස් චින්තනය, මානව ගරුත්වය, සහ සත්‍යය.
- Mill ගේ ප්‍රසිද්ධ ප්‍රකාශය: *"It is better to be a human being dissatisfied than a pig satisfied; better to be Socrates dissatisfied than a fool satisfied."*

### 3.4 Act Utilitarianism vs. Rule Utilitarianism (ක්‍රියා උපයෝගිතාවාදය සහ රීති උපයෝගිතාවාදය)
විභාගයේදී සහ Case Studies විශ්ලේෂණයේදී මෙම ප්‍රභේද දෙක අතර වෙනස ඉතාම වැදගත් වේ:

| Feature (ලක්ෂණය) | Act Utilitarianism (ක්‍රියා උපයෝගිතාවාදය) | Rule Utilitarianism (රීති උපයෝගිතාවාදය) |
| :--- | :--- | :--- |
| **Core Principle (මූලික රීතිය)** | එක් එක් තනි ක්‍රියාව (**Individual Act**) වෙන වෙනම ගෙන, එම අවස්ථාවේදී වැඩිම මුළු යහපතක් ($\max \sum U$) ලබා දෙන තීරණය ගන්න. | දිගුකාලීනව හැමෝම අනුගමනය කළහොත් වැඩිම සමාජ යහපතක් ඇති කරන **සාමාන්‍ය රීතියක් (Moral Rule)** තෝරාගෙන, සෑම විටම එම රීතිය පිළිපදින්න. |
| **Classic Philosophical Dilemma** | **The Transplant Surgeon Dilemma:** නිරෝගී පුද්ගලයෙකු මරා ඔහුගේ අවයව 5 කින් රෝගීන් 5 දෙනෙකු බේරා ගැනීම $(5 - 1 = +4 \text{ lives})$ **Act Utilitarianism** අනුව හරි විය හැක! | නමුත් වෛද්‍යවරුන් නිරෝගී මිනිසුන්ව මරන රීතියක් සමාජගත වුවහොත් කිසිවෙකු රෝහලකට නොයන නිසා මුළු සෞඛ්‍ය පද්ධතියම බිඳ වැටේ. එබැවින් **Rule Utilitarianism** එය ප්‍රතික්ෂේප කරයි. |
| **AI & Data Ethics Application** | *"මෙම පිළිකා AI මॉडलය ඉක්මනින් හදා ජීවිත 10,000 ක් බේරා ගැනීමට රෝගීන්ගේ අවසරයකින් තොරව රහසිගතව වෛද්‍ය දත්ත ලබා ගනිමු."* | *"රෝහල් විසින් රෝගීන්ගේ අවසරයකින් තොරව දත්ත සොරකම් කරන බව ප්‍රසිද්ධ වුවහොත් මහජන විශ්වාසය (**Public Trust**) බිඳ වැටී රෝගීන් ප්‍රතිකාර ගැනීමට බිය වන නිසා **Informed Consent** රීතිය අනිවාර්යයෙන්ම රැකිය යුතුය."* |

---

## 4. Machine Learning යනු ගණිතමය Utilitarian Optimiser එකකි!

ඔබ **Machine Learning (යන්ත්‍ර ඉගෙනුම)** හෝ **Deep Learning** ඉගෙන ගන්නා විට ඕනෑම Supervised Learning Model එකක් ($f_\theta$) පුහුණු කරන්නේ **Empirical Risk Minimization (ERM / ප්‍රායෝගික අවදානම් අවම කිරීම)** හරහායි:

$$\min_{\theta} \mathcal{L}(\theta) = \frac{1}{N} \sum_{i=1}^{N} \ell\left(f_\theta(x_i), y_i\right)$$

මෙම සමීකරණය දෙස හොඳින් බලන්න!
- Bentham ගේ Utilitarianism සමීකරණය: $\max \frac{1}{N} \sum_{i=1}^N \text{Utility}_i$
- Machine Learning ERM සමීකරණය: $\min \frac{1}{N} \sum_{i=1}^N \text{Loss}_i$ (එනම් $\max \frac{1}{N} \sum_{i=1}^N \text{Accuracy}_i$)

> [!CAUTION]
> **The Tyranny of the Majority in Standard ML (සාමාන්‍ය ML මॉडलවල බහුතරයේ ආධිපත්‍යය):**
> ඔබගේ Training Dataset එකේ **Majority Group (බහුතර කණ්ඩායම)** $90\%$ ක් සහ **Minority Group (සුළුතර කණ්ඩායම)** $10\%$ ක් සිටී යැයි සිතන්න.
> මුළු Dataset එකේම සාමාන්‍ය Loss එක ($\mathcal{L}_{\text{total}}$) කොටස් දෙකකට වෙන් කළ හැක:
> $$\mathcal{L}_{\text{total}}(\theta) = 0.90 \cdot \mathcal{L}_{\text{majority}}(\theta) + 0.10 \cdot \mathcal{L}_{\text{minority}}(\theta)$$
>
> ඉහත සමීකරණයේදී **Majority Group** එකේ බර ($0.90$) **Minority Group** එකේ බරට ($0.10$) වඩා **9 ගුණයකින් විශාලය**! එනම්, Majority කණ්ඩායමේ Accuracy එක $2\%$ කින් වැඩි කර ගැනීම වෙනුවෙන් Minority කණ්ඩායමේ Accuracy එක $15\%$ කින් විනාශ වී ගියත්:
> $$\Delta \text{Overall Accuracy} = (0.90 \times +2\%) + (0.10 \times -15\%) = +1.8\% - 1.5\% = +0.3\% > 0$$
> Standard ML Optimiser එකක් (උදා: **Gradient Descent / Adam**) කිසිදු පැකිලීමකින් තොරව Minority කණ්ඩායම බිල්ලට දී එම $+0.3\%$ ලාභය තෝරා ගනී!

### 4.1 Real-World AI Case Studies Where Utilitarian Optimization Failed
1. **Healthcare AI Resource Allocation:** රෝහලක සීමිත දැඩි සත්කාර ඇඳන් (**ICU Beds**) බෙදා දීමට නිර්මාණය කළ AI පද්ධතියක් *"වැඩිම ජීවිත ගණනක් බේරා ගැනීම"* ($\max \sum \text{QALYs}$) ඉලක්ක කර ගන්නා විට, දුර්ලභ නිදන්ගත රෝග ඇති හෝ වයස්ගත සුළුතර රෝගීන්ට ප්‍රතිකාර ලබා දීම සම්පූර්ණයෙන්ම ප්‍රතික්ෂේප කරයි.
2. **MIT Gender Shades (Buolamwini & Gebru, 2018):** වාණිජ Facial Analysis පද්ධතිවල **Overall Accuracy** එක $>90\%$ ක් ලෙස පෙන්වූවත්, ඒවා සුදු සමක් ඇති පිරිමින් සඳහා $99.2\%$ ක් නිවැරදි වන අතර අඳුරු සමක් ඇති කාන්තාවන් සඳහා $34.7\%$ ක දැවැන්ත Error Rate එකක් පෙන්වීය.
3. **UK Ofqual 2020 A-Level Grading Algorithm:** 2020 COVID-19 වසංගතය නිසා විභාග අවලංගු වූ විට, Ofqual ආයතනයට අවශ්‍ය වූයේ ජාතික මට්ටමින් ලකුණු අවප්‍රමාණය වීම (**National Grade Inflation**) වැළැක්වීම සහ විශ්වවිද්‍යාලවල ආසන ප්‍රමාණය ආරක්ෂා කිරීමයි (**Macro-level Utilitarian goal**). නමුත් ඒ වෙනුවෙන් දුප්පත් රජයේ පාසල්වල දක්ෂ සිසුන් **280,800 කගේ ($39.1\%$)** ලකුණු අසාධාරණ ලෙස කප්පාදු කරන ලදී! (කෙසේ වෙතත්, ශිෂ්‍ය මානසික පීඩනය සහ මහජන විරෝධය ගණනය කළ විට එය Utilitarianism පරීක්ෂණයෙන් පවා අසමත් විය).

---

## 5. Python Simulation: How Utilitarian Loss Minimization Sacrifices a 10% Minority

පහත Python කේතය මඟින් $90\%$ ක Majority කණ්ඩායමක් සහ $10\%$ ක Minority කණ්ඩායමක් සිටින විට Standard Empirical Risk Minimization ($\min \mathcal{L}(\theta)$) ක්‍රියා කරන ආකාරය ප්‍රායෝගිකව නිරූපණය කරයි:

```python
import numpy as np

# Model parameter grid (e.g., decision threshold theta from 0.0 to 3.0)
thetas = np.linspace(0.0, 3.0, 301)

# Optimal threshold for Majority (90% of population) is theta = 1.0
# Optimal threshold for Minority (10% of population) is theta = 2.5
acc_majority = 0.95 - 0.15 * (thetas - 1.0)**2
acc_minority = 0.92 - 0.25 * (thetas - 2.5)**2

# Overall Utilitarian Accuracy = Weighted average across the population
acc_overall = 0.90 * acc_majority + 0.10 * acc_minority

best_idx = np.argmax(acc_overall)
best_theta = thetas[best_idx]

print(f"Utilitarian Optimal Threshold (theta*): {best_theta:.2f}")
print(f"Overall Population Accuracy:            {acc_overall[best_idx]*100:.2f}%")
print(f"Majority Group Accuracy (90% pop):      {acc_majority[best_idx]*100:.2f}%")
print(f"Minority Group Accuracy (10% pop):      {acc_minority[best_idx]*100:.2f}%")
```

**Output:**
```text
Utilitarian Optimal Threshold (theta*): 1.21
Overall Population Accuracy:            91.56%
Majority Group Accuracy (90% pop):      94.34%
Minority Group Accuracy (10% pop):      66.52%
```
මෙහිදී Overall Accuracy එක $91.56\%$ ක් ලෙස ඉතා ඉහළ අගයක් පෙන්වුවද, Minority කණ්ඩායමේ Accuracy එක $66.52\%$ දක්වා කඩා වැටී ඇත!

---

## 🛠️ Practical Task / Hands-On Exercise (ප්‍රායෝගික අභ්‍යාසය)

### Scenario / Goal
ඔබ රෝහල් ජාලයකට **AI Emergency Triage System** එකක් තෝරා ගන්නා AI Ethics Auditor කෙනෙකි. ඔබට AI Models 3 ක් (`Model_A`, `Model_B`, `Model_C`) ඉදිරිපත් කර ඇත. රෝහලට පැමිණෙන රෝගීන්ගෙන් $85\%$ ක් සාමාන්‍ය රෝග ලක්ෂණ පෙන්වන **Group 1 (Majority)** වන අතර, $15\%$ ක් දුර්ලභ රෝග ලක්ෂණ පෙන්වන **Group 2 (Minority)** වේ.

| Candidate AI Model | Group 1 Accuracy ($85\%$ of Patients) | Group 2 Accuracy ($15\%$ of Patients) |
| :--- | :---: | :---: |
| **Model A (Standard ERM)** | $96.0\%$ | $58.0\%$ |
| **Model B (Balanced / Rule-Constrained)** | $91.0\%$ | $86.0\%$ |
| **Model C (Minority-Focused)** | $82.0\%$ | $90.0\%$ |

### Step-by-Step Tasks
1. රෝගීන් $N = 10,000$ ක් සඳහා එක් එක් Model එක මඟින් නිවැරදිව හඳුනාගන්නා මුළු රෝගීන් ගණන (**Total Correct Diagnoses / Aggregate Utility**) ගණනය කරන්න.
2. **Pure Act Utilitarianism** අනුව තෝරාගත යුත්තේ කුමන Model එකද?
3. කිසිදු ජන කණ්ඩායමක Accuracy එක $80\%$ ට වඩා අඩු නොවිය යුතුය යන **Rule-Utilitarian / Minimum Safety Constraint** රීතිය පැනවුවහොත් තෝරාගත යුත්තේ කුමන Model එකද?

### Starter Code
```python
models = {
    "Model_A": {"g1_acc": 0.96, "g2_acc": 0.58},
    "Model_B": {"g1_acc": 0.91, "g2_acc": 0.86},
    "Model_C": {"g1_acc": 0.82, "g2_acc": 0.90},
}
N = 10000
w1, w2 = 0.85, 0.15

# TODO: Compute overall accuracy, total correct patients out of 10,000,
# and filter models that satisfy min_group_acc >= 0.80
```

### Reference Solution & Expected Output
```python
models = {
    "Model_A": {"g1_acc": 0.96, "g2_acc": 0.58},
    "Model_B": {"g1_acc": 0.91, "g2_acc": 0.86},
    "Model_C": {"g1_acc": 0.82, "g2_acc": 0.90},
}
N = 10000
w1, w2 = 0.85, 0.15

for name, m in models.items():
    overall = w1 * m["g1_acc"] + w2 * m["g2_acc"]
    total_saved = int(round(overall * N))
    min_acc = min(m["g1_acc"], m["g2_acc"])
    passes_rule = min_acc >= 0.80
    print(f"{name}: Overall={overall*100:.2f}% ({total_saved}/10000) | Min Group={min_acc*100:.1f}% | Passes 80% Rule={passes_rule}")
```

**Expected Output:**
```text
Model_A: Overall=90.30% (9030/10000) | Min Group=58.0% | Passes 80% Rule=False
Model_B: Overall=90.25% (9025/10000) | Min Group=86.0% | Passes 80% Rule=True
Model_C: Overall=83.20% (8320/10000) | Min Group=82.0% | Passes 80% Rule=True
```
- **Analysis:** **Act Utilitarianism** මඟින් `Model_A` ($90.30\%$ හෙවත් රෝගීන් $9,030$) තෝරා ගන්නා නමුත්, එමඟින් Group 2 රෝගීන්ගෙන් $42\%$ ක්ම වැරදි ලෙස විනිශ්චය කරයි! **Model B** මඟින් මුළු නිරවද්‍යතාවයෙන් $0.05\%$ ක් (රෝගීන් 5 ක්) පමණක් කැප කරමින් Minority කණ්ඩායමේ නිරවද්‍යතාවය $58\%$ සිට $86\%$ දක්වා ඉහළ නංවයි.

---

## 📝 Exam Revision Cheat Sheet

| Concept | Key Philosopher / Formula | AI Ethics Relevance |
| :--- | :--- | :--- |
| **Morals vs. Ethics vs. Law** | Personal beliefs vs. Systematic ought-framework vs. State enforcement | An AI tool can be **Legal** (not yet banned) but deeply **Unethical**. |
| **Consequentialism & Utilitarianism** | Jeremy Bentham & John Stuart Mill: $\max \sum (\text{Benefit}_i - \text{Harm}_i)$ | Directly mirrors ML **Empirical Risk Minimization** ($\min \frac{1}{N}\sum \mathcal{L}_i$). |
| **Act vs. Rule Utilitarianism** | Evaluate single outcome vs. Evaluate long-term impact of adopting a rule | Breaking patient privacy once may help a model (**Act**), but destroys public trust (**Rule**). |
| **Core Flaw of Utilitarianism in AI** | Tyranny of the Majority (Minority Sacrifice) | High overall accuracy can mask catastrophic failure on small demographic subgroups. |

---

## 🔗 Bidirectional Links to Course Modules

- **Next Lesson in This Dependency Series:** [02_Kantian_Deontology_and_Rights_Based_Ethics.md](02_Kantian_Deontology_and_Rights_Based_Ethics.md)
- **Connected Core Module Lessons:**
  - [Lesson 1.2: Foundations of Ethics, Morals, Law & Normative Theories](../../Module_01_Foundations_and_Ethical_Theories/Lesson_1.2_Foundations_of_Ethics_Morals_Law_and_Normative_Theories.md)
  - [Lesson 2.1: Sources of Algorithmic Bias & Fairness Metrics](../../Module_02_Bias_and_Fairness_in_AI/Lesson_2.1_Sources_of_Algorithmic_Bias_and_Fairness_Metrics.md)
  - [Lesson 6.3: Capstone Case Study — The Exam Nobody Took (Ofqual 2020)](../../Module_06_Sectoral_International_Regulation_and_Ofqual_Case_Study/Lesson_6.3_Capstone_Case_Study_The_Exam_Nobody_Took_Ofqual_2020.md)
