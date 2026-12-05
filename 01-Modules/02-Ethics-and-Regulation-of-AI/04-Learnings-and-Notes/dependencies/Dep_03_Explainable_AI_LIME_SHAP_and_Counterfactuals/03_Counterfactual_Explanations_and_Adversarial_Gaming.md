# Dep 03 - Lesson 03: Counterfactual Explanations & Adversarial Gaming (ප්‍රති-සත්‍ය පැහැදිලි කිරීම් සහ XAI හි අඳුරු පැත්ත)

> [!TIP]
> **🔗 Bidirectional Module Link (ආපසු ප්‍රධාන පාඩමට):**
> මෙම Zero-to-Hero Dependency පාඩම **CI7522: Ethics and Regulation of AI** පාඨමාලාවේ **Module 04** සහ **Module 06** සඳහා සෘජුවම සම්බන්ධ වේ:
> - [Lesson 4.1: Transparency, Explainable AI (XAI) & The Right to Explanation](../../Module_04_Accountability_Transparency_Explainability_and_Safety/Lesson_4.1_Transparency_Explainable_AI_and_Right_to_Explanation.md)
> - [Lesson 6.3: Capstone Case Study — The Exam Nobody Took (Ofqual 2020)](../../Module_06_Sectoral_International_Regulation_and_Ofqual_Case_Study/Lesson_6.3_Capstone_Case_Study_The_Exam_Nobody_Took_Ofqual_2020.md)
> - [01_White_Box_Interpretability_vs_Black_Box_Opacity.md](./01_White_Box_Interpretability_vs_Black_Box_Opacity.md)
> - [02_Local_Surrogate_Models_LIME_and_Game_Theory_SHAP.md](./02_Local_Surrogate_Models_LIME_and_Game_Theory_SHAP.md)

---

## 1. හැඳින්වීම: LIME සහ SHAP වලින් ඔබ්බට — "මම දැන් මොකක්ද කරන්න ඕනේ?" (From Feature Attribution to Algorithmic Recourse)

පසුගිය පාඩමේදී අපි ඉගෙන ගත්තා **LIME** සහ **SHAP** මගින් AI තීරණයකට එක් එක් Feature එක බලපෑ ප්‍රමාණය (උදා: `Credit Score = -0.18`, `Debt Ratio = -0.14`) ගණනය කරන හැටි. 

නමුත් බැංකුවකින් ණයක් ප්‍රතික්ෂේප වුණු සාමාන්‍ය පුරවැසියෙකුට $\phi_i = -0.18$ වැනි Shapley අගයක් පෙන්වූවොත් ඔහු අහන වැදගත්ම ප්‍රශ්නය තමයි:
> *"මට Shapley ලකුණුවලින් වැඩක් නැහැ! මගේ ණය අනුමත කරගන්න නම් මම මගේ ආදායම හෝ ඉතුරුම් කොච්චරකින් වැඩි කරගන්න ඕනෙද කියලා හරියටම කියන්න!"*

මෙන්න මේ ප්‍රශ්නයට පිළිතුරු දීම සඳහා **Sandra Wachter, Brent Mittelstadt, සහ Chris Russell (2017)** විසින් ඔක්ස්ෆර්ඩ් විශ්වවිද්‍යාලයේදී ඉදිරිපත් කළ විප්ලවීය සංකල්පය වන්නේ **Counterfactual Explanations (ප්‍රති-සත්‍ය පැහැදිලි කිරීම්)** ය!

- **Standard Explanation (ඇයි එහෙම වුණේ?):** *"ඔබේ ආදායම අඩු නිසා සහ ණය ප්‍රතිශතය වැඩි නිසා ඔබේ ණය ප්‍රතික්ෂේප විය."*
- **Counterfactual Explanation (තීරණය වෙනස් වීමට අවශ්‍ය අවම වෙනස කුමක්ද?):** *"ඔබේ වාර්ෂික ආදායම £32,000 වෙනුවට **£36,000** ක් වූයේ නම් (හෝ ඔබේ ඉතුරුම් ගිණුමේ තවත් **£1,200** ක් තිබුණේ නම්), ඔබේ ණය ඉල්ලුම්පත අනුමත වීමට තිබුණි."*

![Counterfactual Recourse and XAI Limits](images/dep_03_xai_lime_shap_counterfactuals.png)

---

## 2. Counterfactual Explanations හි ගණිතමය සමීකරණය (Wachter et al., 2017)

ඉල්ලුම්කරුවෙකුගේ වත්මන් දත්ත ලක්ෂ්‍යය $x$ යැයිද, Black-Box ආකෘතිය $f(x)$ මගින් ලබා දුන් අවාසිදායක තීරණය $y = 0$ (Loan Rejected) යැයිද, ඉල්ලුම්කරු බලාපොරොත්තු වන හිතකර ඉලක්කගත තීරණය (**Desired Target Outcome**) $y^* = 1$ (Loan Approved) යැයිද සිතමු.

**Counterfactual Explanation ($x'$)** එකක් සෙවීම යනු: ආකෘතියේ තීරණය $f(x') = y^*$ බවට පෙරළෙන (**Flip the Decision**), මුල් $x$ ලක්ෂ්‍යයට **වඩාත්ම සමීප (Closest Possible Point)** නව ලක්ෂ්‍යය $x'$ සෙවීමයි (ඉහත රූපයේ Panel 4 බලන්න):

$$x' = \arg\min_{x'} \; d(x, x') \quad \text{subject to} \quad f(x') = y^*$$

සාමාන්‍යයෙන් Wachter et al. (2017) මෙය **Lagrangian Loss Function (ලග්‍රාන්ජියන් පාඩු ශ්‍රිතයක්)** ලෙස පහත පරිදි ලියයි:

$$\arg\min_{x'} \; \max_{\lambda} \; \lambda \left( f(x') - y^* \right)^2 + d(x, x')$$

### ඇයි අපි දුර $d(x, x')$ මැනීමට L1 Norm (Manhattan Distance weighted by MAD) භාවිතා කරන්නේ?
Features වල ඒකක එකිනෙකට වෙනස්ය (උදා: `Income` පවුම් දහස් ගණනින් වන අතර `Missed Payments` $0, 1, 2$ ලෙස කුඩා අගයන් ගනී). එමෙන්ම මිනිසෙකුට එකවර ලක්ෂණ 20ක් වෙනස් කරනවාට වඩා ලක්ෂණ 1ක් හෝ 2ක් පමණක් වෙනස් කිරීම (**Sparsity**) පහසුය. ඒ නිසා Wachter et al. විසින් එක් එක් ලක්ෂණය $k$ හි **Median Absolute Deviation ($\text{MAD}_k$)** මගින් බෙදූ **Normalized Manhattan ($L_1$) Distance** භාවිතා කරයි:

$$d(x, x') = \sum_{k=1}^{p} \frac{|x_k - x'_k|}{\text{MAD}_k}$$

---

## 3. Actionability, Feasibility & Algorithmic Recourse (ක්‍රියාත්මක කළ හැකි ප්‍රායෝගික විසඳුම්)

ගණිතමයව Decision Boundary එකට ළඟම ලක්ෂ්‍යය $x'$ හෙව්වට විතරක් මදි! ඇයි? හිතන්න AI එක ඉල්ලුම්කරුවෙකුට මෙහෙම Counterfactual Explanation එකක් දුන්නොත් මොකද වෙන්නේ:
- ❌ *"ඔබේ වයස අවුරුදු 45 වෙනුවට අවුරුදු 38ක් වූයේ නම් ඔබේ ණය අනුමත වීමට තිබුණි!"* (මිනිසෙකුට කාලය ආපස්සට ගොස් වයස අඩු කරගත නොහැක!).
- ❌ *"ඔබේ ජනවර්ගය (Race) හෝ ස්ත්‍රී/පුරුෂ භාවය (Gender) වෙනස් වූයේ නම් ඔබට රැකියාව ලැබීමට තිබුණි!"* (මෙය නීතිවිරෝධී වෙනස්කම් කිරීමකි!).

එබැවින් සැබෑ **Algorithmic Recourse (Ustun, Spangher, & Liu, 2019)** ලබා දීමට නම් Counterfactual එකක් පහත කොන්දේසි 4 සපුරාලිය යුතුය:

```mermaid
flowchart TD
    CF["Valid Counterfactual Recourse (x')<br/>(වලංගු ප්‍රති-සත්‍ය පැහැදිලි කිරීමක්)"] --> C1["1. Validity<br/>f(x') = y*<br/>(ඇත්තටම තීරණය Flip විය යුතුය)"]
    CF --> C2["2. Actionability / Mutability<br/>(Age, Race වැනි වෙනස් කළ නොහැකි Immutable Features ස්ථිරව තැබිය යුතුය)"]
    CF --> C3["3. Sparsity<br/>(ලක්ෂණ 20ක් වෙනුවට ලක්ෂණ 1–3ක් පමණක් වෙනස් කළ යුතුය)"]
    CF --> C4["4. Data Manifold Plausibility<br/>(සැබෑ ලෝකයේ සිදුවිය හැකි තාර්කික අගයන් විය යුතුය)"]
```

1. **Immutable Features (වෙනස් කළ නොහැකි ලක්ෂණ):** `Race`, `Gender`, `Country of Birth` වැනි ලක්ෂණ කිසිසේත්ම වෙනස් නොකළ යුතුය ($x'_{\text{immutable}} = x_{\text{immutable}}$).
2. **Conditionally Mutable Features (එක් දිශාවකට පමණක් වෙනස් විය හැකි ලක්ෂණ):** `Age` හෝ `Education Level` වැඩි විය හැකි නමුත් කිසිවිටෙක අඩු විය නොහැක ($x'_{\text{age}} \ge x_{\text{age}}$).
3. **Actionable Features (ක්‍රියාත්මක කළ හැකි ලක්ෂණ):** `Savings Balance`, `Credit Card Utilisation %`, `Loan Amount Requested`, `Repayment Duration` වැනි ඉල්ලුම්කරුට සැබෑ ජීවිතයේදී උත්සාහයෙන් වෙනස් කරගත හැකි සාධක පමණක් යෝජනා කළ යුතුය.

---

## 4. The Dark Side of Explainability: XAI හි සීමාවන් සහ අඳුරු පැත්ත

Transparency සහ Explainability හැමවිටම 100%ක් හොඳ දෙයක්ද? **නැහැ!** AI ආකෘතියක තීරණ ගන්නා නීති හෝ Counterfactual සීමාවන් මහජනතාවට සම්පූර්ණයෙන්ම විවෘත කළ විට ඇතිවන බරපතල අවදානම් 4ක් පාඨමාලාවේ (`Module 04` දේශන පත්‍රිකාවල) පෙන්වා දෙයි:

### 4.1 Adversarial Gaming / Strategic Manipulation & Goodhart's Law (පද්ධතිය රැවටීම)
ආර්ථික විද්‍යාඥ **Charles Goodhart (1975)** ඉදිරිපත් කළ **Goodhart's Law (ගුඩ්හාට්ගේ නියමය)** මෙසේ පවසයි:
> *"When a measure becomes a target, it ceases to be a good measure."*
> *(යම්කිසි මිනුම් දණ්ඩක් ඉලක්කයක් බවට පත් වූ සැණින්, එය තවදුරටත් හොඳ මිනුම් දණ්ඩක් නොවේ!)*

**උදාහරණ:**
- බැංකුවක Fraud Detection AI එකක් *"£10,000 ට වැඩි ගනුදෙනු පමණක් පරීක්ෂා කරයි"* යන නීතිය හෙළිදරව් කළහොත්, මුදල් විශුද්ධිකරණය කරන අපරාධකරුවන් (**Money Launderers**) තම මුදල් **£9,950** බැගින් වූ කුඩා ගනුදෙනු ලෙස කඩා යවමින් (**Structuring / Smurfing**) AI එක රවටයි!
- ණය අනුමත කරන AI එකක් *"බැංකු ගිණුම් 3කට වඩා තිබේ නම් ලකුණු වැඩි වේ"* යැයි කිවහොත්, ඉල්ලුම්කරුවන් තම සැබෑ මූල්‍ය ශක්තිය වැඩි කර නොගෙන හිස් බැංකු ගිණුම් 3ක් විවෘත කර AI එක රවටයි (**Gaming the System**).

### 4.2 Model Extraction Attacks & Trade Secret Leakage (ආකෘති සොරකම් කිරීම)
තරඟකාරී සමාගමකට හෝ හැකර්වරයෙකුට බැංකුවේ API එකට ව්‍යාජ ඉල්ලුම්පත් දහස් ගණනක් යවා ඒ සෑම එකකටම ලැබෙන **Counterfactual Explanations** හෝ **SHAP අගයන්** එකතු කරගත හැකි නම්, ඉතාම සුළු Query ගණනකින් බැංකුවේ මිලියන ගණනක් වටිනා රහසිගත AI ආකෘතිය සම්පූර්ණයෙන්ම Reverse-Engineer කර පිටපත් කරගත හැකිය (**Model Stealing / Extraction Attack**).

### 4.3 Fairwashing / Post-Hoc Rationalisation (පක්ෂපාතීත්වය සැඟවීම)
සමාගමක ප්‍රධාන Black-Box ආකෘතිය ඇත්තටම ජනවර්ගය (Race) හෝ ස්ත්‍රී/පුරුෂ භාවය (Gender) මත පදනම්ව අසාධාරණ ලෙස තීරණ ගන්නා අතර, Regulators ලා පරීක්ෂා කරන විට පමණක් *"අපි තීරණය ගත්තේ Income සහ Experience මතයි"* කියා පෙන්වන ව්‍යාජ Post-Hoc Surrogate Model එකක් නිර්මාණය කිරීම **Fairwashing (සාධාරණත්වයේ වෙස්මුහුණු පැළඳවීම)** ලෙස හැඳින්වේ (Aïvodji et al., 2019).

### 4.4 Information Overload / Over-Explaining (අධික තොරතුරුවලින් ව්‍යාකූල කිරීම)
සාමාන්‍ය පාරිභෝගිකයෙකුට හෝ හදිසි අවස්ථාවක සිටින වෛද්‍යවරයෙකුට පිටු 20ක ගණිතමය Matrices සහ ලක්ෂණ 150ක SHAP ප්‍රස්තාර ලබා දීමෙන් සිදුවන්නේ ඔවුන් තවත් ව්‍යාකූල වී (**Cognitive Overload**) වැරදි තීරණ ගැනීමයි. එබැවින් පැහැදිලි කිරීම සැමවිටම **Audience-Specific (ප්‍රේක්ෂකයාට ගැළපෙන පරිදි)** විය යුතුය!

---

## 5. Python මගින් Actionable Counterfactual Search ක්‍රියාත්මක කිරීම

අපි දැන් Python භාවිතා කරලා, ණය ප්‍රතික්ෂේප වූ ඉල්ලුම්කරුවෙකුට **Immutable Features (`Age`) ස්ථිරව තබා ගනිමින්**, අවම වෙනසකින් ණය අනුමත කරගත හැකි **Actionable Counterfactual ($x'$)** එකක් සොයන Algorithm එකක් ලියමු!

```python
import numpy as np
from scipy.optimize import minimize

# 1. Black-Box Credit Model: Features = [Income (£k), Savings (£k), Debt_Ratio (%), Age (yrs)]
def black_box_prob(x):
    inc, sav, debt, age = x[0], x[1], x[2], x[3]
    z = 0.08 * inc + 0.15 * sav - 0.09 * debt + 0.02 * age - 1.20
    return 1.0 / (1.0 + np.exp(-z))

# Rejected Applicant x: Income=£30k, Savings=£2k, Debt_Ratio=45%, Age=28
x_orig = np.array([30.0, 2.0, 45.0, 28.0])
mad = np.array([15.0, 5.0, 12.0, 10.0])  # Median Absolute Deviations for scaling

print(f"Original Applicant x        : Income=£{x_orig[0]}k, Savings=£{x_orig[1]}k, Debt={x_orig[2]}%, Age={x_orig[3]}")
print(f"Original Approval Prob f(x) : {black_box_prob(x_orig)*100:.2f}% (REJECTED < 50%)\n")

# 2. Wachter et al. (2017) Counterfactual Objective with Actionability Bounds
target_prob = 0.55  # Desired approval probability (>= 55% for safe margin)
lam = 50.0          # High weight on flipping the prediction

def counterfactual_loss(x_prime):
    pred_loss = lam * ((black_box_prob(x_prime) - target_prob) ** 2)
    dist_loss = np.sum(np.abs(x_orig - x_prime) / mad)
    return pred_loss + dist_loss

# Actionability Constraints via Bounds:
# - Income: can increase slightly [30, 45]
# - Savings: actionable [2, 20]
# - Debt_Ratio: actionable reduction [10, 45]
# - Age: IMMUTABLE! Locked at [28, 28]
bounds = [(30.0, 45.0), (2.0, 20.0), (10.0, 45.0), (28.0, 28.0)]

res = minimize(counterfactual_loss, x_orig.copy(), bounds=bounds, method="L-BFGS-B")
x_cf = res.x

print("=== Generated Actionable Counterfactual (x') ===")
print(f"Counterfactual Profile x'   : Income=£{x_cf[0]:.1f}k, Savings=£{x_cf[1]:.1f}k, Debt={x_cf[2]:.1f}%, Age={x_cf[3]:.0f}")
print(f"New Approval Prob f(x')     : {black_box_prob(x_cf)*100:.2f}% (APPROVED!)")
print("\n=== Customer-Friendly Recourse Message ===")
print(f"  - Keep Age unchanged ({x_cf[3]:.0f} yrs)")
print(f"  - Increase Annual Income by : +£{x_cf[0] - x_orig[0]:.2f}k")
print(f"  - Increase Savings by       : +£{x_cf[1] - x_orig[1]:.2f}k")
print(f"  - Reduce Debt Ratio by      : {x_cf[2] - x_orig[2]:.2f} percentage points")
```

---

## 🛠️ Practical Task / Hands-On Exercise (ප්‍රායෝගික අභ්‍යාසය)

### Scenario / Goal
බැංකුවක ණය අනුමත කිරීමේ තීරණ මායිම (**Decision Boundary**) පහත සමීකරණයෙන් දී ඇත:

$$f(\text{Income}, \text{Savings}) = 0.5 \times \text{Income (in £k)} + 2.0 \times \text{Savings (in £k)} - 25 \ge 0$$

**Applicant Sanduni** ගේ වත්මන් දත්ත:
- `Income` ($x_1$) $= £34\text{k}$
- `Savings` ($x_2$) $= £2.5\text{k}$
- වත්මන් ලකුණු: $0.5(34) + 2.0(2.5) - 25 = 17 + 5 - 25 = -3 < 0$ (**Loan Rejected** — ලකුණු $3$ක් මදි!).

### Step-by-Step Tasks
1. Sanduni ට තම **Income** එක වෙනස් කළ නොහැකි නම් ($\Delta \text{Income} = 0$), ණය අනුමත කරගැනීමට ($f \ge 0$) ඇය තම **Savings** ගිණුමට තව කොපමණ මුදලක් එකතු කළ යුතුද? (Counterfactual Option A).
2. Sanduni ට තම **Savings** වෙනස් කළ නොහැකි නම් ($\Delta \text{Savings} = 0$), ඇයගේ **Income** එක කොපමණකින් වැඩි විය යුතුද? (Counterfactual Option B).
3. $\text{MAD}_{\text{Income}} = 10$ සහ $\text{MAD}_{\text{Savings}} = 2$ නම්, Wachter ගේ Normalized $L_1$ දුර $d(x, x') = \frac{|\Delta \text{Income}|}{10} + \frac{|\Delta \text{Savings}|}{2}$ අනුව Sanduni ට වඩාත්ම පහසු (කෙටිම දුර සහිත) Counterfactual විකල්පය Option A ද නැත්නම් Option B ද?

### Starter Code
```python
# Sanduni: Income = 34, Savings = 2.5 (Shortfall = 3.0 points)
# Compute Option A (only change Savings) and Option B (only change Income)
# Compare their MAD-normalized L1 distances!
```

### Expected Output / Reference Solution
```python
shortfall = 3.0
mad_inc, mad_sav = 10.0, 2.0

# Option A: Only increase Savings (weight = 2.0 per £1k)
delta_sav_A = shortfall / 2.0   # +£1.5k -> New Savings = £4.0k
dist_A = (0 / mad_inc) + (delta_sav_A / mad_sav)

# Option B: Only increase Income (weight = 0.5 per £1k)
delta_inc_B = shortfall / 0.5   # +£6.0k -> New Income = £40.0k
dist_B = (delta_inc_B / mad_inc) + (0 / mad_sav)

print(f"Option A (Increase Savings by +£{delta_sav_A:.1f}k to £4.0k) : Normalized L1 Distance = {dist_A:.2f}")
print(f"Option B (Increase Income  by +£{delta_inc_B:.1f}k to £40.0k): Normalized L1 Distance = {dist_B:.2f}")
print(f"Best Counterfactual Recourse: {'Option B' if dist_B < dist_A else 'Option A'}")
```

---

## 📝 Summary & Exam Revision Cheat Sheet (විභාග කෙටි සටහන)

| Concept (සංකල්පය) | Key Formula / Definition (මූලික සූත්‍රය / අර්ථ දැක්වීම) | Practical / Regulatory Significance (වැදගත්කම) |
| :--- | :--- | :--- |
| **Counterfactual Explanation (Wachter et al., 2017)** | $\arg\min_{x'} d(x, x') \text{ s.t. } f(x') = y^*$ | Black-Box එකේ රහස් කේතය (Trade Secrets) හෙළි නොකර පාරිභෝගිකයාට **GDPR Article 22** යටතේ අභියාචනා කිරීමට උදව් කරයි. |
| **Algorithmic Recourse (Ustun et al., 2019)** | Counterfactual + Actionability Constraints ($x' \in \mathcal{A}(x)$). | වයස හෝ ජනවර්ගය වෙනස් කරන්නැයි කියන නිෂ්ඵල උපදෙස් වළක්වා ප්‍රායෝගික පියවර ලබා දෙයි. |
| **Goodhart's Law & Gaming** | *"When a measure becomes a target, it ceases to be a good measure."* | තීරණ ගන්නා සීමාවන් (Thresholds) හෙළි කළ විට වංචනිකයන් පද්ධතිය රැවටීමට (Strategic Manipulation) පෙළඹේ. |
| **Fairwashing** | වෙනස්කම් කරන Black-Box එකකට සාධාරණ බව පෙනෙන ව්‍යාජ Surrogate පැහැදිලි කිරීමක් සෑදීම. | Third-party Regulators විසින් Surrogate එක පමණක් නොව මුල් Model එකේ Subgroup Outcomes ද පරීක්ෂා කළ යුතුය. |
