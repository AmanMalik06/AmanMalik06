## Hi, I'm Aman

I graduated in Computer Science from NMIT in 2025 and I'm looking for my first role as a **Data Analyst**. What I enjoy most is taking a vague business question ("why are customers leaving?", "did the new checkout actually work?"), digging through the data, and coming out with an answer someone can act on.

Most of what's here is end-to-end work: the data, the SQL or notebook, and a README that explains what I found and what I'd recommend.

📫 [LinkedIn](https://www.linkedin.com/in/aman-malik-693949317) · open to Data Analyst, Business Analyst and junior Data Science roles

---

### ⭐ Flagship: [OncoScan, cancer detection with machine learning](https://github.com/AmanMalik06/cancer-detection-using-machine-learning)

Our final year project, now a working Django web app. You upload a breast tissue image, a lung CT slice or a PDF medical report, and the matching model returns a prediction with a confidence score.

- **Breast tissue images** (BreakHis): CNN, 93.5% accuracy
- **Lung CT scans** (IQ-OTH/NCCD): CNN classifying normal, benign and malignant, 91.2% accuracy
- **PDF reports**: text pulled out with pdfplumber, 30 Wisconsin cell measurements fed to a logistic regression, up to 95.6% accuracy

Built with Python, TensorFlow/Keras, scikit-learn and Django. Sample scans are included so you can try it without your own images.

### Analytics projects

| Project | What it is | Headline result |
|---|---|---|
| [Olist e-commerce SQL analysis](https://github.com/AmanMalik06/olist-sql-analysis-dashboard) | ~100k real orders from a Brazilian marketplace, cleaned and analysed in DuckDB SQL (19 data quality checks, 12 analysis queries with window functions, cohorts, funnel, RFM) plus a Streamlit dashboard | Late delivery is what kills reviews: on-time orders average 4.2-4.3 stars, 8+ days late drops to 1.7. Only 3.1% of customers ever order twice |
| [India digital payments (Power BI)](https://github.com/AmanMalik06/india-digital-payments-powerbi) | 5-page Power BI report on PhonePe Pulse UPI data from 2018 to 2026, star schema with 60 DAX measures across 36 states and 790 districts | Value up 18.3% year on year, but the average payment keeps shrinking (₹1,118 now vs a ₹1,907 peak) as UPI moves to small everyday spends |
| [Telecom churn prediction](https://github.com/AmanMalik06/telecom-churn-prediction-shap) | LightGBM model on 7,043 IBM Telco customers, explained with SHAP, plus a rule for which customers are worth calling | 0.863 ROC AUC; contacting the right 40% raises modelled retention profit from $19.2k to $64.7k |
| [Retail demand forecasting](https://github.com/AmanMalik06/retail-demand-forecasting) | 28-day daily forecasts for 72 store-product series using lags, promotions, holidays and weather | WAPE down from 35.6% (Holt-Winters) to 25.0%, roughly 30% less error |
| [Checkout A/B test](https://github.com/AmanMalik06/ab-test-checkout-analysis) | A 48k-user experiment taken from sanity checks (SRM, power) through z-tests, a Bayesian model and CUPED | +0.75pp conversion lift, but lower order value, so I recommended rolling out on mobile only |
| [Customer segmentation (RFM)](https://github.com/AmanMalik06/ecommerce-customer-segmentation-rfm) | RFM scoring and cohort retention for 5,000 customers and 10.7k orders | The top 20% of customers bring in 56% of revenue; ends with a retention plan per segment |
| [Game of the Year analysis](https://github.com/AmanMalik06/game-awards-goty-analysis) | Every Game Awards GOTY nominee from 2014 to 2025, some EDA and a simple logistic regression | Picked the winner in 4 of 12 years (about 2x random) and made a call for 2026 |
| [Resume parser & job matcher API](https://github.com/AmanMalik06/resume-parser-job-matcher-api) | FastAPI service that turns PDF/DOCX resumes into JSON and scores them against a job description | Rule-based and LLM engines with fallback, 38 tests, runs in Docker |

### Smaller projects from college

- **[Human activity recognition](https://github.com/AmanMalik06/human-action-detection-ml)**: classifying 12 activities from mobile sensor data. KNN got to 90% accuracy, up from 72.8% with logistic regression.
- **[Diabetes prediction](https://github.com/AmanMalik06/diabetes-prediction-ml)**: a tuned KNN with 77.7% test accuracy and 0.835 ROC AUC.
- **[Bike rental demand](https://github.com/AmanMalik06/bike-rental-prediction-ml)**: a decision tree that cut RMSLE from 0.373 to 0.226.
- **[Netflix dashboard](https://github.com/AmanMalik06/netflix-dashboard-powerbi)**: an interactive Power BI report on genres, ratings and release trends.

### What I work with

- **Analysis:** SQL (DuckDB, window functions, CTEs), Python (pandas, NumPy), Excel, Power BI (DAX, data modelling), Streamlit, Jupyter
- **Stats & ML:** A/B testing, cohort and RFM analysis, time-series forecasting, scikit-learn, LightGBM, SHAP, TensorFlow/Keras
- **Other:** Git, Django, FastAPI, Docker, C/C++

### Experience

- Machine Learning Intern, 1Stop.ai (Wipro-funded)
- Cyber Security Intern, Infosys Springboard
- Full Stack Development Intern, Skill Dzire

Right now I'm working through the Advanced Data Analytics course at Sharpener and adding new projects here as I go.
