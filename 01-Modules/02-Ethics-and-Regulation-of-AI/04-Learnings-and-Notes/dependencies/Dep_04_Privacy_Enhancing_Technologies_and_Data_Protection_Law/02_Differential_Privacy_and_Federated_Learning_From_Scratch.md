# Dep 04 - Lesson 02: Differential Privacy & Federated Learning From Scratch (ආන්තරික පෞද්ගලිකත්වය සහ ෆෙඩරේටඩ් ඉගෙනුම මුල සිට සරලව)

> [!TIP]
> **🔗 Bidirectional Module Link (ආපසු ප්‍රධාන පාඩමට):**
> මෙම Zero-to-Hero Dependency පාඩම **CI7522: Ethics and Regulation of AI** පාඨමාලාවේ **Module 03 (Lesson 3.2: Privacy-Enhancing Technologies - PETs)** සඳහා සෘජු ගණිතමය සහ කේතමය පදනම සපයයි:
> - [Lesson 3.2: Privacy Tensions, PETs & Surveillance Case Studies](../../Module_03_Privacy_and_Data_Protection_in_AI/Lesson_3.2_Privacy_Tensions_PETs_and_Surveillance_Case_Studies.md)
> - [01_Anonymisation_Failures_Reidentification_and_k_Anonymity.md](./01_Anonymisation_Failures_Reidentification_and_k_Anonymity.md)
> - [03_GDPR_Article_22_and_Global_Data_Protection_Architecture.md](./03_GDPR_Article_22_and_Global_Data_Protection_Architecture.md)

---

## 1. හැඳින්වීම: ඇයි අපිට නවීන Privacy-Enhancing Technologies (PETs) අවශ්‍ය වන්නේ?

පසුගිය පාඩමෙන් (`01_Anonymisation_Failures_Reidentification_and_k_Anonymity.md`) අපි දැක්කා දත්ත වගුවකින් නම් ගම් ඉවත් කළත්, හෝ $k$-Anonymity දැම්මත්, ප්‍රහාරකයෙකු ළඟ වෙනත් පසුබිම් තොරතුරු (**Auxiliary Background Knowledge**) තිබේ නම් පෞද්ගලිකත්වය බිඳ වැටිය හැකි බව. 

ඊට අමතරව තවත් ප්‍රශ්නයක් තියෙනවා: රෝහල් 100ක හෝ ජංගම දුරකථන මිලියන 10ක තියෙන සංවේදී දත්ත එකම Central Server එකකට එකතු නොකර, අපිට හොඳ AI Model එකක් පුහුණු කරන්න බැරිද?

මේ ප්‍රශ්න දෙකට නවීන පරිගණක විද්‍යාව ලබා දෙන ප්‍රබලතම තාක්ෂණික විසඳුම් දෙක (**Privacy-Enhancing Technologies - PETs**) වන්නේ:
1. **Differential Privacy (ආන්තරික පෞද්ගලිකත්වය)** — Cynthia Dwork et al. (2006): දත්ත ගබඩාවෙන් හෝ AI ආකෘතියෙන් පිටතට දෙන ප්‍රතිඵලවලට ගණිතමය වශයෙන් ක්‍රමාංකනය කළ ඝෝෂාවක් (**Calibrated Mathematical Noise**) එකතු කිරීම මගින් තනි පුද්ගලයෙකුගේ දත්ත එහි තිබුණාද නැද්ද යන්න කිසිවෙකුටත් සොයාගත නොහැකි කිරීම.
2. **Federated Learning (ෆෙඩරේටඩ් ඉගෙනුම)** — McMahan et al. (2017, Google): අමු දත්ත (**Raw Data**) පරිශීලකයාගේ දුරකථනයෙන් හෝ රෝහලෙන් පිටතට නොගෙන, AI ආකෘතිය පමණක් උපාංග වෙත යවා පුහුණු කර **Model Weights / Gradients** පමණක් එකතු කිරීම.

![Differential Privacy and Federated Learning Visual Overview](images/dep_04_pets_kanonymity_dp_federated.png)

---

## 2. Differential Privacy (ආන්තරික පෞද්ගලිකත්වය): කාසියක් උඩ දැමීමෙන් පටන් ගනිමු!

### 2.1 Warner (1965) ගේ Randomized Response (සසම්භාවී ප්‍රතිචාර ක්‍රමය)
Differential Privacy හි ගණිතමය සූත්‍රයට යාමට පෙර, 1965 දී සංඛ්‍යානඥ **Stanley Warner** හඳුන්වා දුන් ඉතාම අපූරු **Randomized Response (සසම්භාවී ප්‍රතිචාර)** ක්‍රමය තේරුම් ගනිමු.

සමාජ විද්‍යාඥයෙකුට පුරවැසියන් 10,000කගෙන් *"ඔබ මේ වසරේ බදු වංචා කර තිබේද?"* යන සංවේදී ප්‍රශ්නය ඇසීමට අවශ්‍ය යැයි සිතන්න. කෙලින්ම ඇසුවොත් කිසිවෙක් ඇත්ත කියන්නේ නැත. ඒ වෙනුවට අපි සෑම පුද්ගලයෙකුටම රහසින් කාසියක් උඩ දමන ලෙස (**Coin Flip**) උපදෙස් දෙමු:

```mermaid
flowchart TD
    Start["Survey Participant Flips Coin_1 Secretly<br/>(රහසින් පළමු කාසිය උඩ දමයි)"] -->|"Heads (50%)<br/>අගය: රුව"| Truth["Answer TRUTHFULLY (Yes / No)<br/>(සත්‍ය පිළිතුර ලබා දෙන්න)"]
    Start -->|"Tails (50%)<br/>අගය: අගය"| Flip2["Flip Coin_2 Secretly<br/>(දෙවන කාසිය උඩ දමන්න)"]
    Flip2 -->|"Heads (25% total)"| AlwaysYes["Answer 'YES'<br/>(සත්‍යය කුමක් වුවත් 'ඔව්' කියන්න)"]
    Flip2 -->|"Tails (25% total)"| AlwaysNo["Answer 'NO'<br/>(සත්‍යය කුමක් වුවත් 'නැහැ' කියන්න)"]
```

**මෙහි ඇති මැජික් එක කුමක්ද?**
1. **Plausible Deniability (ප්‍රතික්ෂේප කිරීමේ නිදහස):** යම් පුද්ගලයෙකු `"YES"` කියා පිළිතුරු දුන්නද, ඔහුට නඩු පැවරිය නොහැක! මන්ද ඔහු `"YES"` කීවේ ඇත්තටම බදු වංචා කළ නිසාද, නැතහොත් කාසියේ `Tails -> Heads` වැටුණු නිසාද යන්න කිසිවෙකුටත් ඔප්පු කළ නොහැක!
2. **Exact Population Recovery (සමස්ත ජනගහනයේ සත්‍ය ප්‍රතිශතය හරියටම සෙවීම):** තනි පුද්ගලයෙකුගේ රහස 100%ක් ආරක්ෂා වුවද, දත්ත එකතු කරන්නාට සමස්ත ජනගහනයේ සත්‍ය බදු වංචාකරුවන්ගේ ප්‍රතිශතය ($p$) හරියටම ගණනය කළ හැකිය!
   - පුද්ගලයන්ගෙන් $50\%$ක් ඇත්ත කියන අතර ($0.50 p$), ඉතිරි $50\%$ දෙනාගෙන් භාගයක් ($25\%$) කාසිය නිසා `"YES"` කියයි:
   $$P(\text{Observed YES}) = 0.50 p + 0.25 \implies \hat{p} = 2 \left( P(\text{Observed YES}) - 0.25 \right)$$
   - උදාහරණයකට 10,000 දෙනාගෙන් 4,000ක් ($40\%$) `"YES"` කීවේ නම්, සත්‍ය ප්‍රතිශතය $\hat{p} = 2(0.40 - 0.25) = 0.30$ (**30%**) වේ!

---

## 3. Cynthia Dwork (2006) ගේ $\epsilon$-Differential Privacy සූත්‍රය

### 3.1 Neighbouring Datasets ($D_1$ සහ $D_2$) පිළිබඳ අදහස
හිතන්න දත්ත කට්ටල දෙකක් තියෙනවා:
- $D_1$: ඔබේ පෞද්ගලික දත්ත පේළිය **ඇතුළත්** රෝහල් දත්ත ගබඩාව.
- $D_2$: ඔබේ දත්ත පේළිය **ඉවත් කළ**, අනෙක් සියලුම දෙනාගේ දත්ත පමණක් ඇති දත්ත ගබඩාව (එනම් $D_1$ සහ $D_2$ වෙනස් වන්නේ හරියටම **එක් පුද්ගලයෙකුගෙන් / 1 record** පමණි!).

සසම්භාවී ඇල්ගොරිදමයක් ($\mathcal{M}$ — Randomized Mechanism) **$\epsilon$-Differential Privacy** සපුරන්නේ නම්, ඔබ දත්ත ගබඩාවේ සිටියත් ($D_1$) නැතත් ($D_2$), එම ඇල්ගොරිදමයෙන් ඕනෑම ප්‍රතිඵලයක් $S$ ලැබීමේ සම්භාවිතාවයන් දෙකෙහි අනුපාතය $e^\epsilon$ ට වඩා වැඩි නොවිය යුතුය:

$$\frac{P\left(\mathcal{M}(D_1) \in S\right)}{P\left(\mathcal{M}(D_2) \in S\right)} \le e^\epsilon$$

(කුඩා $\epsilon$ අගයන් සඳහා $e^\epsilon \approx 1 + \epsilon$ වේ).

**මෙහි සරල සිංහල තේරුම:** ඔබ ඔබේ සංවේදී දත්ත මෙම AI පද්ධතියට ලබා දුන්නත් නොදුන්නත්, පිටත ලෝකයට පෙනෙන ප්‍රතිඵලය වෙනස් වන්නේ නොගිනිය හැකි තරම් කුඩා ප්‍රමාණයකිනි! එබැවින් කිසිදු ප්‍රහාරකයෙකුට ප්‍රතිඵලය දෙස බලා ඔබ දත්ත ගබඩාවේ සිටියාද යන්නවත් දැනගත නොහැක!

### 3.2 Global Sensitivity ($\Delta f$) සහ Laplace Mechanism එක
සාමාන්‍ය ගණිතමය විමසුමකට (Query $f$, උදා: රෝගීන් ගණන Count කිරීම හෝ සාමාන්‍ය වැටුප Average කිරීම) කොපමණ Noise ප්‍රමාණයක් එකතු කළ යුතුද? එය තීරණය වන්නේ සාධක 2ක් මතය:

1. **Global Sensitivity - $\Delta f$ (ගෝලීය සංවේදීතාව):** එක් පුද්ගලයෙකු දත්ත ගබඩාවට එකතු වීමෙන් හෝ ඉවත් වීමෙන් සත්‍ය සූත්‍රයේ අගය $f(D)$ වෙනස් විය හැකි උපරිම ප්‍රමාණය:
   $$\Delta f = \max_{\text{neighbouring } D_1, D_2} \| f(D_1) - f(D_2) \|_1$$
   *(උදා: "HIV රෝගීන් කී දෙනෙක් සිටීද?" යන **Counting Query** එකකට එක් පුද්ගලයෙකු එකතු වීමෙන් අගය වෙනස් විය හැක්කේ උපරිම වශයෙන් $1$ කින් පමණි $\implies \Delta f = 1$).*

2. **Privacy Budget - $\epsilon$ (පෞද්ගලිකත්ව අයවැය / Epsilon):**
   - **කුඩා $\epsilon$ (උදා: $\epsilon = 0.1$):** ඉතා ඉහළ පෞද්ගලිකත්වයක් (**High Privacy**), වැඩි Noise ප්‍රමාණයක් එකතු වේ, දත්තවල නිරවද්‍යතාවය (**Utility**) අඩු වේ.
   - **විශාල $\epsilon$ (උදා: $\epsilon = 5.0$):** අඩු පෞද්ගලිකත්වයක් (**Low Privacy**), ඉතා අඩු Noise ප්‍රමාණයක් එකතු වේ, ඉහළ නිරවද්‍යතාවයක් ලැබේ (ඉහත රූපයේ Panel 2 බලන්න).

**The Laplace Mechanism (ලප්ලාස් යාන්ත්‍රණය):**
Scale පරාමිතිය $b = \frac{\Delta f}{\epsilon}$ වූ **Laplace Distribution (ලප්ලාස් ව්‍යාප්තියෙන්)** ලබාගත් සසම්භාවී Noise අගයක් ($\eta$) සත්‍ය පිළිතුරට එකතු කිරීමෙන් $\epsilon$-Differential Privacy ලබා ගත හැකිය:

$$\mathcal{M}_{\text{Lap}}(D) = f(D) + \text{Lap}\left( b = \frac{\Delta f}{\epsilon} \right), \quad \text{where } p(\eta) = \frac{1}{2b} \exp\left( - \frac{|\eta|}{b} \right)$$

> [!IMPORTANT]
> **📌 Sequential Composition & Privacy Budget Exhaustion (විභාගයට ඉතා වැදගත්):**
> එකම දත්ත ගබඩාවෙන් $\epsilon$-DP සහිතව $k$ වතාවක් ප්‍රශ්න ඇසුවහොත්, මුළු Privacy Budget එක $k \cdot \epsilon$ දක්වා වැය වේ (**Sequential Composition Theorem**). මන්ද ප්‍රහාරකයාට ප්‍රතිඵල $k$ හි සාමාන්‍යය ගැනීමෙන් Noise එක කපා හැරිය හැකි බැවිනි! එබැවින් Privacy Budget එක අවසන් වූ පසු තවදුරටත් Queries වලට ඉඩ නොදිය යුතුය.
> **සැබෑ ලෝකයේ උදාහරණය:** **2020 US Census (ඇමරිකානු ජන සංගණනය)** විසින් පුරවැසියන් මිලියන 330කගේ ජන සංගණන වගු ප්‍රසිද්ධ කිරීමට පෙර ඒවාට Differential Privacy Noise එකතු කරන ලදී.

---

## 4. Federated Learning (ෆෙඩරේටඩ් ඉගෙනුම — McMahan et al., 2017)

### 4.1 Federated Learning ක්‍රියාත්මක වන්නේ කෙසේද? ("Bring the Code to the Data, Not the Data to the Code")
සාම්ප්‍රදායික Machine Learning වලදී රෝහල් 10ක හෝ ස්මාර්ට් ජංගම දුරකථන මිලියන 10ක තියෙන සියලුම ඡායාරූප සහ පණිවිඩ Google හෝ Meta හි Central Cloud Server එකකට Upload කරයි. 

ඊට හාත්පසින්ම වෙනස්ව, 2017 දී Brendan McMahan ඇතුළු පිරිස හඳුන්වා දුන් **Federated Learning (FL)** සහ **Federated Averaging (FedAvg)** ඇල්ගොරිදමය පහත පියවර 4න් ක්‍රියාත්මක වේ (ඉහත රූපයේ Panel 3 බලන්න):

```mermaid
sequenceDiagram
    participant Server as Central Aggregation Server
    participant C1 as Client 1 (Hospital A / Phone 1)
    participant C2 as Client 2 (Hospital B / Phone 2)
    
    Server->>C1: 1. Broadcast Global Model Weights (θ_t)
    Server->>C2: 1. Broadcast Global Model Weights (θ_t)
    Note over C1,C2: 2. Local Training on Private Data D_k<br/>(Raw Data NEVER leaves the device!)<br/>θ_{t+1}^{(k)} = θ_t - η ∇L(θ_t; D_k)
    C1->>Server: 3. Upload Updated Weights θ_{t+1}^{(1)} only
    C2->>Server: 3. Upload Updated Weights θ_{t+1}^{(2)} only
    Note over Server: 4. Federated Averaging (FedAvg):<br/>θ_{t+1} = Σ (n_k / n) θ_{t+1}^{(k)}
```

**FedAvg ගණිතමය සමීකරණය:**
සේවාදායක උපාංග (Clients) $K$ ගණනක් ඇති විට, $k$-වන උපාංගය සතුව දත්ත සාම්පල $n_k$ ප්‍රමාණයක් තිබේ නම් (මුළු දත්ත ගණන $n = \sum_{k=1}^K n_k$), එක් එක් උපාංගය තම පෞද්ගලික දත්ත මත පුහුණු කළ Local Weights $\theta_{t+1}^{(k)}$ වල බර තැබූ සාමාන්‍යය (**Weighted Average**) Central Server එක විසින් ගණනය කරයි:

$$\theta_{t+1} = \sum_{k=1}^{K} \frac{n_k}{n} \, \theta_{t+1}^{(k)}$$

### 4.2 Federated Learning හි සැඟවුණු අවදානම: Gradient Inversion Attacks!
*"අමු දත්ත (Raw Data) දුරකථනයෙන් පිටතට යන්නේ නැති නිසා Federated Learning 100%ක්ම ආරක්ෂිතයි"* කියා සිතුවොත් එයත් වැරදිය!
- **Gradient Inversion / Model Inversion Attacks (Zhu et al., 2019 — "Deep Leakage from Gradients"):** උපාංගයකින් Central Server එකට යවන **Gradients ($\nabla \mathcal{L}$)** හෝ **Weight Updates** දෙස බලා, ගණිතමය ප්‍රතිලෝම ගණනය කිරීමකින් එම උපාංගයේ තිබූ මුල් රෝගියාගේ X-Ray ඡායාරූපය හෝ ටයිප් කළ රහස් පණිවිඩය නැවත ප්‍රතිනිර්මාණය කළ හැකිය!
- **නිවැරදි ආරක්ෂිත විසඳුම (Defense-in-Depth):** සැබෑ ආරක්ෂාව සඳහා **Federated Learning + Local Differential Privacy** (Gradients වලට Noise එකතු කිරීම) **+ Secure Aggregation** (Gradients සංකේතනය කර එකතුව පමණක් Server එකට පෙනෙන සේ සැකසීම) යන තුනම එකට භාවිතා කළ යුතුය!

---

## 5. Python මගින් Randomized Response, Laplace DP, සහ Federated Averaging අනුකරණය කිරීම

```python
import numpy as np

np.random.seed(42)

# ==========================================
# 1. WARNER'S RANDOMIZED RESPONSE SIMULATION
# ==========================================
N = 10000
true_rate = 0.30  # 30% truly have the sensitive attribute
truth = (np.random.rand(N) < true_rate).astype(int)

coin1_heads = np.random.rand(N) < 0.50  # Answer truthfully
coin2_heads = np.random.rand(N) < 0.50  # Random Yes/No if coin1 is tails
observed_yes = np.where(coin1_heads, truth, coin2_heads)

obs_rate = observed_yes.mean()
estimated_true_rate = 2.0 * (obs_rate - 0.25)
print("=== 1. Randomized Response (N=10,000) ===")
print(f"True Rate = {true_rate*100:.1f}% | Observed 'Yes' = {obs_rate*100:.2f}% | Recovered Estimate = {estimated_true_rate*100:.2f}%\n")

# ==========================================
# 2. LAPLACE DIFFERENTIAL PRIVACY MECHANISM
# ==========================================
true_patient_count = 142
delta_f = 1.0  # Counting query global sensitivity = 1

print("=== 2. Laplace Differential Privacy on Hospital Count (True = 142) ===")
for eps in [0.1, 0.5, 1.0, 5.0]:
    scale_b = delta_f / eps
    noise = np.random.laplace(0, scale_b)
    noisy_count = true_patient_count + noise
    print(f"  Epsilon = {eps:3.1f} | Scale b = {scale_b:5.2f} | Added Noise = {noise:+6.2f} | Released DP Count = {noisy_count:6.1f}")

# ==========================================
# 3. FEDERATED AVERAGING (FedAvg) Across 3 Hospitals
# ==========================================
# Suppose 3 hospitals train a linear risk model locally: [w1, w2]
n_samples = np.array([500, 300, 200])  # Hospital A=500, B=300, C=200 patients (Total n=1000)
local_weights = np.array([
    [1.20, -0.80],  # Hospital A local weights
    [1.10, -0.70],  # Hospital B local weights
    [1.40, -0.90]   # Hospital C local weights
])

global_weights = np.sum((n_samples[:, None] / n_samples.sum()) * local_weights, axis=0)
print("\n=== 3. Federated Averaging (FedAvg) Global Model ===")
print(f"Aggregated Global Weights theta_(t+1) = {global_weights} (Zero raw patient rows shared!)")
```

---

## 🛠️ Practical Task / Hands-On Exercise (ප්‍රායෝගික අභ්‍යාසය)

### Scenario / Goal
රෝහලක දියවැඩියා රෝගීන් ගණන (**Counting Query**, $\Delta f = 1$) සෞඛ්‍ය අමාත්‍යාංශයට නිකුත් කිරීමට **Laplace Mechanism** භාවිතා කරයි. සත්‍ය රෝගීන් ගණන $f(D) = 250$ කි.

### Step-by-Step Tasks
1. Privacy Budget එක $\epsilon = 0.25$ නම්, Laplace ව්‍යාප්තියේ Scale පරාමිතිය $b = \frac{\Delta f}{\epsilon}$ සහ එහි **Standard Deviation (සම්මත අපගමනය)** $\sigma = \sqrt{2} \cdot b$ ගණනය කරන්න.
2. Neighboring Dataset $D_2$ හි රෝගීන් ගණන $249$ නම්, $\epsilon = 0.25$ යටතේ $D_1$ සහ $D_2$ අතර සම්භාවිතා අනුපාතයේ උපරිම සීමාව $e^\epsilon$ කීයද?
3. රෝහල විසින් $\epsilon = 0.25$ බැගින් වූ Queries 6ක් එකම දත්ත කට්ටලය මත ක්‍රියාත්මක කළහොත්, Sequential Composition අනුව වැය වන මුළු Privacy Budget ($\epsilon_{\text{total}}$) අගය කීයද?

### Starter Code
```python
import numpy as np

delta_f = 1.0
eps = 0.25
# TODO: Calculate scale b, std_dev, max probability ratio exp(eps), and 6-query total epsilon
```

### Expected Output / Reference Solution
```python
import numpy as np

delta_f = 1.0
eps = 0.25

b = delta_f / eps
std_dev = np.sqrt(2) * b
max_prob_ratio = np.exp(eps)
total_eps_6_queries = 6 * eps

print(f"1. Laplace Scale Parameter (b) = {b:.2f} | Standard Deviation = {std_dev:.2f}")
print(f"2. Max Probability Ratio e^eps = {max_prob_ratio:.4f}")
print(f"3. Total Privacy Budget after 6 queries = {total_eps_6_queries:.2f}")
```

---

## 📝 Summary & Exam Revision Cheat Sheet (විභාග කෙටි සටහන)

| Technology / Concept | Core Mathematical Formula (මූලික සූත්‍රය) | What It Protects & Remaining Limits (ආරක්ෂාව සහ සීමාවන්) |
| :--- | :--- | :--- |
| **Randomized Response (Warner, 1965)** | $\hat{p} = 2(P(\text{Yes}) - 0.25)$ | Local DP — දත්ත එකතු කරන්නාට පවා තනි පුද්ගලයාගේ සත්‍ය පිළිතුර දැනගත නොහැක (**Plausible Deniability**). |
| **$\epsilon$-Differential Privacy (Dwork, 2006)** | $\frac{P(\mathcal{M}(D_1) \in S)}{P(\mathcal{M}(D_2) \in S)} \le e^\epsilon$ | තනි පුද්ගලයෙකු දත්ත ගබඩාවේ සිටියාද යන්න ප්‍රතිඵලයෙන් හෙළි වීම වළක්වයි. අවාසිය: **Privacy–Utility Trade-off** සහ Budget Exhaustion. |
| **Laplace Mechanism** | $f(D) + \text{Lap}\left(\frac{\Delta f}{\epsilon}\right)$ | $\Delta f$ වැඩි වන විට හෝ $\epsilon$ අඩු වන විට වැඩි Noise ප්‍රමාණයක් එකතු කරයි. |
| **Federated Learning (McMahan, 2017)** | $\theta_{t+1} = \sum_{k=1}^K \frac{n_k}{n} \theta_{t+1}^{(k)}$ | අමු දත්ත (Raw Data) උපාංගයෙන් පිටතට යාම වළක්වයි. අවදානම: **Gradient Inversion Attacks** නිසා DP සහ Secure Aggregation සමඟ ඒකාබද්ධ කළ යුතුය. |
