# 13: Dataset Download Sources (official, mirrors, torrents, Google Drive)

**Searched:** 30 Nov 2026. Companion to [12_Dataset_Selection.md](12_Dataset_Selection.md).

---

## 1. Summary of what was found

- **Torrents:** the only relevant datasets found on **Academic Torrents** (the legitimate research-data torrent tracker) are the **Amazon Reviews** sets. None of the core datasets (Starbucks, Online Retail II, X5, Complete Journey, Open Bandit, Olist, RetailRocket, Criteo) had a torrent listing in these searches.
- **Google Drive:** no stable, official Google Drive copy was found for any core dataset. The Drive links that appear in blog posts and notebooks are personal re-uploads. They can be changed, truncated or removed, and they are hard to cite.
- **You don't need either.** All core datasets are small enough (from a few MB to about 1 GB) to download directly from the official source, a Python loader or Kaggle. Direct sources are also what you should **cite in the thesis** for reproducibility.

---

## 2. Download table (best source first)

| Dataset | Size (approx.) | Best source | Alternative / mirror | Torrent | Google Drive |
|---|---|---|---|---|---|
| **Starbucks Rewards offers** (portfolio.json, profile.json, transcript.json) | ~30–40 MB | Udacity DSND capstone workspace (official) | GitHub repos that include the `data/` folder: [jordilucas16/starbucks_capstone_project](https://github.com/jordilucas16/starbucks_capstone_project), [ShahedAlMashni/Starbucks-data-analysis](https://github.com/ShahedAlMashni/Starbucks-data-analysis), [sukruta230901/Starbucks-Capstone-Challenge](https://github.com/sukruta230901/Starbucks-Capstone-Challenge) (zipped JSON), [nancyDoss/StarBucks_CapStone](https://github.com/nancyDoss/StarBucks_CapStone); Kaggle mirrors (search "Starbucks app customer reward program") | ✗ none found | ✗ none official |
| **UCI Online Retail II** | ~45 MB (xlsx) | https://archive.ics.uci.edu/dataset/502/online+retail+ii (download button) | Kaggle mirrors (CSV versions); older v1: https://archive.ics.uci.edu/dataset/352/online+retail | ✗ | ✗ |
| **X5 RetailHero Uplift** | ~1 GB unzipped (45.8M purchase rows) | `from sklift.datasets import fetch_x5` ([docs](https://scikit-uplift.readthedocs.io/en/latest/api/datasets/fetch_x5.html)) | Hugging Face: https://huggingface.co/datasets/dllllb/retailhero-uplift ; ODS competition page: https://ods.ai/competitions/x5-retailhero-uplift-modeling/data | ✗ | ✗ |
| **Hillstrom email** | ~4 MB | `from sklift.datasets import fetch_hillstrom` | MineThatData blog (2008) | ✗ | ✗ |
| **The Complete Journey** (84.51° / dunnhumby) | ~150 MB | R: `install.packages("completejourney")` then `get_transactions()` ([guide](https://cran.r-project.org/web/packages/completejourney/vignettes/completejourney.html)) | dunnhumby "Source Files" page (registration); Python port https://github.com/cunningjames/completejourney_py is a **simulated subset**, so don't use it as the real data | ✗ | ✗ |
| **Open Bandit Dataset** (full) | several GB | https://research.zozo.com/data.html (CC BY 4.0) | Small sample (10k rows per policy/campaign) inside `pip install obp`, and https://github.com/st-tech/zr-obp/tree/master/obd | ✗ | ✗ (the paper says the full set is only on ZOZO's site) |
| **Bitext customer support** | ~20 MB | https://huggingface.co/datasets/bitext/Bitext-customer-support-llm-chatbot-training-dataset | GitHub: https://github.com/bitext/customer-support-llm-chatbot-training-dataset | ✗ | ✗ |
| **Sinhala–English code-mixed** | small | https://huggingface.co/datasets/NLPC-UOM/Sinhala-English-Code-Mixed-Code-Switched-Dataset | NLPC-UOM GitHub | ✗ | ✗ |
| **Sinhala sentiment** | small | https://huggingface.co/datasets/DGurgurov/sinhala_sa ; https://huggingface.co/datasets/NLPC-UOM/Sentiment-tagger | — | ✗ | ✗ |
| **Febrl 1–4** | < 1 MB | `import recordlinkage.datasets as d; d.load_febrl4()` ([docs](https://recordlinkage.readthedocs.io/en/stable/ref-datasets.html)) | Splink built-in datasets (`splink.datasets`) | ✗ | ✗ |
| **Olist** | ~45 MB | https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce | GitHub mirrors (e.g. [spdrio](https://github.com/spdrio/Brazilian-E-Commerce-Public-Dataset-by-Olist)) | ✗ | ✗ |
| **RetailRocket** | ~300 MB | https://www.kaggle.com/datasets/retailrocket/ecommerce-dataset | TIB catalogue: https://service.tib.eu/ldmservice/dataset/retailrocket | ✗ | ✗ |
| **Instacart** (optional, 3M orders) | ~200 MB | https://www.kaggle.com/c/instacart-market-basket-analysis/data | S3 mirror listed by beta-recsys: `https://s3.amazonaws.com/instacart-datasets/instacart_online_grocery_shopping_2017_05_01.tar.gz` (⚠️ may be dead) | ✗ | ✗ |
| **Taobao User Behavior** (optional, ~100M events) | ~3.5 GB | Tianchi dataId=649 (Alibaba Cloud login) | TIB catalogue entry | ✗ | ✗ |
| **Criteo Uplift v2** | ~300 MB gz | `from sklift.datasets import fetch_criteo` ([docs](https://scikit-uplift.readthedocs.io/en/latest/api/datasets/fetch_criteo.html)) | Criteo AI Lab site | ✗ | ✗ |
| **Criteo Attribution** | ~600 MB | https://huggingface.co/datasets/criteo/criteo-attribution-dataset | Criteo AI Lab: https://ailab.criteo.com/?p=649 | ✗ | ✗ |
| **Amazon Reviews** (optional: product text and review-based embeddings) | 0.7–1.5 GB | McAuley Lab (UCSD): https://jmcauley.ucsd.edu/data/amazon/ (2014/2018); Amazon Reviews 2023: https://amazon-reviews-2023.github.io | — | ✅ **Academic Torrents:** *Amazon reviews – Full* (34.7M reviews, Zhang et al. 2015): https://academictorrents.com/details/66ddbb6d5f49aa6c36a01ca5e814f1beef00b5b7 ; *Amazon reviews – Polarity* (688 MB): https://academictorrents.com/details/db0cd5603a0d154ec3dcfc6ff7862d47d3884b83 | ✗ |
| **Amazon purchase histories** (optional, 5,027 US consumers, 1.8M purchases, 2018–22, with consent) | — | *Scientific Data* (2024) paper: https://link.springer.com/article/10.1038/s41597-024-03329-6 (data link inside) | — | ✗ | ✗ |

---

## 3. One-shot download commands

Run these from a dedicated data folder, not from your code folder.

```bash
mkdir -p data/raw && cd data/raw

# --- Kaggle CLI (needs ~/.kaggle/kaggle.json API token from your Kaggle account) ---
pip install kaggle
kaggle datasets download -d olistbr/brazilian-ecommerce      --unzip -p olist
kaggle datasets download -d retailrocket/ecommerce-dataset   --unzip -p retailrocket
# kaggle competitions download -c instacart-market-basket-analysis -p instacart   # must accept rules on the website first

# --- UCI Online Retail II ---
# Use the "Download" button on https://archive.ics.uci.edu/dataset/502/online+retail+ii
# (or: pip install ucimlrepo  →  from ucimlrepo import fetch_ucirepo; fetch_ucirepo(id=502))

# --- Starbucks (from a GitHub mirror; check the files match the Udacity schema) ---
git clone --depth 1 https://github.com/jordilucas16/starbucks_capstone_project starbucks_src
```

```python
# --- Python loaders (pip install scikit-uplift recordlinkage datasets obp) ---
from sklift.datasets import fetch_x5, fetch_hillstrom, fetch_criteo
x5 = fetch_x5()                 # clients, products, purchases, train (treatment_flg, target)
hill = fetch_hillstrom()        # email RCT
# crit = fetch_criteo(percent10=True)   # optional, large

import recordlinkage.datasets as rld
dfA, dfB, true_links = rld.load_febrl4(return_links=True)

from datasets import load_dataset
bitext = load_dataset("bitext/Bitext-customer-support-llm-chatbot-training-dataset")
si_cm  = load_dataset("NLPC-UOM/Sinhala-English-Code-Mixed-Code-Switched-Dataset")

from obp.dataset import OpenBanditDataset
obd = OpenBanditDataset(behavior_policy="random", campaign="all")   # small sample; full set from research.zozo.com
```

```r
# --- The Complete Journey (R) ---
install.packages("completejourney")
library(completejourney)
tx <- get_transactions()      # full transactions (downloaded on first call)
campaigns; coupons; coupon_redemptions; demographics; products
```

---

## 4. Rules for using mirrors, torrents and Drive links

1. **Cite the original source**, not the mirror (e.g. "Chen, D. (2019) Online Retail II, UCI ML Repository", not "a Google Drive link").
2. **Check integrity:** compare row counts with the official figures (Online Retail II: 1,067,371 rows; Febrl4: 5,000 + 5,000; Bitext: 26,872). Record a SHA-256 of each file in your data log: `sha256sum file > file.sha256`.
3. **Check the licence** on the official page (Kaggle "License" tab, UCI CC BY 4.0, Open Bandit CC BY 4.0, Bitext CDLA-Sharing-1.0, Olist believed CC BY-NC-SA 4.0). Non-commercial terms are fine for an MSc but matter if the live system is commercial.
4. **Only use Academic Torrents** for torrents. It is the research tracker and its listings name the originating paper. Avoid general torrent sites: files may be modified, or may carry malware in archives.
5. **Handle unknown Drive or GitHub archives safely:** extract them into their own empty folder, open CSV/JSON as *data* only, and never run scripts bundled inside.
6. **Keep a data-provenance table** in the thesis appendix with: dataset, version/date, source URL, licence, checksum and preprocessing steps.
