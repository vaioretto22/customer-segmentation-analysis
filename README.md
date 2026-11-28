# Customer Segmentation & Product Ownership — Business Insights Report

> **Dataset & Case Study Attribution:** Based on the **FundFusion** customer segmentation dataset provided by **MySkill** (`clustering_data.csv`, 28,129 records), analyzed for educational and portfolio purposes.

## 1. Executive Summary
FundFusion lacks a targeted product-offering strategy aligned with customer demographics and financial profiles across its **28,129-customer portfolio** (representing **7,005.37 Billion IDR** in total relationship assets and an average of **3.16 products per customer**).

By auditing and improving upon the baseline clustering pipeline (`01_Original_Clustering.ipynb`), our enhanced segmentation framework (`02_Additional_Analysis.ipynb`) recovers **100% of the customer base** and uncovers **four distinct demographic-financial segments** with sharp, statistically validated differences in product adoption. These findings unlock concrete cross-selling opportunities—most notably **~2,080 married borrowers lacking savings accounts** and **~5,459 mid-income single savers under-penetrated in housing loans**.

---

## 2. Methodology Evolution: Baseline (`01_Original_Clustering`) vs. Improved Model (`02_Additional_Analysis`)

| Dimension | Baseline (`01_Original_Clustering.ipynb`) | Improved Pipeline (`02_Additional_Analysis.ipynb`) |
|-----------|-------------------------------------------|--------------------------------------------------|
| **Sample Coverage** | **8,653 rows (30.76%)** — `dropna()` deleted 100% of `Janda/Duda`, `z < 3` dropped 380 rows, and channel filter excluded non-Telemarketing users. | **28,129 rows (100.00%)** — retains all 4 acquisition channels and preserves the 4,045 `Janda/Duda` customers via benchmarked `Usia` imputation. |
| **Feature Scaling** | `Usia` (20–70) & `Jumlah_Anak` (0–4) were left **unscaled** next to 0/1 one-hot dummies. | **All** clustering inputs are standardized (`StandardScaler`) and collinear product totals are separated. |
| **Cluster Quality** | Artificial age slicing (`20–37`, `38–51`, `52–70`) with flat product rates (~59–60% `Deposito`, ~31–34% `Kartu Kredit`); K-Medoids (`k=3`) produced an empty cluster (`Silhouette = 0.0049`). | Clear multivariate separation across life-stage and financial profiles with substantial, statistically significant product penetration spreads. |
| **Reporting Integrity** | Group 2 categorical profiling cells mistakenly filtered cluster `== 1`. | Automated, verified profiling masks + Chi-Square & Cramér's V validation. |

---

## 3. Customer Segment Profiles (`Cluster_DemoFin`, $k = 4$)

Summary metrics sourced from `outputs/cluster_summary.csv`:

| Cluster & Label | Customers | Share | Avg Age | Avg Children | Avg Annual Income | Avg Balance (M) | Total Assets (B) | Avg Products |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| **C0: Mid-Age Single (Mid-Income)** | 8,168 | 29.04% | 39.57 | 0.00 | 420.64 | 242.34 | 1,979.47 | 2.92 |
| **C1: Mid-Age Married (Mid-Income)** | 11,839 | 42.09% | 42.08 | 1.99 | 429.38 | 257.54 | 3,049.03 | 3.38 |
| **C2: Mature Divorced (Mid-Income)** | 4,077 | 14.49% | 50.23 | 2.00 | 426.27 | 239.35 | 975.83 | 3.02 |
| **C3: Unrecorded-Age Widowed (Lower-Income)** | 4,045 | 14.38% | *35.98\** | 1.20 | 289.65 | 247.48 | 1,001.04 | 3.11 |
| **Total / Portfolio Average** | **28,129** | **100.00%** | **42.61\*\*** | **1.30** | **406.30** | **249.04** | **7,005.37** | **3.16** |

*\*Note on C3 (`Janda/Duda`): 100.0% of `Usia` values are unrecorded in the raw data (`Missing_Age_Pct = 100.0%`). The `35.98` figure reflects regression imputation driven by lower `Pendapatan_Tahunan` (289.65); in BI reporting, this segment is transparently tagged as `Age_Group = "Not Recorded"`.*  
*\*\*Portfolio mean `42.61` is computed across the 24,084 customers with observed `Usia`.*

---

## 4. Product Ownership Patterns & Cross-Sell Gaps

| Segment | `Tabungan` | `Deposito` | `Kartu Kredit` | `Kredit Rumah` | `Kredit Kendaraan` | `Kredit Dana Tunai` |
|---|---:|---:|---:|---:|---:|---:|
| **C0: Mid-Age Single** | **100.00%** | 59.61% | 33.34% | **33.17%** *(Low)* | 16.07% | 49.96% |
| **C1: Mid-Age Married** | **82.43%** *(Gap)* | 60.55% | 32.95% | **79.70%** *(Peak)* | 16.44% | **66.15%** *(Peak)* |
| **C2: Mature Divorced** | **100.00%** | 60.76% | 33.73% | 50.97% | 17.27% | **38.97%** *(Low)* |
| **C3: Unrecorded-Age Widowed** | **100.00%** | **60.99%** | 33.79% | 59.73% | 16.12% | 40.17% |
| **Portfolio Average** | **92.61%** | **60.37%** | **33.30%** | **59.15%** | **16.41%** | **53.78%** |

### Key Analytical Takeaways
1. **`Kredit_Rumah` & `Kredit_Dana_Tunai` show the strongest segment differentiation:**
   - Housing loan penetration jumps **+46.53 percentage points** from Single (`33.17%`) to Married (`79.70%`).
   - Cash loan penetration drops **-27.18 percentage points** from Married (`66.15%`) to Divorced (`38.97%`).
2. **Core Savings Gap in the Largest & Wealthiest Segment (`C1: Married`):**
   - Despite holding the highest total assets (**3,049.03B**, or **43.5% of total bank assets**) and highest product count (**3.38**), **17.57% (~2,080 customers)** in C1 do **not** hold a `Produk_Tabungan` account—whereas all other segments are at **100.0%**.
3. **Resilient Asset Base in the Newly Recovered `C3: Widowed` Segment:**
   - Although `C3` earns **~32% less annual income** (`289.65` vs. `420–429`), their average asset balance (**247.48M**) ranks **second highest** overall and their `Deposito` adoption (**60.99%**) is the highest of all segments.
4. **Universal Under-Penetration in `Kartu_Kredit` (~33%) & `Kredit_Kendaraan` (~16%):**
   - Both products show low, uniform penetration across all segments, indicating an untapped portfolio-wide cross-sell opportunity rather than a segment-specific bottleneck.

---

## 5. Actionable Marketing & Cross-Sell Strategy

| Target Segment | Priority Cross-Sell Products | Recommended Value Proposition & Channel Approach |
|---|---|---|
| **C1: Mid-Age Married (11,839 \| 42.09%)** | 1. **`Produk_Tabungan`** *(~2,080 unbanked savers)*<br>2. **`Kredit_Kendaraan`** & **`Kartu_Kredit`** | • Bundle a fee-waived `Tabungan` payroll/auto-debit account directly with existing `Kredit_Rumah` & `Dana_Tunai` installment flows to capture deposit stickiness.<br>• Introduce family-tier `Kartu_Kredit` cashback (groceries/education) and family vehicle financing. |
| **C0: Mid-Age Single (8,168 \| 29.04%)** | 1. **`Produk_Kredit_Rumah`** *(~5,459 prospects)*<br>2. **`Produk_Kartu_Kredit`** | • Despite earning `420.64` (comparable to Married customers), 66.83% lack a mortgage. Launch pre-approved first-home KPR campaigns with flexible DP tiers.<br>• Pair digital lifestyle `Kartu_Kredit` offers via `Aplikasi Digital` & `Internet Banking`. |
| **C2: Mature Divorced (4,077 \| 14.49%)** | 1. **`Produk_Kredit_Dana_Tunai`** *(~2,488 prospects)*<br>2. **`Produk_Deposito`** | • At average age `50.23` with `2.00` dependents and strong income (`426.27`), position flexible `Dana_Tunai` education/renovation facilities alongside wealth-building `Deposito` laddering via `Cabang` and `Telemarketing`. |
| **C3: Unrecorded-Age Widowed (4,045 \| 14.38%)** | 1. **`Produk_Deposito`** *(Retention & Top-up)*<br>2. **Low-installment liquidity** | • Avoid pushing high-income debt products (`Pendapatan_Tahunan = 289.65`).<br>• Protect their **1,001.04B** asset pool with preferential `Deposito` renewal rates, safe-yield bundles, and dedicated relationship-manager outreach. |

---

## 6. Limitations & Recommended Next Steps
1. **Non-Unique Customer ID (`GCIF`):** Because `GCIF` exhibits 100% profile inconsistency across repeated occurrences, longitudinal tracking of individual customer journeys is limited. Data engineering governance is recommended to enforce a true single customer view (SCV) upstream.
2. **Missing Age Governance (`Janda/Duda`):** Mandatory age capture or CRM backfill for `Janda/Duda` records will eliminate reliance on imputed ages in future models.
3. **Next Analytical Phase:**
   - Build **Next-Best-Offer (NBO) propensity models** (e.g., predicting `Produk_Kredit_Rumah` uptake for `C0` and `Produk_Tabungan` onboarding for `C1`).
   - Run **A/B campaign pilots** across `Aplikasi Digital` vs. `Telemarketing` to measure conversion lift by segment.
