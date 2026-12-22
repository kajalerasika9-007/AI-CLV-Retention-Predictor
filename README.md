&#x20;\<div align="center">

&#x20; \<img src="assets/clv-logo.png" alt="CLV Project Logo" width="170" />

# 📊 AI Customer Lifetime Value & Retention Predictor

**Turning Customer Data into Retention Intelligence.**

*An AI-driven customer analytics framework to understand customer behaviour, estimate lifetime value, identify churn risks, and enable data-driven retention strategies.*

&#x20; \<br/>





\


&#x20; \<br/>


\


---

**[Overview](#-project-overview) • [Problem](#-the-problem) • [Solution](#-our-solution) • [Features](#-key-analytical-components) • [Architecture](#️-project-workflow) • [Roadmap](#-development-roadmap)**

\</div>

## 🎯 Project Overview

Customer acquisition is only one part of business growth. Understanding customer behaviour, identifying valuable relationships, and preventing customer attrition are equally important for long-term profitability.

This project aims to develop an integrated analytical framework that combines **Customer Lifetime Value (CLV) estimation, churn prediction, and customer segmentation** to help financial institutions make smarter customer retention decisions.

The objective is to move beyond descriptive customer analytics towards predictive and economically informed decision-making.

---

## 🚨 The Problem

Financial institutions generate large volumes of customer and transaction data. However, extracting actionable intelligence from this information presents several challenges.

- 📉 **Customer Churn:** Identifying customers who may discontinue using financial services before they leave.
- 💰 **Customer Value:** Understanding which customers contribute the greatest long-term economic value.
- 🔍 **Fragmented Insights:** Customer demographics, financial transactions, product ownership, and engagement patterns may need to be analysed together.
- 🎯 **Inefficient Retention:** Treating every customer equally can lead to inefficient allocation of retention resources.

**The central challenge:** How can customer value and churn risk be analysed together to prioritise retention decisions?

---

## 💡 Our Solution

We aim to build an analytical system that integrates customer-level information with transaction-level behaviour to develop a comprehensive understanding of customer relationships.

The proposed framework will:

1. Analyse customer demographics, financial activity, and engagement.
2. Estimate customer lifetime value.
3. Identify potential churn risks using predictive analytics.
4. Segment customers according to their value and churn risk.
5. Support targeted retention strategies using business-oriented insights.

---

## ✨ Key Analytical Components

### 1. 📂 Customer Data Understanding

Explore customer demographics, financial profiles, product ownership, engagement patterns, satisfaction levels, and support interactions.

### 2. 🧹 Data Cleaning & Preprocessing

Identify missing values, duplicate records, inconsistent data types, invalid observations, and potential data quality issues.

### 3. 🔗 Customer–Transaction Integration

Combine customer-level information with aggregated transaction behaviour using `customer_id`.

### 4. 📊 Exploratory Data Analysis

Investigate customer distributions, transaction patterns, financial behaviour, engagement, and satisfaction through statistical analysis and visualisation.

### 5. 💰 Customer Lifetime Value Estimation

Develop a methodology to estimate the long-term economic contribution of individual customers using clearly defined assumptions.

### 6. ⚠️ Churn Prediction

Develop machine learning models to identify customers at risk of discontinuing their relationship with the financial institution, subject to the availability of a valid churn target.

### 7. 🎯 Value–Risk Segmentation

Combine customer value and churn risk to identify priority customer groups and support differentiated retention strategies.

---

## 🛠️ Technology Stack

| Domain            | Technology             | Purpose                              |
| :---------------- | :--------------------- | :----------------------------------- |
| Programming       | `Python`               | Core analytical programming          |
| Data Manipulation | `Pandas + NumPy`       | Data processing and transformation   |
| Visualisation     | `Matplotlib + Seaborn` | Exploratory data analysis            |
| Database          | `MySQL`                | Relational data management           |
| Machine Learning  | `Scikit-learn`         | Predictive modelling                 |
| Development       | `VS Code + Jupyter`    | Development and experimentation      |
| Dashboard         | `Streamlit`            | Interactive analytical dashboard     |
| Version Control   | `Git + GitHub`         | Collaboration and version management |

---

## 🧬 Project Workflow

\<div align="center">

```mermaid
flowchart TD
    A["📂 Raw Customer Data"] --> C["🧹 Data Understanding & Cleaning"]
    B["💳 Transaction Data"] --> C
    C --> D["🔗 Data Integration"]
    D --> E["📊 Exploratory Data Analysis"]
    E --> F["⚙️ Feature Engineering"]
    F --> G["💰 CLV Estimation"]
    F --> H["⚠️ Churn Prediction"]
    G --> I["🎯 Value–Risk Segmentation"]
    H --> I
    I --> J["📈 Retention Strategy & Dashboard"]
```

\</div>

---

## 📁 Dataset Description

**Dataset:** COFINFAD – Colombian Fintech Financial Analytics Data

| Dataset                 | Description                                                                                  |
| :---------------------- | :------------------------------------------------------------------------------------------- |
| `customer_data.csv`     | Customer-level demographic, financial, behavioural, and engagement information               |
| `transactions_data.csv` | Transaction-level information containing customer IDs, dates, amounts, and transaction types |

**Integration Key:** `customer_id`

\<details> \<summary>\<b>🔍 Explore the dataset structure\</b>\</summary>

**Customer-level data**

- Demographics
- Financial profiles
- Product ownership
- Digital engagement
- Customer satisfaction
- Customer support interactions
- Existing customer value and churn indicators

**Transaction-level data**

- Customer ID
- Transaction date
- Transaction amount
- Transaction type

*Dataset statistics, source documentation, licensing, and data-quality findings will be added after verification.*

\</details>

---

## 📊 Current Development Progress

\<details open> \<summary>\<b>Phase 1 — Data Preparation & EDA\</b>\</summary>

| Task                      | Status |
| :------------------------ | :----: |
| Dataset acquisition       |    ✅   |
| Data understanding        |   🔄   |
| Data cleaning             |    ⏳   |
| Data integration          |    ⏳   |
| Exploratory data analysis |    ⏳   |

\</details>

\<details>
\<summary>\<b>Phase 2 — Predictive Analytics\</b>\</summary>

| Task                    | Status |
| :---------------------- | :----: |
| Feature engineering     |    ⏳   |
| CLV methodology         |    ⏳   |
| CLV estimation          |    ⏳   |
| Churn target validation |    ⏳   |
| Churn model development |    ⏳   |
| Model evaluation        |    ⏳   |

\</details>

\<details> \<summary>\<b>Phase 3 — Business Intelligence\</b>\</summary>

| Task                           | Status |
| :----------------------------- | :----: |
| Value–risk segmentation        |    ⏳   |
| Retention strategy development |    ⏳   |
| Retention economics            |    ⏳   |
| Streamlit dashboard            |    ⏳   |
| Final documentation            |    ⏳   |

\</details>

**Legend:** ✅ Completed · 🔄 In Progress · ⏳ Planned

---

## 🗂️ Repository Structure

```text
AI-CLV-Retention-Predictor/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   ├── 01_Data_Understanding.ipynb
│   ├── 02_Data_Cleaning.ipynb
│   ├── 03_Data_Integration.ipynb
│   └── 04_Exploratory_Data_Analysis.ipynb
│
├── models/
├── dashboard/
├── reports/
│
├── requirements.txt
├── README.md
└── .gitignore
```

---

## 🚀 Installation & Setup

**1. Clone the repository**

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd <YOUR_REPOSITORY_NAME>
```

**2. Create a virtual environment**

```bash
python -m venv venv
```

**3. Activate the environment (Windows)**

```bash
venv\Scripts\activate
```

**4. Install dependencies**

```bash
pip install -r requirements.txt
```

**5. Launch Jupyter Notebook**

```bash
jupyter notebook
```

---

## 🔮 Development Roadmap

- **📊 Advanced Customer Analytics:** Develop deeper behavioural and temporal customer insights.
- **💰 CLV Modelling:** Estimate customer value using transparent financial assumptions and sensitivity analysis.
- **🤖 Predictive Modelling:** Compare machine learning algorithms and evaluate their predictive performance.
- **🎯 Customer Segmentation:** Build actionable value–risk customer segments.
- **📈 Retention Economics:** Evaluate intervention costs against expected customer value.
- **🖥️ Interactive Dashboard:** Build a Streamlit interface to communicate customer insights and support decision-making.

---

## 👥 Project Information

\<div align="center">

**WinterLab 2026–27**

**Motilal Nehru National Institute of Technology Allahabad**

*Track 08 — AI Customer Lifetime Value (CLV) & Retention Predictor*

---

### Turning Data into Decisions. Turning Insights into Retention.

*Built with Python, Data Science, and a business-first approach.*

\</div>
