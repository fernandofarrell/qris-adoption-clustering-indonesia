# Assessing QRIS Adoption Efficiency in Indonesia Through Clustering Analysis

[![Conference](https://img.shields.io/badge/Published-IEEE%20EECSI%202026-blue)](https://doi.org/10.1109/EECSI71504.2026.11801421)
[![Python](https://img.shields.io/badge/Python-3.x-informational.svg)](https://www.python.org/)
[![Method](https://img.shields.io/badge/Method-K--Medoids%20%7C%20ANOVA-success)]()

An unsupervised machine learning study evaluating the efficiency of Quick Response Code Indonesian Standard (QRIS) adoption across 34 provinces in Indonesia using K-Medoids Clustering, One-Way ANOVA, and Tukey HSD post-hoc testing.

> **Publication Note:** Published and presented at the International Conference on Electrical Engineering, Computer Science and Informatics (IEEE EECSI 2026).
> **IEEE Paper Link:** Available at https://ieeexplore.ieee.org/document/11801421.  
> **Full Paper:** Available in this repository as [`Published Final Manuscript.pdf`](Published%20Final%20Manuscript.pdf).

---

## Problem Statement
While digital payment adoption in Indonesia is expanding rapidly, QRIS usage among Micro and Small Enterprises (MSEs) remains uneven across provinces. Analyzing raw demographic and transaction figures often introduces size bias because major economic hubs skew the distribution. This study shifts the focus from raw transaction volume to **adoption efficiency**, examining the relationship between regional digital readiness (IP-TIK) and actual consumer and merchant penetration.

## Dataset and Feature Engineering

<details>
<summary><strong>Click to view detailed Raw Data Sources</strong></summary>

To maintain reproducibility, the raw data used to construct the dataset in this repository was collected from the following official public reports:

1. **Information and Communication Technology Development Index (IP-TIK)**
   * **Source:** Statistics Indonesia (Badan Pusat Statistik / BPS)
   * **Publication:** Indeks Pembangunan Teknologi Informasi dan Komunikasi 2024
   * [Access the official BPS report here](https://www.bps.go.id/id/publication/2025/09/30/12567c4a325929839ae63740/indeks-pembangunan-teknologi-informasi-dan-komunikasi-2024.html)

2. **Regional Demographic Data (Total Population)**
   * **Source:** Statistics Indonesia (Badan Pusat Statistik / BPS)
   * **Publication:** Jumlah Penduduk Menurut Provinsi 2024
   * [Access the official BPS data table here](https://sulut.bps.go.id/id/statistics-table/2/OTU4IzI=/jumlah-penduduk-menurut-provinsi-di-indonesia.html)

3. **Micro and Small Enterprises (MSEs / UMK) Data**
   * **Source:** Statistics Indonesia (Badan Pusat Statistik / BPS)
   * **Publication:** Jumlah Perusahaan Industri Skala Mikro dan Kecil Menurut Provinsi
   * [Access the official BPS data table here](https://www.bps.go.id/id/statistics-table/2/NDQwIzI=/jumlah-perusahaan-industri-skala-mikro-dan-kecil-menurut-provinsi.html)

4. **Integrated QRIS Merchants Data**
   * **Source:** Indonesian Payment System Association (Asosiasi Sistem Pembayaran Indonesia / ASPI)
   * **Publication:** Laporan Tahunan ASPI & Buletin Statistik ASPI Triwulan IV 2024
   * [Access the ASPI Annual Report here](https://aspi-indonesia.or.id/berita-info/laporan-tahunan/) | [Access the Q4 2024 Statistics here](https://aspi-indonesia.or.id/buletin-statistik-aspi-triwulan-iv-2024/)

5. **QRIS Users Data**
   * **Source:** Bank Indonesia (BI) Provincial Economic Reports, supplemented by manually aggregated data from official provincial government (Pemprov) publications and validated regional economic news.
   * **Note on Data Collection:** Due to the absence of a single centralized public database for provincial-level QRIS consumer adoption, the data for registered QRIS users was compiled by cross-referencing regional Bank Indonesia press releases, local government open datasets, and verified economic news reports.

</details>

The dataset (`data/qris_regional_dataset_2024.csv`) combines official **Q3 2024** public records covering all **34 Indonesian provinces**:
* **Statistics Indonesia (BPS):** ICT Development Index (IP-TIK) and provincial population.
* **Bank Indonesia (BI):** Total Micro and Small Enterprises (MSEs), QRIS users, and active QRIS merchants.
* **Geospatial Data:** Provincial boundary data (`data/indonesia_prov.json`) used for choropleth mapping.

To remove regional size bias and address multicollinearity (raw population and total MSEs showed *r* = 0.93), raw figures were transformed into standardized ratios:
1. **IP-TIK Score:** A bounded index measuring regional ICT development, signal availability, and digital infrastructure readiness.
2. **User Ratio:** Total QRIS users divided by total provincial population (consumer-side penetration).
3. **Merchant Ratio:** Total integrated QRIS merchants divided by total operating MSEs (business-side penetration).

**Preprocessing Pipeline:**
![Outlier Detection Boxplot](images/Outlier_Boxplot.png)
* Outlier detection via the Interquartile Range (IQR) method, identifying DKI Jakarta as a structural outlier.
* Zero-preserving natural logarithm transformation (`log1p`) applied to right-skewed user and merchant ratios.
* Z-score standardization applied across all features, reducing all pairwise correlations below the 0.70 threshold.

---

## Methodology and Model Selection
Six clustering algorithms were benchmarked to balance mathematical compactness with regional policy interpretability:

| Clustering Method | Davies-Bouldin Index (DBI) | Silhouette Score | Evaluation Outcome |
| :--- | :---: | :---: | :--- |
| **K-Medoids (Selected Model)** | **1.1842** | **0.2703** | **Selected** (robust to outliers, balanced regional clusters) |
| K-Means | 0.7366 | 0.3515 | Excluded (outlier illusion isolates DKI Jakarta) |
| Hierarchical (Ward) | 0.1805 | 0.6570 | Excluded (outlier illusion) |
| Gaussian Mixture Model | 0.9172 | 0.6336 | Excluded |
| Spectral Clustering | 1.2984 | 0.2195 | Excluded (low economic interpretability) |
| DBSCAN | 2.1990 | 0.5256 | Excluded (misclassifies 5 major provinces as noise) |

The optimal number of clusters (*K* = 3) was validated using the Elbow Method, Davies-Bouldin Index, and Silhouette Score.

![Elbow Method](images/Elbow_Method.png)

---

## Key Findings

### 1. Correlation Analysis
![Pearson Correlation Heatmap](images/Correlation_Heatmap.jpg)
* **Infrastructure vs. Users:** Strong positive correlation (*r* = 0.579, *p* = 0.0003).
* **Users vs. Merchants:** Significant positive correlation (*r* = 0.520, *p* = 0.0016).
* **Infrastructure vs. Merchants:** Weak and statistically non-significant (*r* = 0.221, *p* = 0.2081), indicating that physical infrastructure alone does not drive MSE digital adoption.

### 2. Regional Clustering and Profiling (K = 3)
![K-Medoids Cluster Distribution](images/DISTRIBUTION_SCATTERPLOT.png)
![Parallel Coordinates Plot](images/Parallel_Coordinates.png)
*Note: The parallel coordinates plot displays standardized Z-scores (0 = national mean) using 0-based Python cluster labels, where Cluster 0 corresponds to Low-Efficiency Adopters, Cluster 1 to Moderate Adopters, and Cluster 2 to High-Efficiency Adopters.*
![Spatial Distribution Choropleth Map](images/INDONESIA_CHOROPLETH_MAP.png)

| Indicator | Cluster 1: Low-Efficiency (10 Provinces) | Cluster 2: Moderate Adopters (14 Provinces) | Cluster 3: High-Efficiency (10 Provinces) |
| :--- | :---: | :---: | :---: |
| **Mean IP-TIK Score** | 5.864 | 5.869 | 6.666 |
| **Mean User Ratio** | 0.096 | 0.126 | 0.342 |
| **Mean Merchant Ratio** | 1.364 | 2.341 | 2.993 |

High-volume hubs such as **Jawa Tengah** and **Jawa Timur** fell into the *Low-Efficiency* cluster due to large, unserved rural MSE networks relative to their population density. Conversely, less populated provinces such as **Papua Barat** and **Kepulauan Riau** achieved *High-Efficiency* penetration rates alongside **DKI Jakarta**.

### 3. Supply vs. Demand Quadrant Mapping
![Supply vs Demand Quadrant](images/QUADRANT.png)
* **Quadrant 1 (Ideal / Balanced):** High-Efficiency Adopters (Cluster 3), characterized by strong merchant integration and consumer demand.
* **Quadrant 2 (Merchant Bottleneck) & Quadrant 3 (Underutilized Facility):** Moderate Adopters (Cluster 2), reflecting a transitional imbalance between consumer demand and merchant availability.
* **Quadrant 4 (Lagging / Untapped):** Low-Efficiency Adopters (Cluster 1), showing both low merchant integration and low consumer penetration.

### 4. Statistical Validation (One-Way ANOVA and Tukey HSD)
* **User Ratio:** *F* = 2.393, *p* = 0.108 (non-significant). Consumer interest in QRIS is relatively consistent across regions.
* **Merchant Ratio:** *F* = 27.240, *p* < 0.001 (highly significant). All pairwise cluster comparisons rejected the null hypothesis (*p* ≤ 0.0094).
* **The Infrastructure Paradox (IP-TIK):** Post-hoc Tukey HSD revealed no statistically significant difference in digital infrastructure between Low-Efficiency and Moderate Adopters (*p* = 0.9998). Moderate regions achieved substantially higher adoption due to stronger merchant readiness rather than superior telecom infrastructure.

---

## Policy Takeaway
Closing Indonesia's regional QRIS adoption gap requires shifting focus from solely expanding physical telecom infrastructure toward targeted non-technical interventions, specifically financial literacy, merchant onboarding, and business socialization programs for MSEs.

---

## Repository Structure
```text
qris-adoption-clustering-indonesia/
├── data/
│   ├── indonesia_prov.json                    # GeoJSON boundaries for Indonesian provinces
│   └── qris_regional_dataset_2024.csv         # Q3 2024 provincial dataset (BPS and BI)
├── images/
│   ├── Correlation_Heatmap.jpg                # Pearson correlation heatmap
│   ├── DISTRIBUTION_SCATTERPLOT.png           # K-Medoids cluster scatter plot
│   ├── Elbow_Method.png                       # Elbow method validation plot
│   ├── INDONESIA_CHOROPLETH_MAP.png           # Spatial distribution choropleth map
│   └── QUADRANT.png                           # Supply vs. Demand quadrant analysis
├── .gitignore
├── Published Final Manuscript.pdf             # Published IEEE EECSI 2026 manuscript
├── README.md                                  # Project documentation and findings
└── qris_adoption_clustering_analysis.ipynb    # Main Jupyter Notebook
```

## How to Run
```bash
git clone [https://github.com/](https://github.com/)[USERNAME_GITHUB_KAMU]/qris-adoption-clustering-indonesia.git
cd qris-adoption-clustering-indonesia
pip install pandas numpy scikit-learn scikit-learn-extra scipy matplotlib seaborn
jupyter notebook qris_adoption_clustering_analysis.ipynb
```
