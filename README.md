# Data Science Job Market & Skills Analysis (2025)

An exploratory data analysis (EDA) of **944 real-world Data Science job postings** across **420 unique companies** in 2025, examining technical skill demand, compensation trends by seniority, work models, and industry dynamics.

## Tech Stack
- **Language:** Python 3
- **Libraries:** `pandas`, `numpy`, `matplotlib`, `seaborn`, `ast`, `re`
- **Environment:** Jupyter Notebook / VS Code

## Data Cleaning & Quality Fixes
Real-world scraped job data contained structural and formatting anomalies that were resolved prior to analysis:
- **Salary Parsing:** Converted mixed string formats (single figures such as `€118,733` and ranges such as `€100,472 - €200,938`) into numeric `salary_min`, `salary_max`, and `salary_mid` columns.
- **Column-Shift Repair:** Detected and corrected **24 records** where company revenue values (`€...`) had shifted into the `company_size` column during scraping.
- **Skill List Extraction:** Parsed stringified Python lists via `ast.literal_eval`. Excluded the **201 postings (21.3%)** with empty skill lists from the denominator when calculating skill demand percentages to avoid downward bias.
- **Outlier Handling:** Due to extreme upper-tail values (up to **€2.74M**), **median** compensation is used as the primary benchmark and the top 1% is trimmed for distributional plotting.

## Key Findings
- **Overall Compensation:** The overall median annual salary is **€134,724** (IQR: €76,372 – €169,733; mean: €131,780).
- **Most In-Demand Skills** *(among 743 postings specifying skills)*: **Python (86.1%)**, **Machine Learning (78.1%)**, **SQL (59.5%)**, **R (46.2%)**, and **AWS (29.3%)**.
- **Seniority Ladder:** Compensation scales steadily with experience — **Junior (€80,123)** → **Mid-level (€109,148)** → **Senior (€134,766)** → **Lead (€148,855)**. Senior roles dominate the market, accounting for **66.7%** of all postings (630/944), while Junior openings represent just 2.6% (25/944).
- **Industry Breakdown:** While **Technology** leads in hiring volume (582 postings; median €127,874), **Retail** offers the highest median pay (**€161,222**, n=110), followed by **Finance** (€135,636, n=127).
- **Work Model Gap:** On-site (**€156,184**) and Remote (**€145,222**) roles outpace Hybrid (**€132,618**) postings, while postings with unspecified work models (`unknown`, n=256) show a sharply lower median (**€79,338**), warranting geographic segmentation.

## Visualizations

### Top 15 Technical Skills
![Top 15 Technical Skills](outputs/01_top_15_skills.png)

### Salary Distribution by Seniority
![Salary by Seniority](outputs/02_salary_by_seniority.png)

### Median Salary by Industry
![Median Salary by Industry](outputs/03_median_salary_by_industry.png)

## Deep-Dive Analysis (v2): Confounders & Skill Stacks

To move beyond surface-level averages, v2 introduces **headquarter/location segmentation**, **skill taxonomy normalization** (merging overlapping tags such as `amazon` → `aws`), and **seniority-controlled** skill stack comparisons:

- **Geographic Confounding Explains the Work-Model Gap:** Across every work model, US-headquartered companies pay roughly **1.7x–3.8x** more than Non-US headquarters (e.g., On-site: **€157,774 vs. €94,299**; Hybrid: **€146,225 vs. €77,161**). Furthermore, the sharply lower median in `unknown` postings is driven by **job location**: top `unknown` cities are concentrated in India (Bengaluru, Hyderabad, Pune), Singapore, and London, whereas `on-site` roles cluster in high-cost US tech hubs (New York, Bay Area, Seattle).
- **Missing Skills Are Not Random (MNAR / Selection Bias):** Postings with `No Skills Listed` command the highest median salary overall (**€156,187**, n=201) and within Senior roles (**€172,624**, n=109). Rather than low-quality records, empty skill arrays frequently correspond to senior/specialized roles using narrative descriptions instead of keyword checklists.
- **Big Data Leads Listed Senior Stacks:** Controlling for seniority (`senior` only, n=630), **Big Data (`Spark/Scala`)** leads listed technical stacks at **€147,962** (n=66), outpacing `Core Only` (**€132,620**, n=180), `Cloud + Big Data` (**€127,722**, n=79), `Deep Learning` (**€118,742**, n=45), and `Cloud` (**€112,776**, n=146). This indicates that geography and company tier outweigh raw tool-count effects.

### Work Model Compensation by HQ Region
![Work Model by HQ Region](outputs/04_salary_work_model_by_hq.png)

### Senior-Level Median Salary by Skill Stack
![Senior Skill Stack Salary](outputs/05_salary_by_skill_stack_senior.png)

## Project Structure
```text
ds-job-market-analysis/
├── data/
│   └── data_science_job_posts_2025.csv
├── notebooks/
│   └── 01_eda.ipynb
├── outputs/
│   ├── 01_top_15_skills.png
│   ├── 02_salary_by_seniority.png
│   └── 03_median_salary_by_industry.png
└── README.md
