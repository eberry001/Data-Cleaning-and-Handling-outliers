# Exploratory Data Analysis & Outlier Detection: Data Science Salaries (Nigeria & Global Benchmark)

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python&logoColor=white)](https://www.python.org/)
[![Pandas](https://img.shields.io/badge/Pandas-2.0%2B-150458?logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![NumPy](https://img.shields.io/badge/NumPy-1.24%2B-013243?logo=numpy&logoColor=white)](https://numpy.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)](https://jupyter.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Maintenance](https://img.shields.io/badge/Maintained%3F-yes-green.svg)]()

> **Author**: **Eberechi Bessie Donalds**  
> **Project Focus**: Outlier Identification, Data Auditing, Imputation Strategy, and Categorical Standardization  

---

## ⚠️ Disclaimer: Synthetic & Educational Dataset

> [!IMPORTANT]
> **Educational Use Only**: The dataset examined in this repository (`ds_salaries_dirty.csv`) is a **synthetic / modified dataset designed strictly for instructional and data-wrangling purposes**. It contains intentionally injected anomalies—such as missing values (`NaN`), extreme numerical typos/entry errors (e.g., $9,999,999.00), and categorical discrepancies (e.g., `'DS'` vs. `'Data Scientist'`). 
> 
> The figures and distributions contained herein do **not** represent verified or certified real-world compensation numbers for Nigerian or international data professionals and should not be used as official compensation benchmarks.

---

## 📋 Executive Summary

Exploratory Data Analysis (EDA) serves as the primary diagnostic health check for any empirical dataset. As medical professionals evaluate patient vital signs—such as blood pressure, temperature, and medical history—before prescribing medication, a data professional must diagnose dataset distribution, structural integrity, and anomaly presence before deploying predictive models or reporting key business metrics.

This repository demonstrates an end-to-end data auditing, outlier detection, and data wrangling workflow applied to a 100-observation tech and data science compensation dataset featuring roles across Nigeria (`NG`), India (`IN`), Great Britain (`GB`), the United States (`US`), and Germany (`DE`). 

The analysis specifically focuses on:
1. **Auditing Data Hygiene**: Identifying covert missingness and extreme values masquerading as legitimate observations.
2. **Statistically Rigorous Outlier Triage**: Applying the Interquartile Range (IQR) fencing methodology to isolate erroneous manual data entries ($9,999,999.00 and $5,000,000.00) from valid high-earning observations.
3. **Preservation-First Imputation**: Preventing aggressive row deletion (which would discard up to 30% of the sample) by employing robust median imputation for skewed numerical compensation and mode imputation for categorical attributes.
4. **Categorical Normalization**: Resolving synonym fragmentation where identical roles were split across disparate acronyms (`DS` vs. `Data Scientist`).
5. **Statistical Impact Verification**: Documenting how outlier remediation normalized the sample mean from **$299,482.40** to **$146,747.33** (a 51.0% drop) and contracted standard deviation from **$1,118,097.00** down to **$60,521.81** (a 94.6% reduction).

---

## 📁 Repository Structure

```text
EDA-Nigeri salary/
│
├── ds_salaries_dirty.csv               # Raw, uncleaned dataset (100 rows, 8 columns) with injected anomalies
├── salary_data_cleaned.csv             # Cleaned, imputed, and standardized dataset ready for downstream analysis
├── EDA Notebook- Nigeria Salary.ipynb   # Step-by-step Jupyter Notebook containing diagnostic code and narrative
└── README.md                           # Comprehensive project documentation, methodology, and findings
```

---

## 🗃️ Dataset Overview & Provenance

### 1. Structural Dimensions
* **Observations**: 100 records
* **Attributes**: 8 features (3 numerical / discrete, 5 categorical / object)

### 2. Data Dictionary

| Feature Name | Data Type | Description | Observed Categories / Range |
| :--- | :--- | :--- | :--- |
| `work_year` | `int64` | The year in which the compensation was paid | `2020`, `2021`, `2022`, `2023` |
| `experience_level` | `object` / `string` | Seniority level of the role | `EN` (Entry / Junior), `MI` (Mid-level), `SE` (Senior), `EX` (Executive / Director) |
| `employment_type` | `object` / `string` | Type of employment engagement | `FT` (Full-Time), `PT` (Part-Time), `CT` (Contract), `FL` (Freelance) |
| `job_title` | `object` / `string` | Title of the data professional | `Data Scientist`, `AI Specialist`, `Data Analyst`, `ML Engineer` (Standardized from raw `DS`) |
| `salary_in_usd` | `float64` | Annual gross compensation converted to USD | Raw: $50.00 – $9,999,999.00<br>Cleaned: $50.00 – $247,903.00 |
| `remote_ratio` | `int64` | Ratio of work performed remotely | `0` (On-site / <20%), `50` (Hybrid / ~50%), `100` (Fully Remote / >80%) |
| `company_location` | `object` / `string` | ISO 2-letter country code of employer headquarters | `NG` (Nigeria), `IN` (India), `GB` (Great Britain / UK), `US` (United States), `DE` (Germany) |
| `company_size` | `object` / `string` | Sizing bracket of the employing organization | `S` (Small, <50), `M` (Medium, 50–250), `L` (Large, >250), `XL` (Enterprise / Extra-Large) |

### 3. Original Dataset Attribution & Download Links

* **Primary Global Source**: The base schema and international salary survey records originate from the open-source salary repository maintained by [ai-jobs.net](https://ai-jobs.net/salaries/).
* **Original Curated Kaggle Publisher**: The foundational dataset was structured, curated, and released under CC0: Public Domain on Kaggle as the **[Data Science Job Salaries](https://www.kaggle.com/datasets/ruchi798/data-science-job-salaries)** dataset by **Ruchi Bhatia ([@ruchi798](https://www.kaggle.com/ruchi798))**.
* **Educational Variant**: The raw file in this project (`ds_salaries_dirty.csv`) is a curated synthetic 100-row subset adapted with targeted Nigerian market representation (`NG`) and deliberately introduced errors (missing values, extreme outliers, acronym variants) to test real-world data preparation capabilities.
* **Direct Download**:
  * [Download original Data Science Job Salaries on Kaggle](https://www.kaggle.com/datasets/ruchi798/data-science-job-salaries)
  * [Visit ai-jobs.net Global Tech Salary Tracker](https://ai-jobs.net/salaries/)

---

## 🔬 Methodology & Data Cleaning Workflow

```mermaid
flowchart TD
    A["Raw Dataset: ds_salaries_dirty.csv (100 rows, 8 cols)"] --> B["Stage 1: Health Diagnostic Check"]
    B --> B1["Inspect shape, datatypes & duplicates"]
    B --> B2["Audit initial nulls (10 exp, 8 emp, 6 loc, 4 sal)"]
    B --> C["Stage 2: Outlier Detection & Triage"]
    C --> C1["Sorted Inspection: $9,999,999.0 & $5,000,000.0"]
    C --> C2["IQR Statistical Fencing (Upper Fence = $364,841.50)"]
    C --> C3["Flag 2 Outliers & Overwrite with np.nan (Null count: 4 -> 6)"]
    C --> D["Stage 3: Preservation-First Imputation"]
    D --> D1["Numerical: salary_in_usd filled with Median ($154,071.00)"]
    D --> D2["Categorical: experience_level filled with Mode ('SE')"]
    D --> D3["Categorical: employment_type filled with Mode ('FT')"]
    D --> D4["Categorical: company_location filled with Mode ('IN')"]
    D --> E["Stage 4: Categorical Sanity Check"]
    E --> E1["Detect synonymous label 'DS' (5 occurrences)"]
    E --> E2["Replace 'DS' -> 'Data Scientist'"]
    E --> F["Stage 5: Data Export"]
    F --> G["Final Cleaned Dataset: salary_data_cleaned.csv (100 rows, 0 nulls)"]
```

### Stage 1: Initial Diagnostic Health Check
* Audited structure via `df.info()`, `df.describe()`, `df.head(10)`, and `df.tail(10)`.
* Confirmed total record count: **100 rows × 8 columns**.
* Evaluated duplicate rows using `df.duplicated().sum()`: confirmed **0 duplicate rows**.
* Uncovered initial missingness:
  * `experience_level`: 10 missing rows
  * `employment_type`: 8 missing rows
  * `company_location`: 6 missing rows
  * `salary_in_usd`: 4 missing rows

### Stage 2: Outlier Detection & Clinical Triage
* **Visual / Sorted Audit**: Sorting `salary_in_usd` revealed two massive anomalies:
  * Row 4: **$9,999,999.00** (ML Engineer, Nigeria, Large Company)
  * Row 9: **$5,000,000.00** (ML Engineer, India, Medium Company)
  * The third-highest salary in the sample was $247,903.00, demonstrating that rows 4 and 9 were separated by orders of magnitude.
* **IQR Statistical Fencing**:
  $$\text{IQR} = Q3 - Q1 = 202,994.50 - 95,096.50 = 107,898.00$$
  $$\text{Upper Fence} = Q3 + 1.5 \times \text{IQR} = 202,994.50 + 1.5(107,898.00) = 364,841.50$$
  $$\text{Lower Fence} = Q1 - 1.5 \times \text{IQR} = 95,096.50 - 161,847.00 = -66,750.50$$
  The only observations exceeding the upper threshold were rows 4 and 9.
* **Decision Framework**: Because all other attributes on rows 4 and 9 (year, location, company size, experience) were valid and non-corrupt, deleting the entire rows would discard valuable signal. The values were classified as manual data entry errors / placeholder artifacts and converted to `np.nan`, expanding total nulls in `salary_in_usd` from 4 to 6.

### Stage 3: Missing Value Handling & Imputation
In a sample of only 100 rows, dropping rows with missing values would purge nearly 30% of the observations—a disproportionate loss of statistical power. An imputation strategy tailored by column data type was implemented:
1. **Continuous / Skewed Numerical (`salary_in_usd`)**:
   * Rather than using the arithmetic mean (which is sensitive to skew), the **median ($154,071.00)** was calculated fresh and used to impute all 6 missing cells.
2. **Categorical / Text Columns**:
   * Imputed using the **statistical mode** (most frequent class):
     * `experience_level`: Mode = `'SE'` (Senior-level) [10 missing values imputed]
     * `employment_type`: Mode = `'FT'` (Full-Time) [8 missing values imputed]
     * `company_location`: Mode = `'IN'` (India) [6 missing values imputed]

### Stage 4: Categorical Sanity Check & Normalization
* Inspected unique values across all categorical columns:
  * `job_title.unique()` exposed 5 classes: `['Data Scientist', 'DS', 'ML Engineer', 'AI Specialist', 'Data Analyst']`.
  * `'DS'` represented an inconsistent shorthand notation for `'Data Scientist'` appearing in 5 records.
  * Executed explicit string replacement: `df['job_title'].replace('DS', 'Data Scientist')`, harmonizing the column into 4 distinct roles.
* Verified consistency across all other dimensions:
  * `employment_type`: `['CT', 'FL', 'FT', 'PT']` (No duplicates)
  * `company_location`: `['IN', 'DE', 'NG', 'GB', 'US']` (No duplicates)
  * `company_size`: `['L', 'S', 'XL', 'M']` (No duplicates)
  * `experience_level`: `['SE', 'MI', 'EX', 'EN']` (No duplicates)

### Stage 5: Artifact Persistence & Export
* Exported the fully cleansed, 0-null dataframe to [`salary_data_cleaned.csv`](file:///c:/Users/Eberechi%20B.%20Donalds/Documents/DATA%20SCIENCE%20PROJECTS/EDA-Nigeri%20salary/salary_data_cleaned.csv) with `index=False`.

---

## 📊 Key Findings & Statistical Impact

### 1. Before vs. After Cleaning: Numerical Compensation Distribution

| Metric | Raw (`ds_salaries_dirty.csv`) | Cleaned (`salary_data_cleaned.csv`) | Absolute Change | Percentage Change |
| :--- | :--- | :--- | :--- | :--- |
| **Valid Count** | 96 | 100 | +4 rows | +4.17% |
| **Mean** | **$299,482.40** | **$146,747.33** | -$152,735.07 | **-51.00%** |
| **Standard Deviation** | **$1,118,097.00** | **$60,521.81** | -$1,057,575.19 | **-94.59%** |
| **Minimum** | $50.00 | $50.00 | $0.00 | 0.00% |
| **25th Percentile (Q1)**| $95,096.50 | $99,134.75 | +$4,038.25 | +4.25% |
| **50th Percentile (Median)** | **$156,257.00** | **$154,071.00** | -$2,186.00 | -1.40% |
| **75th Percentile (Q3)**| $202,994.50 | $196,957.50 | -$6,037.00 | -2.97% |
| **Maximum** | **$9,999,999.00** | **$247,903.00** | -$9,752,096.00 | **-97.52%** |

> [!NOTE]
> **Takeaway on Outlier Distortion**: The presence of just two erroneous observations ($9,999,999 and $5,000,000) artificially doubled the perceived average salary of the entire dataset. In contrast, the median changed by only 1.4% ($156,257 to $154,071), proving why median estimation is essential for skewed compensation analytics.

---

### 2. Category Distribution Breakdowns (Post-Cleaning)

#### A. Job Title Breakdown
* **AI Specialist**: 32 (32.0%)
* **Data Scientist**: 26 (26.0%) *(21 original + 5 standardized from 'DS')*
* **Data Analyst**: 24 (24.0%)
* **ML Engineer**: 18 (18.0%)

#### B. Experience Level Breakdown
* **SE (Senior-level)**: 38 (38.0%) *(28 original + 10 mode-imputed)*
* **EN (Entry-level)**: 23 (23.0%)
* **EX (Executive-level)**: 21 (21.0%)
* **MI (Mid-level)**: 18 (18.0%)

#### C. Employment Type Breakdown
* **FT (Full-Time)**: 33 (33.0%) *(25 original + 8 mode-imputed)*
* **FL (Freelance)**: 24 (24.0%)
* **CT (Contract)**: 22 (22.0%)
* **PT (Part-Time)**: 21 (21.0%)

#### D. Geographic Headquarters Breakdown
* **IN (India)**: 30 (30.0%) *(24 original + 6 mode-imputed)*
* **GB (Great Britain / UK)**: 22 (22.0%)
* **NG (Nigeria)**: 18 (18.0%)
* **US (United States)**: 17 (17.0%)
* **DE (Germany)**: 13 (13.0%)

#### E. Work Arrangement Breakdown
* **50% Remote (Hybrid)**: 41 records
* **100% Remote (Fully Remote)**: 30 records
* **0% Remote (On-Site)**: 29 records
* **Average Remote Ratio**: 50.5%

---

## 🛠️ Tech Stack & Dependencies

* **Language**: Python 3.10+ (Tested on Python 3.14.6)
* **Core Libraries**:
  * [`pandas`](https://pandas.pydata.org/): Dataframe manipulation, quantile calculation, missing value imputation, and series restructuring
  * [`numpy`](https://numpy.org/): Statistical evaluation, mathematical operations, and `NaN` masking
  * [`matplotlib`](https://matplotlib.org/) & [`seaborn`](https://seaborn.pydata.org/): Statistical visualization and exploratory distribution charting
* **Interactive Environment**: Jupyter Notebook / JupyterLab

---

## 🚀 How to Run the Project

### 1. Clone or Download the Repository
```bash
git clone https://github.com/<your-username>/EDA-Nigeria-Salary.git
cd "EDA-Nigeria-Salary"
```

### 2. Set Up a Virtual Environment (Recommended)
#### On Windows (PowerShell):
```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

#### On macOS/Linux:
```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies
```bash
pip install pandas numpy matplotlib seaborn notebook
```

### 4. Launch the Jupyter Notebook
```bash
jupyter notebook
```
Open [`EDA Notebook- Nigeria Salary.ipynb`](file:///c:/Users/Eberechi%20B.%20Donalds/Documents/DATA%20SCIENCE%20PROJECTS/EDA-Nigeri%20salary/EDA%20Notebook-%20Nigeria%20Salary.ipynb) and execute all cells sequentially (`Cell > Run All`).

---

## 👤 Author Information

* **Author**: **Eberechi Bessie Donalds**
* **Focus Areas**: Data Analytics, Exploratory Data Analysis, Data Wrangling, Machine Learning Readiness
* **Affiliation**: Data Science & Analytics Track

---

## 📄 License & Acknowledgments

* **Code License**: This project is open source and available under the [MIT License](https://opensource.org/licenses/MIT).
* **Dataset Credit**: Special acknowledgment to **Ruchi Bhatia ([@ruchi798](https://www.kaggle.com/ruchi798))** for the foundational [Data Science Job Salaries](https://www.kaggle.com/datasets/ruchi798/data-science-job-salaries) dataset hosted on Kaggle, and [ai-jobs.net](https://ai-jobs.net/salaries/) for collecting global tech salary surveys.
