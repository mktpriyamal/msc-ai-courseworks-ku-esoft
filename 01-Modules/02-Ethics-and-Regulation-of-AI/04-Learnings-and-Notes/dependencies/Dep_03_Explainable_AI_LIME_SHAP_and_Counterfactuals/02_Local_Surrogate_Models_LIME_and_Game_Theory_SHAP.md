# Dep 03 - Lesson 02: Local Surrogate Models (LIME) & Game Theory (SHAP) (LIME සහ SHAP මුල සිට සරලව)

> [!TIP]
> **🔗 Bidirectional Module Link (ආපසු ප්‍රධාන පාඩමට):**
> මෙම Zero-to-Hero Dependency පාඩම **CI7522: Ethics and Regulation of AI** පාඨමාලාවේ **Module 04** සඳහා අත්‍යවශ්‍ය ගණිතමය සහ ප්‍රායෝගික XAI පදනම සපයයි:
> - [Lesson 4.1: Transparency, Explainable AI (XAI) & The Right to Explanation](../../Module_04_Accountability_Transparency_Explainability_and_Safety/Lesson_4.1_Transparency_Explainable_AI_and_Right_to_Explanation.md)
> - [Lesson 4.2: Accountability, Auditing, AI Safety & ATE Case Studies](../../Module_04_Accountability_Transparency_Explainability_and_Safety/Lesson_4.2_Accountability_Auditing_AI_Safety_and_ATE_Case_Studies.md)
> - [01_White_Box_Interpretability_vs_Black_Box_Opacity.md](./01_White_Box_Interpretability_vs_Black_Box_Opacity.md)
> - [03_Counterfactual_Explanations_and_Adversarial_Gaming.md](./03_Counterfactual_Explanations_and_Adversarial_Gaming.md)

---

## 1. හැඳින්වීම: කළු-පෙට්ටිය ඇතුළට "භාෂා පරිවර්තකයෙක්" (Translators Inside the Black Box)

පසුගිය පාඩමෙන් (`01_White_Box_Interpretability_vs_Black_Box_Opacity.md`) අපි ඉගෙන ගත්තා Deep Neural Networks, Random Forests, සහ Gradient Boosted Trees (XGBoost) වැනි **Black-Box Models** ඇතුළත සිදුවන ගණනය කිරීම් මිනිසෙකුට කෙලින්ම කියවා තේරුම් ගත නොහැකි බව. 

නමුත් බැංකුවක් හෝ රෝහලක් දැනටමත් එවැනි Black-Box Model එකක් පාවිච්චි කරනවා නම්, එක් නිශ්චිත පුද්ගලයෙකුගේ ($x$) තීරණයට බලපෑවේ කුමන සාධකද (**Feature Attribution**) කියලා අපි හොයාගන්නේ කොහොමද? ඒ සඳහා ලෝකයේ වැඩියෙන්ම භාවිතා වන **Model-Agnostic Post-Hoc Explainability (ඕනෑම ආකෘතියකට පොදුවේ භාවිතා කළ හැකි පසු-විශ්ලේෂණ)** ක්‍රමවේද දෙක වන්නේ:
1. **LIME (Local Interpretable Model-agnostic Explanations)** — Ribeiro, Singh, & Guestrin (2016)
2. **SHAP (SHapley Additive exPlanations)** — Lundberg & Lee (2017) / Lloyd Shapley (1953)

මෙම පාඩමේදී අපි මේ ක්‍රම දෙකේම ගණිතමය සූත්‍ර, පියවරෙන් පියවර ක්‍රියාවලිය, සහ අතින් හදන ගණිතමය උදාහරණයක් (**Complete Hand-Worked Numerical Example**) මුල සිට සරලව ඉගෙන ගනිමු!

![LIME Local Surrogate and SHAP Waterfall Diagram](images/dep_03_xai_lime_shap_counterfactuals.png)

---

## 2. LIME (Local Interpretable Model-agnostic Explanations) — පියවරෙන් පියවර

### 2.1 LIME හි මූලික අදහස (The Core Intuition: "Zooming In")
පෘථිවිය සමස්තයක් ලෙස ගත් විට (**Globally**) ගෝලාකාර (Curved / Non-linear) වස්තුවකි. නමුත් ඔබ හිටගෙන ඉන්න කුඩා වත්ත හෝ පාපන්දු පිටිය දෙස විතරක් ළං වී බැලුවොත් (**Locally**), එය පැතලි තලයක් (**Flat Linear Surface**) වගේ පෙනෙනවා නේද?

**LIME (Ribeiro et al., 2016)** කරන්නෙත් හරියටම මේ වැඩේමයි!
- Black-Box Model එකේ ($f$) සමස්ත **Decision Boundary (තීරණ මායිම)** ඉතාම වංගු සහිත, සංකීර්ණ, රේඛීය නොවන (**Globally Non-Linear**) එකක් විය හැකියි (ඉහත රූපයේ Panel 2 බලන්න).
- නමුත් අපට පැහැදිලි කිරීමට අවශ්‍ය වන්නේ එක් තනි ඉල්ලුම්කරුවෙකුගේ ($x$) තීරණය පමණයි.
- එම තනි ලක්ෂ්‍යය $x$ අවට ඉතාම කුඩා ප්‍රදේශයක් (**Local Neighbourhood**) තුළ, Black-Box Model එකේ හැසිරීම සරල රේඛීය ආකෘතියකින් (**Local Linear Surrogate Model** $g$) ඉතා හොඳින් ආසන්න කළ (Approximate) හැකිය!

### 2.2 LIME ක්‍රියාත්මක වන පියවර 5 (Step-by-Step Algorithm)

```mermaid
flowchart LR
    S1["1. Select Instance x<br/>(පැහැදිලි කළ යුතු නිශ්චිත දත්තය x තෝරන්න)"] --> S2["2. Perturb Around x<br/>(x අවට සුළු වෙනස්කම් කළ ව්‍යාජ සාම්පල z' සාදන්න)"]
    S2 --> S3["3. Query Black-Box f(z')<br/>(Black-Box එකෙන් z' සඳහා අනාවැකි ලබාගන්න)"]
    S3 --> S4["4. Weight by Proximity π_x(z')<br/>(x ට ළඟ සාම්පලවලට වැඩි බරක් දෙන්න)"]
    S4 --> S5["5. Fit Sparse Linear Model g<br/>(බර තැබූ දත්ත මත සරල රේඛීය ආකෘතියක් පුහුණු කරන්න)"]
```

1. **පියවර 1 — Select Instance $x$:** ඔබට පැහැදිලි කිරීමට අවශ්‍ය තනි පුද්ගලයාගේ දත්ත ලක්ෂ්‍යය $x$ තෝරා ගන්න (උදා: `Income = £35k, Debt = 45%, Savings = £2k`).
2. **පියවර 2 — Generate Perturbed Samples ($z'$):** $x$ හි අගයන්ට සුළු සසම්භාවී වෙනස්කම් (**Random Perturbations / Noise**) එකතු කරමින් $x$ අවට ව්‍යාජ නිවුන් සාම්පල දහස් ගණනක් ($z'_1, z'_2, \dots, z'_N$) නිර්මාණය කරන්න.
3. **පියවර 3 — Get Black-Box Predictions $f(z')$:** එම සාම්පල සියල්ල Black-Box Model එක ($f$) තුළට යවා, ඒ එක් එක් සාම්පලයට Black-Box එක ලබා දෙන Probability අගය $f(z')$ ලබා ගන්න. (මෙහිදී Black-Box එකේ ඇතුළත කේතය අපට අවශ්‍ය නැත; Input දී Output ගැනීම පමණක් ප්‍රමාණවත් නිසා මෙයට **Model-Agnostic** යැයි කියයි).
4. **පියවර 4 — Compute Proximity Weights $\pi_x(z')$:** මුල් ලක්ෂ්‍යය වන $x$ ට ඉතාම ආසන්නව පිහිටි සාම්පලවලට වැඩි බරක්ද (**High Weight**), $x$ ගෙන් ඈතට ගිය සාම්පලවලට අඩු බරක්ද (**Low Weight**) ලබා දෙන්න. මේ සඳහා **Exponential Smoothing Kernel (ඝාතීය සමීපතා ශ්‍රිතය)** භාවිතා කරයි:
   $$\pi_x(z') = \exp\left( - \frac{D(x, z')^2}{\sigma^2} \right)$$
   මෙහි $D(x, z')$ යනු $x$ සහ $z'$ අතර දුර (**Euclidean or Cosine Distance**) වන අතර $\sigma$ යනු **Kernel Width (කර්නල් පළල)** වේ.
5. **පියවර 5 — Fit a Sparse White-Box Surrogate Model $g$:** බර තබන ලද (Weighted) සාම්පල මත සරල **Weighted Linear Regression (Lasso / Ridge)** හෝ කුඩා Decision Tree එකක් ($g \in G$) පුහුණු කරන්න. එම සරල රේඛීය ආකෘතියේ Coefficients ($\beta_1, \beta_2, \dots$) මගින් $x$ හි තීරණයට එක් එක් Feature එක බලපෑ ප්‍රමාණය පෙන්වයි!

### 2.3 LIME හි ගණිතමය සමීකරණය (Mathematical Objective Function)

LIME විසින් සොයා ගන්නා ප්‍රශස්ත පැහැදිලි කිරීම $\xi(x)$ පහත **Optimization Equation (ප්‍රශස්තකරණ සමීකරණය)** මගින් අර්ථ දක්වයි:

$$\xi(x) = \arg\min_{g \in G} \; \mathcal{L}(f, g, \pi_x) + \Omega(g)$$

මෙහි එක් එක් කොටසේ තේරුම:
- $G$: සරල Interpretable ආකෘති කුලකය (උදා: Linear Models).
- $f$: අපට තේරුම් ගත නොහැකි සංකීර්ණ **Black-Box Model** එක.
- $\pi_x(z')$: $z'$ සාම්පලය මුල් $x$ ලක්ෂ්‍යයට කොපමණ සමීපද යන්න මනින **Proximity Measure (සමීපතා මිනුම)**.
- $\mathcal{L}(f, g, \pi_x) = \sum_{z' \in \mathcal{Z}} \pi_x(z') \left[ f(z') - g(z') \right]^2$: **Local Fidelity Loss (පෙදෙසි විශ්වාසවන්තභාවයේ දෝෂය)** — එනම් $x$ අවටදී අපේ සරල ආකෘතිය $g(z')$ කොතරම් දුරට Black-Box එකේ $f(z')$ අගයන්ට සමීපව ගැලපෙනවාද යන්නයි.
- $\Omega(g)$: **Complexity Penalty (සංකීර්ණතා දඬුවම)** — මිනිසෙකුට ලක්ෂණ 500ක් එකවර කියවිය නොහැකි නිසා, සරල ආකෘතිය $g$ තුළ භාවිතා කරන Non-zero Features ගණන අවමව තබා ගැනීමට (උදා: වැදගත්ම ලක්ෂණ $K=5$ ක් පමණක් තෝරා ගැනීමට) මෙම Penalty පදය බල කරයි.

> [!WARNING]
> **⚠️ LIME හි ප්‍රධාන දුර්වලතාවය (Instability & Kernel Width Sensitivity):**
> LIME මගින් Perturbations ($z'$) ජනනය කරන්නේ සසම්භාවීව (Random sampling) නිසා, එකම පුද්ගලයාට ($x$) LIME දෙවතාවක් Run කළ විට සුළු වශයෙන් වෙනස් පැහැදිලි කිරීම් දෙකක් ලැබිය හැකිය. එමෙන්ම $\sigma$ (**Kernel Width**) අගය වෙනස් කළ විට Local රේඛාවේ බෑවුම සම්පූර්ණයෙන්ම වෙනස් විය හැකිය!

---

## 3. SHAP (SHapley Additive exPlanations) — Cooperative Game Theory මත පදනම් වූ රන් ප්‍රමිතිය

LIME වල තිබෙන Instability ගැටලුව විසඳා, ශක්තිමත් ගණිතමය පදනමක් සහිතව Feature Attribution ගණනය කිරීමට **Scott Lundberg සහ Su-In Lee (2017)** විසින් හඳුන්වා දුන් ක්‍රමවේදය **SHAP** වේ. එය පදනම් වී ඇත්තේ 1953 දී ආර්ථික විද්‍යාව පිළිබඳ නොබෙල් ත්‍යාගලාභී **Lloyd Shapley** විසින් ඉදිරිපත් කළ **Cooperative Game Theory (සහයෝගීතා ක්‍රීඩා න්‍යාය)** මතයි.

### 3.1 Game Theory උපමාව (The Coalition Game Analogy)
හිතන්න මිතුරන් තුන්දෙනෙක් — **Alice ($A$)**, **Bob ($B$)**, සහ **Charlie ($C$)** — එකතු වෙලා Software Project එකක් කරලා **රුපියල් 100,000ක** ත්‍යාගයක් දිනා ගන්නවා. දැන් මේ රු. 100,000 මේ තුන්දෙනා අතරේ **සාධාරණව** බෙදන්නේ කොහොමද?
- තුන්දෙනාටම සමානව බෙදන්න බැහැ, මොකද එක්කෙනෙක් වැඩිපුර වැඩ කරන්න ඇති.
- තනි තනිව වැඩ කළොත් ලැබෙන ගාණ විතරක් බලන්නත් බැහැ, මොකද Alice සහ Bob දෙන්නා එකතු වුණාම (**Team Interaction / Synergy**) ලොකු වෙනසක් වෙන්න පුළුවන්!
- **Lloyd Shapley ගේ විසඳුම:** මේ ක්‍රීඩකයන් තුන්දෙනාට සෑදිය හැකි **සියලුම උප-කණ්ඩායම් (All Possible Coalitions $S$)** සලකා බලා, ඒ සෑම කණ්ඩායමකටම යම් ක්‍රීඩකයෙකු $i$ අලුතින් එකතු වූ විට කණ්ඩායමේ ලකුණුවලට එකතු වන **Marginal Contribution (ආන්තික දායකත්වය)** ගණනය කර එහි බර තැබූ සාමාන්‍යය ගැනීමයි!

**AI වලට මෙය අදාළ වන්නේ කෙසේද?**
- **Game (ක්‍රීඩාව):** AI ආකෘතිය මගින් එක් පුද්ගලයෙකුට ($x$) ලබා දෙන අනාවැකිය $f(x)$.
- **Players (ක්‍රීඩකයන්):** ආකෘතියේ ඇති **Features (ලක්ෂණ)** — උදා: `Income`, `Credit History`, `Age`.
- **Payout (බෙදාගත යුතු මුළු ලකුණු වෙනස):** සාමාන්‍ය පුද්ගලයෙකුගේ සාමාන්‍ය අනාවැකිය (**Base Value** $E[f(X)]$) සහ මෙම නිශ්චිත පුද්ගලයාගේ අනාවැකිය $f(x)$ අතර වෙනස: $f(x) - E[f(X)]$.

### 3.2 Exact Shapley Value සූත්‍රය (Mathematical Formula)

ලක්ෂණ කුලකය $F$ ($|F|$ යනු මුළු ලක්ෂණ ගණනයි) තුළ ඇති $i$-වන ලක්ෂණයේ **Shapley Value ($\phi_i$)** අගය පහත සමීකරණයෙන් ගණනය කරයි:

$$\phi_i(f, x) = \sum_{S \subseteq F \setminus \{i\}} \frac{|S|! \, (|F| - |S| - 1)!}{|F|!} \left[ f_{S \cup \{i\}}(x_{S \cup \{i\}}) - f_S(x_S) \right]$$

සූත්‍රයේ කොටස් සරලව තේරුම් ගනිමු:
1. $S \subseteq F \setminus \{i\}$: $i$ නමැති ලක්ෂණය නොමැතිව ඉතිරි ලක්ෂණවලින් සෑදිය හැකි ඕනෑම උප-කණ්ඩායමක් (**Coalition**).
2. $f_{S \cup \{i\}}(x_{S \cup \{i\}}) - f_S(x_S)$: **Marginal Contribution (ආන්තික දායකත්වය)** — $S$ කණ්ඩායම පමණක් දන්නා විට AI එක දෙන අනාවැකියත්, එයට $i$ ලක්ෂණය එකතු කළ විට AI එක දෙන අනාවැකියත් අතර වෙනස.
3. $\frac{|S|! \, (|F| - |S| - 1)!}{|F|!}$: **Combinatorial Weight (සංයෝජන බර අගය)** — ලක්ෂණ $|F|$ කාමරයකට එකින් එක ඇතුළු වන සියලුම පිළිවෙළවල් ($|F|!$ permutations) අතුරින්, $i$ ඇතුළු වීමට පෙර හරියටම $S$ කණ්ඩායමේ සාමාජිකයන් $|S|$ දෙනා පමණක් කාමරයේ සිටීමට ඇති සම්භාවිතාවයයි.

---

## 4. Complete Hand-Worked Numerical Example (අතින් හදන සම්පූර්ණ ගණිතමය උදාහරණය)

විභාගයකදී හෝ සම්මුඛ පරීක්ෂණයකදී Shapley Value එකක් ගණනය කරන ආකාරය හරියටම තේරුම් ගැනීමට, අපි **Features 3ක් ($|F| = 3$)** ඇති AI Loan Approval Model එකක් සඳහා **Income ($I$)** නමැති ලක්ෂණයේ Shapley Value ($\phi_I$) අගය පියවරෙන් පියවර ගණනය කරමු!

### 4.1 දී ඇති දත්ත (Given Coalition Predictions)
අපේ Features 3 වන්නේ:
- $I$: **Income** (ආදායම)
- $C$: **Credit Score** (ණය ලකුණු)
- $A$: **Age** (වයස)

මුළු ලක්ෂණ ගණන $|F| = 3$ නිසා, සෑදිය හැකි මුළු උප-කුලක ගණන $2^3 = 8$ කි. **Nimal** නමැති ඉල්ලුම්කරු සඳහා එක් එක් ලක්ෂණ කාණ්ඩය පමණක් දන්නා විට Black-Box AI ආකෘතිය ලබා දෙන Loan Approval Probability අගයන් පහත දැක්වේ:
- $f(\emptyset) = 0.50$ (කිසිදු ලක්ෂණයක් නොදන්නා විට ලැබෙන **Base Value** $E[f(X)] = 50\%$)
- $f(\{I\}) = 0.70$, $\quad f(\{C\}) = 0.30$, $\quad f(\{A\}) = 0.55$
- $f(\{I, C\}) = 0.45$, $\quad f(\{I, A\}) = 0.75$, $\quad f(\{C, A\}) = 0.35$
- $f(\{I, C, A\}) = 0.62$ (Features තුනම ඇතුළත් කළ විට Nimal ගේ අවසාන අනාවැකිය $f(x) = 62\%$)

### 4.2 Income ($I$) සඳහා $\phi_I$ ගණනය කිරීම
$I$ හැර ඉතිරි ලක්ෂණ වන්නේ $\{C, A\}$ ය. එමගින් සෑදිය හැකි උප-කුලක ($S \subseteq \{C, A\}$) හතරක් ($2^2 = 4$) පවතී. $|F|! = 3! = 6$ බව මතක තබා ගන්න:

| Coalition $S$ (Without $I$) | Size $\|S\|$ | Weight $\frac{\|S\|!(3-\|S\|-1)!}{3!}$ | $f_S(x)$ (Without $I$) | $f_{S \cup \{I\}}(x)$ (With $I$) | Marginal Contribution $f_{S \cup \{I\}} - f_S$ | Weighted Contribution |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| $S_1 = \emptyset$ (හිස් කුලකය) | $0$ | $\frac{0! \times 2!}{6} = \frac{2}{6} = \frac{1}{3}$ | $f(\emptyset) = 0.50$ | $f(\{I\}) = 0.70$ | $0.70 - 0.50 = +0.20$ | $\frac{1}{3} \times (+0.20) = +0.0667$ |
| $S_2 = \{C\}$ | $1$ | $\frac{1! \times 1!}{6} = \frac{1}{6}$ | $f(\{C\}) = 0.30$ | $f(\{I, C\}) = 0.45$ | $0.45 - 0.30 = +0.15$ | $\frac{1}{6} \times (+0.15) = +0.0250$ |
| $S_3 = \{A\}$ | $1$ | $\frac{1! \times 1!}{6} = \frac{1}{6}$ | $f(\{A\}) = 0.55$ | $f(\{I, A\}) = 0.75$ | $0.75 - 0.55 = +0.20$ | $\frac{1}{6} \times (+0.20) = +0.0333$ |
| $S_4 = \{C, A\}$ | $2$ | $\frac{2! \times 0!}{6} = \frac{2}{6} = \frac{1}{3}$ | $f(\{C, A\}) = 0.35$ | $f(\{I, C, A\}) = 0.62$ | $0.62 - 0.35 = +0.27$ | $\frac{1}{3} \times (+0.27) = +0.0900$ |

දැන් මේ Weighted Contributions හතර එකතු කරමු:

$$\phi_I = 0.0667 + 0.0250 + 0.0333 + 0.0900 = +0.2150 \quad (+21.5\%)$$

ඒ ආකාරයටම $C$ (Credit Score) සහ $A$ (Age) සඳහාද ගණනය කළ විට:
- $\phi_C = \frac{1}{3}(0.30 - 0.50) + \frac{1}{6}(0.45 - 0.70) + \frac{1}{6}(0.35 - 0.55) + \frac{1}{3}(0.62 - 0.75) = -0.0667 - 0.0417 - 0.0333 - 0.0433 = -0.1850 \quad (-18.5\%)$
- $\phi_A = \frac{1}{3}(0.55 - 0.50) + \frac{1}{6}(0.75 - 0.70) + \frac{1}{6}(0.35 - 0.30) + \frac{1}{3}(0.62 - 0.45) = +0.0167 + 0.0083 + 0.0083 + 0.0567 = +0.0900 \quad (+9.0\%)$

### 4.3 SHAP හි Additivity / Efficiency ගුණාංගය පරීක්ෂා කිරීම!
SHAP හි වඩාත්ම විශිෂ්ට ගණිතමය ලක්ෂණය වන්නේ **Local Accuracy / Efficiency (දේශීය නිරවද්‍යතාවය / එකතුවීමේ ගුණය)** යි. එනම් Base Value එකට සියලුම Shapley Values එකතු කළ විට **හරියටම** අවසාන අනාවැකිය $f(x)$ ලැබේ:

$$f(x) = E[f(X)] + \phi_I + \phi_C + \phi_A$$

$$0.50 + (+0.2150) + (-0.1850) + (+0.0900) = 0.6200 = f(\{I, C, A\}) \quad \checkmark$$

> [!NOTE]
> **🌟 SHAP සතු සුවිශේෂී ගණිතමය නියමයන් 4 (The 4 Shapley Axioms):**
> 1. **Efficiency (Local Accuracy):** සියලුම $\phi_i$ අගයන්ගේ එකතුව හරියටම $f(x) - E[f(X)]$ ට සමාන වේ (LIME හි මෙම ගුණය නැත!).
> 2. **Symmetry (සමමිතිකතාවය):** ලක්ෂණ දෙකක් සෑම උප-කුලකයකදීම එක හා සමාන දායකත්වයක් දක්වයි නම්, ඒ දෙකටම හරියටම සමාන Shapley අගයන් ලැබේ.
> 3. **Dummy / Null Player (ශූන්‍ය ක්‍රීඩක නියමය):** යම් ලක්ෂණයක් කිසිදු අවස්ථාවක අනාවැකිය වෙනස් නොකරයි නම්, එහි Shapley අගය හරියටම $\phi_i = 0$ වේ.
> 4. **Additivity (ආකලනීයතාවය):** ආකෘති දෙකක එකතුවක ($f + f'$) Shapley අගය, ඒ එක් එක් ආකෘතියේ Shapley අගයන්ගේ එකතුවට සමාන වේ ($\phi_i(f + f') = \phi_i(f) + \phi_i(f')$).

---

## 5. Exact Shapley Values සහ LIME මුල සිට Python වලින් ලිවීම (From Scratch Implementation)

පිටතින් Library එකක් Call කරනවාට වඩා, LIME සහ SHAP ඇතුළත වැඩ කරන සූත්‍ර දෙක Pure Python / NumPy වලින්ම ලියා පරීක්ෂා කර බලමු:

```python
import itertools
import math
import numpy as np

# 1. EXACT SHAPLEY VALUES FROM SCRATCH
def compute_exact_shapley(coalition_values, features):
    """
    coalition_values: dict mapping frozenset of features -> model prediction f(S)
    features: list of feature names
    """
    F = set(features)
    n = len(F)
    shapley_vals = {}
    
    for i in features:
        phi_i = 0.0
        remaining = F - {i}
        for r in range(len(remaining) + 1):
            for subset in itertools.combinations(remaining, r):
                S = frozenset(subset)
                S_with_i = frozenset(subset + (i,))
                
                weight = (math.factorial(len(S)) * math.factorial(n - len(S) - 1)) / math.factorial(n)
                marginal = coalition_values[S_with_i] - coalition_values[S]
                phi_i += weight * marginal
        shapley_vals[i] = phi_i
    return shapley_vals

# Nimal's worked example coalitions
coalitions = {
    frozenset(): 0.50,
    frozenset(["I"]): 0.70,
    frozenset(["C"]): 0.30,
    frozenset(["A"]): 0.55,
    frozenset(["I", "C"]): 0.45,
    frozenset(["I", "A"]): 0.75,
    frozenset(["C", "A"]): 0.35,
    frozenset(["I", "C", "A"]): 0.62,
}

phis = compute_exact_shapley(coalitions, ["I", "C", "A"])
print("=== Exact Shapley Values for Nimal ===")
for feat, val in phis.items():
    print(f"  phi_{feat} = {val:+.4f}")
print(f"  Base Value (0.50) + Sum(phi) = {0.50 + sum(phis.values()):.4f} (Matches f(x)=0.62!)")

# 2. LIME LOCAL SURROGATE FROM SCRATCH
def lime_explain_instance(black_box_fn, x, num_samples=1000, kernel_width=0.75):
    np.random.seed(42)
    d = len(x)
    # Generate perturbed samples z' around x
    Z_prime = x + np.random.normal(0, 0.5, size=(num_samples, d))
    # Query black-box f(z')
    y_pred = black_box_fn(Z_prime)
    # Proximity weights pi_x(z')
    distances = np.linalg.norm(Z_prime - x, axis=1)
    weights = np.exp(-(distances ** 2) / (kernel_width ** 2))
    
    # Fit Weighted Linear Regression: (Z^T W Z)^{-1} Z^T W y
    Z_design = np.column_stack([np.ones(num_samples), Z_prime])
    W = np.diag(weights)
    theta = np.linalg.pinv(Z_design.T @ W @ Z_design) @ (Z_design.T @ W @ y_pred)
    return theta[1:]  # Local linear feature weights

# Example non-linear black-box function
black_box = lambda X: 1 / (1 + np.exp(-(0.8 * X[:, 0] - 1.2 * (X[:, 1] ** 2) + 0.5 * X[:, 2])))
x_instance = np.array([1.5, 0.9, -0.5])
lime_weights = lime_explain_instance(black_box, x_instance)
print("\n=== LIME Local Linear Weights at x ===")
for idx, w in enumerate(lime_weights):
    print(f"  Feature {idx+1}: Local Weight = {w:+.4f}")
```

---

## 🛠️ Practical Task / Hands-On Exercise (ප්‍රායෝගික අභ්‍යාසය)

### Scenario / Goal
රෝහලක ICU Triage AI පද්ධතියක් රෝගියෙකුගේ අවදානම් ලකුණු (**Risk Score**) ගණනය කිරීමට ලක්ෂණ 2ක් පමණක් භාවිතා කරයි ($|F| = 2$):
- $O$: **Oxygen Saturation** (ඔක්සිජන් මට්ටම)
- $T$: **Body Temperature** (ශරීර උෂ්ණත්වය)

රෝගියා **Kamal** සඳහා AI ආකෘතියේ Coalition outputs මෙසේය:
- $f(\emptyset) = 0.20$ (Base Risk $= 20\%$)
- $f(\{O\}) = 0.65$
- $f(\{T\}) = 0.35$
- $f(\{O, T\}) = 0.90$ (Kamal ගේ අවසාන Risk Score එක $= 90\%$)

### Step-by-Step Tasks
1. $|F| = 2$ සඳහා Shapley සූත්‍රය භාවිතා කරමින් $\phi_O$ (Oxygen Saturation හි දායකත්වය) සහ $\phi_T$ (Temperature හි දායකත්වය) අතින් සහ Python මගින් ගණනය කරන්න.
2. $O$ සහ $T$ තනි තනිව එකතු වනවාට වඩා දෙකම එකවර තිබෙන විට (**Synergy / Interaction Effect**) අවදානම වැඩි වන්නේ ඇයිදැයි පැහැදිලි කරන්න.
3. Efficiency Axiom එක ($f(\emptyset) + \phi_O + \phi_T = f(\{O, T\})$) සත්‍යාපනය කරන්න.

### Starter Code
```python
# Write your calculation for phi_O and phi_T here
f_empty = 0.20
f_O = 0.65
f_T = 0.35
f_OT = 0.90
```

### Expected Output / Reference Solution
```python
f_empty = 0.20
f_O = 0.65
f_T = 0.35
f_OT = 0.90

# For |F| = 2:
# S = empty (|S|=0): weight = 0! * 1! / 2! = 1/2 = 0.5
# S = {other} (|S|=1): weight = 1! * 0! / 2! = 1/2 = 0.5

phi_O = 0.5 * (f_O - f_empty) + 0.5 * (f_OT - f_T)
phi_T = 0.5 * (f_T - f_empty) + 0.5 * (f_OT - f_O)

print(f"phi_O (Oxygen Saturation) = {phi_O:+.3f} (+50.0%)")
print(f"phi_T (Body Temperature)  = {phi_T:+.3f} (+20.0%)")
print(f"Efficiency Check: {f_empty} + {phi_O:.2f} + {phi_T:.2f} = {f_empty + phi_O + phi_T:.2f} (Matches f(O,T) = 0.90!)")
```

---

## 📝 Summary & Exam Revision Cheat Sheet (විභාග කෙටි සටහන)

| Criterion (නිර්ණායකය) | LIME (Ribeiro et al., 2016) | SHAP (Lundberg & Lee, 2017) |
| :--- | :--- | :--- |
| **Mathematical Basis (ගණිතමය පදනම)** | Local Weighted Linear Surrogate ($\arg\min_g \mathcal{L}(f, g, \pi_x) + \Omega(g)$). | Cooperative Game Theory — Shapley Values ($\phi_i$ across $2^{\|F\|}$ coalitions). |
| **Local Accuracy / Additivity** | **නැත** — Local weights එකතු කළ විට හරියටම $f(x)$ ලැබෙන්නේ නැත. | **ඔව්** — $E[f(X)] + \sum \phi_i = f(x)$ හරියටම සමාන වේ. |
| **Consistency & Stability** | Random Perturbations සහ Kernel Width ($\sigma$) මත රඳා පවතින නිසා අස්ථායී විය හැක. | Game Theory Axioms 4 (Efficiency, Symmetry, Dummy, Additivity) සපුරන එකම ක්‍රමයයි. |
| **Computational Speed (වේගය)** | **වේගවත්ය (Fast)** — තනි ලක්ෂ්‍යයක් වටා සරල රේඛාවක් පමණක් Fit කරයි. | **Exact SHAP මන්දගාමීය ($O(2^{\|F\|})$)** — ප්‍රායෝගිකව KernelSHAP හෝ TreeSHAP භාවිතා කරයි. |
