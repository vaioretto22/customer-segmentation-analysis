# Dataset Documentation

## 1. Source & Attribution
- **Original Source:** **MySkill** — Data Analyst Case Study (*FundFusion Customer Segmentation Dataset*, used for educational and portfolio analysis purposes)
- **Dataset URL:** `https://raw.githubusercontent.com/brainspopper/dataset/main/clustering_data.csv`
- **Dimensions:** 28,129 observations × 18 variables
- **Domain Context:** Retail banking customer demographics, acquisition channels, financial capacity, and multi-product ownership for **FundFusion**.

---

## 2. Data Dictionary (Raw Dataset)

| # | Column Name | Data Type | Description | Range / Categories |
|---|-------------|-----------|-------------|--------------------|
| 1 | `GCIF` | `object` | Customer identifier (non-unique; excluded from clustering) | 25,676 unique IDs |
| 2 | `Area` | `object` | Customer geographic city | `Jakarta`, `Bandung`, `Surabaya`, `Solo`, `Jogja`, `Bogor` |
| 3 | `Jalur_Pembukaan` | `object` | Account opening / acquisition channel | `Telemarketing`, `Aplikasi Digital`, `Internet Banking`, `Cabang` |
| 4 | `Vintage` | `object` | Customer tenure with the bank | `< 1 Tahun`, `2 - 3 Tahun`, `> 4 Tahun` |
| 5 | `Usia` | `float64` | Customer age in years (contains 4,045 missing values) | 20.0 – 70.0 |
| 6 | `Jenis_Kelamin` | `object` | Customer gender | `Laki-laki` (66.54%), `Perempuan` (33.46%) |
| 7 | `Status_Perkawinan` | `object` | Marital status | `Menikah`, `Belum Menikah`, `Cerai`, `Janda/Duda` |
| 8 | `Jumlah_Anak` | `int64` | Number of children / dependents | 0 – 4 |
| 9 | `Pendidikan` | `object` | Highest formal education level | `Tidak Sekolah Formal`, `SD`, `SMP`, `SMA`, `Sarjana`, `Magister`, `Doktor` |
| 10 | `Produk_Tabungan` | `int64` | Savings account ownership flag (0/1) | Mean: 92.61% |
| 11 | `Produk_Deposito` | `int64` | Time deposit ownership flag (0/1) | Mean: 60.37% |
| 12 | `Produk_Kartu_Kredit` | `int64` | Credit card ownership flag (0/1) | Mean: 33.30% |
| 13 | `Produk_Kredit_Rumah` | `int64` | Mortgage / housing loan ownership flag (0/1) | Mean: 59.15% |
| 14 | `Produk_Kredit_Kendaraan` | `int64` | Vehicle loan ownership flag (0/1) | Mean: 16.41% |
| 15 | `Produk_Kredit_Dana_Tunai` | `int64` | Cash / personal loan ownership flag (0/1) | Mean: 53.78% |
| 16 | `Total_Kepemilikan_Produk` | `int64` | Total products held (exact sum of the 6 product flags) | 1 – 6 (Mean: 3.16) |
| 17 | `Pendapatan_Tahunan` | `int64` | Annual income | 80 – 900 (Mean: 406.30, Median: 392.0) |
| 18 | `Total_Relationship_Balance` | `int64` | Total customer assets at observation cutoff | 1,028 – 897,931,542 (Mean: 249.04M) |

---

## 3. Data Quality Findings

1. **Exact Duplicate Rows:** `0` exact duplicate records found.
2. **Repeated `GCIF` Identifiers:**
   - 1,703 `GCIF` identifiers appear more than once (accounting for 2,453 additional rows).
   - **100%** of repeated `GCIF`s show inconsistent demographic profiles (e.g., `Pendidikan` 87.14%, `Status_Perkawinan` 84.38%, `Area` 84.20%).
   - **Treatment:** `GCIF` cannot be treated as a reliable primary key. All 28,129 rows are retained, `GCIF` is excluded from modeling, and a unique `Record_ID` (`1..28129`) is generated in processed outputs.
3. **Deterministic Missingness in `Usia`:**
   - 4,045 rows (**14.38%**) have missing `Usia`.
   - Chi-Square & Cramér's V confirm a **100% deterministic association** with `Status_Perkawinan == "Janda/Duda"` (`Cramér's V = 1.000`, `p ≈ 0.0`).
   - Mann-Whitney U test shows missing-age (`Janda/Duda`) customers also earn significantly lower `Pendapatan_Tahunan` (median `288` vs. `409`, `p ≈ 0.0`).
   - **Treatment:** Retained all 4,045 customers instead of dropping them, benchmarked imputation methods on a 20% masked validation set, and preserved `Usia_Missing` + `Age_Group = "Not Recorded"` for transparent BI reporting.

---

## 4. Processed Output Files (`../outputs/`)

| File | Granularity | Purpose |
|------|-------------|---------|
| `outputs/customer_segmentation.csv` | 28,129 rows (Customer-level) | Primary data source for the Looker Studio dashboard; includes `Record_ID`, `Usia_Imputed`, `Age_Group`, `Income_Tier`, `Balance_Million`, `Balance_Tier`, `Segment_DemoFin_Label`, and `Segment_Prod_Label`. |
| `outputs/cluster_summary.csv` | 4 rows (Segment-level) | Aggregated KPI summary per demographic-financial cluster (`Customer_Count`, share %, average financials, and product penetration rates). |
