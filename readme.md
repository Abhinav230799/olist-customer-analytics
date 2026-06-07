# End-to-End E-Commerce Customer Analytics & Machine Learning Prediction Pipeline

## 📊 Dataset Download Link
https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce?resource=download

## 📁 Repository Architecture
├── data/                  # Local storage path for dataset chunks
├── notebooks/             # Production Jupyter Notebook (clv_analysis.ipynb)
├── dashboards/            # Power BI Desktop template file (.pbix)
├── images/                # Saved analytic visualization assets
└── README.md              # Project documentation presentation layer

## 📊 Executive Summary
This project analyzes real transaction logs from 100,000+ orders within the Olist Brazilian E-Commerce ecosystem. By building an end-to-end data pipeline, I performed historical cohort tracking, mapped out an operational RFM segmentation matrix, engineered an interactive Power BI console, and deployed a supervised Machine Learning model to forecast 90-day future customer financial value.

## 🛠️ Tech Stack & Architecture
- **Languages & Frameworks:** Python 3.11, Scikit-Learn
- **Data Engineering:** Pandas, NumPy
- **Business Intelligence:** Power BI Desktop / Service Cloud
- **Visual Artifacts:** Seaborn, Matplotlib
- **Predictive Engine:** Random Forest Regressor

## 📈 Key Technical Implementation

### 1. Advanced Feature Engineering & Time-Splitting
To evaluate model performance realistically without data leakage, I implemented a strict time-bound cut-off window. Data prior to the threshold was engineered into behavioral features (`Recency_Days`, `Total_Orders`, `Historical_Spend`), while the trailing 90-day window was isolated as the validation target (`Target_Spend`).

### 2. Supervised Value Forecasting
Due to extreme historical data sparsity (a ~98% single-purchase structure), standard probabilistic models (BG/NBD) hit strict convergence constraints. Pivoting to a deterministic ensemble method, I trained a **Random Forest Regressor** to successfully map complex behavioral boundaries and surface top-tier hidden customer assets ahead of time.

### 3. Business Intelligence Console
Exported cleaned data aggregates into **Power BI** to build an executive-ready reporting suite, implementing interactive cross-filtering, real-time KPI metrics, and a conditionally formatted Cohort Retention Heatmap.

## 💡 Key Analytical Discoveries
- **Feature Importance Mapping:** Feature attribution analysis proved that `Historical_Spend` commands **69.82%** of the model's predictive weight, highlighting that initial cart size is the dominant indicator of a user's future lifetime scale in a low-retention ecosystem.
- **The Retention Gap:** The massive initial generational drop-off highlights a business dependency on continuous user acquisition, framing a clear strategic directive to shift marketing focus toward loyalty incentives for the identified "Champions" segment.