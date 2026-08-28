<div align="center">

<img src="assets/profile-hero.svg" alt="Haidar Labib Izzakif — Data Science Graduate" width="100%" />

<br/>

[ **Portfolio** ](https://haidarlabibizzakif.my.id) &nbsp;•&nbsp; [ **LinkedIn** ](https://www.linkedin.com/in/haidar-labib-izzakif) &nbsp;•&nbsp; [ **Email** ](mailto:izzakief280@gmail.com) &nbsp;•&nbsp; [ **GitHub Repositories** ](https://github.com/haidarlabib?tab=repositories)

<br/>

```
[ 01 ABOUT ](#01--about)  •  [ 02 FOCUS ](#02--what-i-work-with)  •  [ 03 PROJECTS ](#03--selected-work)  •  [ 04 TOOLKIT ](#04--technical-toolkit)  •  [ 05 EXPERIENCE ](#05--practical-experience)  •  [ 06 EDUCATION ](#06--education)  •  [ 07 CONNECT ](#07--connect)
```

</div>

<br/>

---

## 01 / ABOUT

I am a Data Science graduate from **Universitas Bhayangkara Jakarta Raya** (GPA: **3.61 / 4.00**) with a practical focus across the end-to-end data lifecycle — from cleaning, validating, and organizing raw transaction data to statistical modeling, machine learning, and building interactive analytical tools.

My project portfolio spans econometric price elasticity and demand forecasting, transaction association rule mining, interpretable predictive screening, and deep generative learning experiments. I enjoy solving real-world analytical problems through structured methodologies, clean code, and verifiable metrics.

---

## 02 / WHAT I WORK WITH

* **Data Analytics & Reporting:** Exploratory Data Analysis (EDA), data cleaning, statistical hypothesis testing, business reporting, and interactive visualizations with **Python (Pandas, NumPy, Plotly)**, **Power BI**, and **Microsoft Excel**.
* **Machine Learning & Modeling:** Regression analysis, demand forecasting, classification, feature engineering, and Association Rule Mining with **Scikit-learn**, **Statsmodels**, and **KNIME**.
* **Data Engineering & Persistence:** SQL querying, data validation workflows, database design (**MySQL**, **SQLite**), embedded storage (**Isar NoSQL**), and serverless API integrations (**Google Apps Script / Sheets API**).
* **Data Management & Administration:** Data entry, record verification, data correction, and administrative documentation standards (handled 100+ daily participant records at **BPJS Ketenagakerjaan**).

---

## 03 / SELECTED WORK

### 01. Price Elasticity & Demand Forecasting Engine — Toko Virend
*Econometric analysis and demand modeling of retail transaction data to evaluate price sensitivity and support pricing decisions.*

<div align="center">
  <img src="assets/price-elasticity-arch.svg" alt="Price Elasticity & Demand Forecasting Pipeline" width="100%" />
</div>

<br/>

* Cleaned and preprocessed **6,203 sales transaction records** across five diaper product categories to examine price-demand relationships.
* Developed **Log-Log Regression models** to estimate the Price Elasticity of Demand and **Semi-Log Regression models** for sales volume forecasting.
* Evaluated model accuracy and statistical significance using **MAE**, **RMSE**, and **MAPE** error metrics.
* Simulated **+5%, +10%, and +15% price increases** to estimate projected changes in customer demand, total revenue, and gross profit for pricing decision support.
* Deployed the analytical model as a web application using a Python backend API on Railway and a lightweight web interface for interactive simulation.

`Python` `Pandas` `NumPy` `Statsmodels` `Scikit-learn` `PHP` `MySQL` `Railway`  
**[ ➔ Explore Repository: Elasticity Analysis ](https://github.com/haidarlabib/Elasticity-with-DoubleLog-Regression)** &nbsp;•&nbsp; **[ ➔ Explore Repository: Web Interface ](https://github.com/haidarlabib/tokovirend)**

<details>
<summary><b>🔍 View Methodological Summary &amp; Simulation Notes</b></summary>

<br/>

* **Log-Log Formulation:** $\ln(Q) = eta_0 + eta_1 \ln(P) + \epsilon$, where $eta_1$ represents constant price elasticity.
* **Semi-Log Formulation:** $\ln(Q) = lpha_0 + lpha_1 P + \epsilon$, modeling percentage volume changes per nominal price step.
* **Validation:** Residual diagnostics and standard statistical significance tests to confirm coefficient reliability before running pricing simulations.

</details>

<br/>
<hr/>
<br/>

### 02. Customer Purchasing Behavior & Basket Analysis — Nurul Fikri Academy
*Market basket analysis of retail transaction data to discover purchasing affinities and design targeted promotions.*

* Preprocessed and structured a transaction dataset of **21,567+ records** for association rule analysis.
* Constructed an end-to-end **Association Rule Mining workflow in KNIME** using **Support**, **Confidence**, and **Lift** metrics to isolate meaningful product relationships.
* Examined purchasing trends across daily, seasonal, and time-based customer buying windows.
* Generated **9 targeted promotional bundle packages** and **12 bonus-item recommendations** to optimize average order value.

`KNIME` `Association Rule Mining` `Data Preprocessing` `Data Visualization`

<br/>
<hr/>
<br/>

### 03. Interpretable Wine Quality Intelligence Platform
*Interpretable Machine Learning classification platform designed for laboratory quality screening.*

<div align="center">
  <img src="assets/wine-quality-arch.svg" alt="Wine Quality Machine Learning Pipeline" width="100%" />
</div>

<br/>

* Structured a 9-stage ML framework over **3,961 clean unique observations** with standardized feature scaling (`StandardScaler`) and stratified 80/20 train-test splitting (793 test samples).
* Developed an interpretable Logistic Regression model with standardized odds ratios ($eta$-coefficients): identified residual sugar ($eta = +1.0000$, $	ext{OR} = 2.72$, $+171.8\%$ odds per 1 SD) and density ($eta = -1.3981$, $	ext{OR} = 0.25$, $-75.3\%$ odds per 1 SD) as key quality drivers.
* Evaluated classification performance, achieving **82.36% ROC-AUC**, **82.47% test accuracy** (vs. 79.19% baseline), and **94.6% specificity** on standard table wines.
* Built an interactive **Streamlit** application featuring radar profile charts, batch CSV schema validation, and real-time confusion matrix analytics.

`Python` `Scikit-learn` `Pandas` `Plotly` `Streamlit`  
**[ ➔ Explore Repository ](https://github.com/haidarlabib/wine-quality)** &nbsp;•&nbsp; **[ ➔ View Training Pipeline Code ](https://github.com/haidarlabib/wine-quality/blob/main/model/train_and_export_model.py)**

<br/>
<hr/>
<br/>

### 04. Batik AI Generative Studio — Model Quality Improvement
*Unsupervised Deep Learning project exploring synthetic pattern generation and empirical evaluation.*

<div align="center">
  <img src="assets/batik-gan-arch.svg" alt="Batik-Gan Deep Learning Pipeline" width="100%" />
</div>

<br/>

* Curated a structured dataset of **1,216 authentic batik images** partitioned into an **80/20 anti-leakage group split** (972 train / 244 test).
* Built an **Improved DCGAN** architecture ($128 	imes 128$ px) using Spectral Normalization for Lipschitz continuity, compared against a **StyleGAN2-ADA** implementation with dynamic augmentation probability ($r_t$).
* Evaluated generator output quantitatively, achieving a **Fréchet Inception Distance (FID) score of 2.95** with high pairwise $L_2$ diversity (16.21) and zero mode collapse.
* Deployed an interactive **Streamlit** research studio with seed reproduction controllers and batch ZIP export functionality.

`Python` `PyTorch` `Torchvision` `Streamlit` `DCGAN` `StyleGAN2-ADA`  
**[ ➔ Explore Repository ](https://github.com/haidarlabib/Batik-Gan)** &nbsp;•&nbsp; **[ ➔ Inspect Research Notebook ](https://github.com/haidarlabib/Batik-Gan/blob/main/notebooks/batik_gan_improvement.ipynb)**

<br/>
<hr/>
<br/>

### 05. Offline-First Inventory & Cloud Sync Engine — Haidar Plastik
*Mobile inventory management system built to ensure reliable data persistence in low-connectivity retail environments.*

<div align="center">
  <img src="assets/haidar-plastik-arch.svg" alt="Haidar Plastik Architecture Pipeline" width="100%" />
</div>

<br/>

* Implemented local ACID persistence using **Isar Embedded NoSQL Database** to guarantee zero workflow disruption when offline.
* Built a deterministic **FIFO Outbox Queue** (`SyncQueue`) with exponential backoff to handle pending cloud mutations.
* Developed an automated **3-way conflict resolution engine** (`conflictDiff`, `missingFromCloud`, `missingFromLocal`) to reconcile local records with a Google Sheets backend via serverless **Google Apps Script** endpoints.
* Added multi-tier price versioning (`RiwayatHarga`), SHA-256 backup verification, and vector PDF reporting.

`Flutter` `Dart` `Riverpod 2.0` `Isar NoSQL` `Google Apps Script` `Google Sheets API`  
**[ ➔ Explore Repository ](https://github.com/haidarlabib/haidar-plastik-inventory)** &nbsp;•&nbsp; **[ ➔ Read Architecture Document (PDF) ](https://github.com/haidarlabib/haidar-plastik-inventory/blob/main/DOKUMENTASI_ARSITEKTUR_SISTEM_HAIDAR_PLASTIK.pdf)**

---

## 04 / TECHNICAL TOOLKIT

* **Data & Analytics:** `Python` `Pandas` `NumPy` `SQL` `Microsoft Excel` `Power BI` `KNIME` `Exploratory Data Analysis` `Data Cleaning`
* **Machine Learning & Statistics:** `Scikit-learn` `Statsmodels` `Regression Analysis` `Demand Forecasting` `Classification` `Association Rule Mining` `PyTorch`
* **Databases & Persistence:** `MySQL` `SQLite` `Isar Embedded NoSQL` `Google Sheets API` `Data Validation`
* **Development & Tooling:** `Git` `GitHub` `Streamlit` `Flask` `PHP` `Flutter` `Next.js` `Railway` `VS Code`

---

## 05 / PRACTICAL EXPERIENCE

* **Administration Intern — BPJS Ketenagakerjaan**  
  *Bekasi, Indonesia · February 2025 – May 2025*
  * Handled participant registrations and cancellations for special insurance programs, processing records for **100+ participants daily**.
  * Performed high-accuracy data entry, validation, verification, and correction across administrative database systems.
  * Managed participant records, handled billing reminders, and maintained structured documentation standards.

* **Teacher (Teaching Program) — Pondok Pesantren Ar-Ridho Sentul**  
  *Bogor, Indonesia · May 2020 – July 2021*
  * Delivered structured instruction in computer literacy and Microsoft Excel fundamentals.
  * Trained students in data entry management, cell formatting, sorting, filtering, and analytical formulas (`SUM`, `AVERAGE`, `COUNT`, `IF`).

---

## 06 / EDUCATION

**Universitas Bhayangkara Jakarta Raya**  
*Bachelor of Data Science (Sarjana Komputer) · September 2022 – August 2026*  
**GPA: 3.61 / 4.00**  
*Core Areas: Data Analytics, Statistical Analysis, Machine Learning, Regression Analysis, Demand Forecasting, Data Cleaning & Preprocessing, Database Systems, Business Analytics.*

---

## 07 / CONNECT

* **Portfolio:** [haidarlabibizzakif.my.id](https://haidarlabibizzakif.my.id)
* **LinkedIn:** [linkedin.com/in/haidar-labib-izzakif](https://www.linkedin.com/in/haidar-labib-izzakif)
* **Email:** [izzakief280@gmail.com](mailto:izzakief280@gmail.com)
* **GitHub:** [github.com/haidarlabib](https://github.com/haidarlabib)

---

<div align="center">
<sub>Haidar Labib Izzakif · Data Science Graduate</sub>
</div>
