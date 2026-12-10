# QuickCart Market Basket Analysis (Minor Project 8)

![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python&logoColor=white)
![Algorithm](https://img.shields.io/badge/Unsupervised%20ML-Apriori%20%7C%20FP--Growth-2a6f7f)
![Rules Mined](https://img.shields.io/badge/Association%20Rules-980%20Mined%20%7C%2042%20Actionable-2f855a)
![Status](https://img.shields.io/badge/Steps%203--5-Completed-brightgreen)

**Unlox Academy — Data Analytics & Data Science (DADS) Minor Project 8**  
Unsupervised association rule mining across QuickCart's 60-SKU catalog (5,000 baskets, 12 dark stores, November 2026) to drive **dark-store shelf adjacency**, **priced bundle deals**, **checkout cross-sell prompts**, and **inventory-safe rollout planning**.

---

## Evaluator Note: Data Availability & Scope Transparency

> The **Download Dataset** link on Page 7 of the project specification currently links to `frequent_itemsets.csv` (the 256 pre-computed frequent itemsets at `min_support = 0.02`) rather than the raw transaction log `quickcart_basket_transactions.csv` (26,878 rows). A request has been raised with Unlox Support for the missing raw CSV.

To deliver a complete, reproducible submission under this constraint:
* **Steps 1 & 2 (Plug-and-Play Ready):** `QuickCart_Market_Basket_Analysis.ipynb` automatically detects `quickcart_basket_transactions.csv` if placed in the project root, runs `TransactionEncoder` long-to-wide reshaping, verifies basket-size EDA, and benchmarks `apriori()` vs. `fpgrowth()` runtime. When the raw file is absent, it gracefully falls back to `frequent_itemsets.csv` so the notebook executes end-to-end with zero errors.
* **Steps 3 & 4 (100% Completed):** Mined all **980 association rules** (`lift >= 1.0`), filtered **42 actionable rules** (`support > 5%`, `lift > 2.0`), verified all **6 planted patterns** plus a discovered **3-item Thali Triad**, diagnosed the **Compound High-Lift Trap**, validated the **Control Check**, and built MRP-priced bundle and merchandising strategies using `dim_skus.csv`.
* **Bonus Step 5 (Cross-Dataset Operational Audit):** Connected the **13 core combo SKUs** to QuickCart's shared October 2026 operational star schema (`fact_inventory_daily.csv`, `dim_stores.csv`, `dim_suppliers.csv`, `dim_events.csv`) to flag stockout bottlenecks and rank Wave-1 dark-store pilots.

---

## Repository Structure

```text
├── README.md                                   # Project documentation & findings summary
├── QuickCart_Market_Basket_Analysis.ipynb      # End-to-end Jupyter notebook (Steps 1–5)
├── QuickCart_MBA_Project_Report.docx           # Formatted executive submission report
├── QuickCart_MBA_Submission_Workbook.xlsx      # 7-sheet Excel workbook with bundle pricing & charts
├── QuickCart_MBA_Association_Rules_980.csv     # Complete generated rules export (980 rules)
├── data/                                       # Input CSV datasets
│   ├── frequent_itemsets.csv                   # 256 frequent itemsets (min_support = 0.02)
│   ├── dim_skus.csv                            # 60-SKU catalog (MRP, shelf life, perishability)
│   ├── fact_inventory_daily.csv                # 21,600 daily store × SKU inventory records (Oct 2026)
│   ├── dim_stores.csv                          # 12 dark stores metadata (ST01–ST12)
│   ├── dim_suppliers.csv                       # 15 suppliers (reliability & lead times)
│   ├── dim_events.csv                          # 30-day festival/event calendar
│   └── quickcart_basket_transactions.csv       # (Optional/Pending) Drop here to run Steps 1–2 live
└── images/                                     # Exported analysis visualizations
    ├── mba_core_patterns.png                   # Support, Confidence & Lift across core patterns
    ├── mba_support_vs_lift.png                 # Actionable Zone vs. Compound High-Lift Trap
    └── mba_operational_stockout_audit.png      # Stockout risk & lost revenue on 13 core combo SKUs
```

---

## Locked Sanity Check Verification

| Verification Metric | Project Spec Target | Observed Output | Status |
| :--- | :---: | :---: | :---: |
| Frequent Itemsets (`min_support = 0.02`) | 256 (`60 / 78 / 86 / 30 / 2`) | 256 (`60 / 78 / 86 / 30 / 2`) | Exact Match |
| Association Rules (`min_lift >= 1.0`) | 980 | 980 | Exact Match |
| Top Single-Item Supports | White Bread `25.46%` · Toned Milk `25.40%` | White Bread `25.46%` · Toned Milk `25.40%` | Exact Match |
| Actionable Rules (`support > 5%`, `lift > 2`) | High-volume core rules | 42 total (`16` one-to-one, `26` multi-item) | Verified |
| Planted Patterns Verified | 6 planted pairs | All 6 exact + 3-item Thali Triad | Exact Match |
| Compound High-Lift Trap | Lift `~26.8` at `~2%` support | Lift `26.85×` at `2.06%` support (`~103` baskets) | Verified |
| Control Check (`Banana 1kg → Shampoo 340ml`) | Absent (`< 2%` support) | Absent (`0.36%` expected under independence) | Verified |
| Raw Reshape & Apriori/FP-Growth Timing | 26,878 rows / 5,000 orders | Code ready in `.ipynb` (pending raw CSV) | Pending File |

---

## Key Findings

### 1. Core Planted Patterns & Discovered Thali Staples Triad

Filtering the 980 rules to `support > 5%` and `lift > 2.0` surfaces all 6 planted co-purchase patterns and reveals that **Thali Staples** operates as a full **3-item triad** (`Basmati Rice 5kg`, `Toor Dal 1kg`, and `Cooking Oil 1L`):

| Pattern | Rule (`A → B`) | Support (~Baskets) | Conf (`A→B`) | Conf (`B→A`) | Lift | Combined MRP | 10% Bundle |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Breakfast Combo\*** | Toned Milk 1L → White Bread 400g | 23.84% (1,192) | 93.86% | 93.64% | 3.69× | ₹268.84 | ₹242 |
| **Snack-Drink\*** | Potato Chips 90g → Cola 750ml | 19.74% (987) | 90.38% | 91.22% | 4.18× | ₹287.78 | ₹259 |
| **Thali (Bonus 1)** | Cooking Oil 1L → Toor Dal 1kg | 15.44% (772) | 77.35% | 74.66% | 3.74× | ₹361.15 | ₹325 |
| **Thali Staples\*** | Basmati Rice 5kg → Toor Dal 1kg | 15.34% (767) | 77.40% | 74.18% | 3.74× | ₹317.99 | ₹286 |
| **Tea-Time\*** | Instant Coffee 100g → Choco Cookies 150g | 15.20% (760) | 85.88% | 85.59% | 4.84× | ₹270.65 | ₹244 |
| **Ghar Breakfast\*** | Ghee 500ml → Poha 500g | 14.68% (734) | 86.05% | 86.45% | 5.07× | ₹216.95 | ₹195 |
| **Thali (Bonus 2)** | Basmati Rice 5kg → Cooking Oil 1L | 14.62% (731) | 73.76% | 73.25% | 3.70× | ₹485.62 | ₹437 |
| **Personal Care\*** | Hand Sanitizer 200ml → Face Wash 100ml | 13.18% (659) | 79.30% | 83.95% | 5.05× | ₹327.59 | ₹295 |
| **Thali 3-Item Triad** | Basmati Rice + Cooking Oil → Toor Dal | 10.98% (549) | 75.10% | 53.09% | 3.63× | ₹582.38 | ₹524 |

### 2. Diagnostic Insights: Compound High-Lift Trap & Control Check
* **Why Lift Alone Misleads:** **112 rules** exceed `lift > 10×`, peaking at **26.85×** for `{Hand Sanitizer 200ml, Instant Coffee 100g} → {Choco Cookies 150g, Face Wash 100ml}`. Every one of these is a `2 → 2` overlap formed when two separate planted pairs happen to co-occur in just **2.06%–3.5% of baskets** (~103–175 orders). Jointly filtering on `support > 5%` eliminates these low-volume artifacts.
* **Control Check Proof:** `Banana 1kg` (6.00% support) and `Shampoo 340ml` (6.04% support) have an expected independent co-occurrence of **0.36%** (~18 baskets) and never appear in any 2+ itemset at `min_support = 0.02`, confirming real behavioral signal.

---

## Commercial & Operational Recommendations

### Merchandising Strategy (Step 4)
1. **Cross-Category Dark-Store Adjacency:** Four of the six core patterns span different departments. Co-locate **White Bread 400g** beside the **Toned Milk 1L** chiller (23.84% of orders), **Potato Chips 90g** beside **Cola 750ml** (19.74%), **Poha 500g** beside **Ghee 500ml**, and **Choco Cookies 150g** beside **Instant Coffee 100g** to cut picker walking distance.
2. **Perishability-Aware Bundling:**
   * **Physical Pre-Packs (Long Shelf Life, 98–528 days):** *Thali Essentials Pack* (₹524), *Movie Night Combo* (₹259), *Tea-Time Break* (₹244), and *Personal Care Duo* (₹295).
   * **Virtual App-Only Bundles (Perishable, 1–8 days):** *Morning Essentials* (₹242) and *Ghar Breakfast* (₹195).
3. **Asymmetric High-AOV Checkout Prompts:**
   * `Hand Sanitizer 200ml (₹49)` → prompt `Face Wash 100ml (₹278)` (79.3% conf, 5.05× lift)
   * `Poha 500g (₹43)` → prompt `Ghee 500ml (₹174)` (86.5% conf, 5.07× lift)
   * `Choco Cookies 150g (₹80)` → prompt `Instant Coffee 100g (₹191)` (85.6% conf, 4.84× lift)

### Bonus Cross-Dataset Operational Audit (Step 5)
Auditing October 2026 inventory across the **13 core combo SKUs** revealed **₹2,37,299 in lost revenue** (out of ₹82.45L realized):
* **Critical Bundle Bottlenecks:** `White Bread 400g` (56.1% non-safe store-days, 25.0% Imminent, 1-day shelf life, 0.63 supplier reliability, ₹60.8k lost) caps *Breakfast Combo* co-availability at **36.39% Safe**; `Instant Coffee 100g` (52.5% non-safe, 5-day lead time, ₹28.5k lost) constrains *Tea-Time Break*; `Cola 750ml` (₹48.7k lost) and `Potato Chips 90g` (₹29.8k lost) drive ₹78.5k in missed *Snack-Drink* sales.
* **Festival Surge Pre-Build:** Festival weeks more than double daily core-SKU demand (**11.89 → 26.78** units/day) and nearly triple Imminent stockouts (**8.12% → 23.06%**). Pre-pack non-perishable bundles 7 days ahead.
* **Wave-1 Rollout Stores:** Pilot shelf layouts and pre-packed combos first at **ST03 (Bengaluru)**, **ST01 (Mumbai)**, **ST04 (Bengaluru)**, and **ST06 (Delhi)**—together generating **₹49.54L (60.1%)** of core combo revenue.

---

## How to Run Locally or in Google Colab

### 1. Clone the Repository & Install Dependencies
```bash
git clone [https://github.com/](https://github.com/)<your-username>/<your-repo-name>.git
cd <your-repo-name>
pip install pandas numpy matplotlib seaborn mlxtend openpyxl jupyter
```

### 2. Run the Notebook
```bash
jupyter notebook QuickCart_Market_Basket_Analysis.ipynb
```
* **With existing files:** Ensure `frequent_itemsets.csv`, `dim_skus.csv`, `fact_inventory_daily.csv`, `dim_stores.csv`, and `dim_suppliers.csv` are in the notebook directory and click **Run All**.
* **Once `quickcart_basket_transactions.csv` is available:** Place it in the same directory and re-run—Steps 1 & 2 (one-hot encoding + Apriori vs. FP-Growth timing benchmark) will trigger automatically.

---

## Tech Stack
* **Languages & Libraries:** Python 3, `pandas`, `numpy`, `mlxtend` (with exact pure-Python fallback), `matplotlib`, `seaborn`, `openpyxl`
* **Techniques:** Apriori, FP-Growth, Association Rule Mining (Support, Confidence, Lift, Leverage, Conviction), Inventory Co-Availability & Stockout Risk Analysis
