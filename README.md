<div align="center">

<img src="https://github.com/adel-mahmoud-elazawy.png?size=200" width="112" alt="Adel Mahmoud" />

# Adel Mahmoud

**AI Engineering student · I build ML systems end to end**

<a href="https://www.linkedin.com/in/adel-mahmoud-elazawy"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" height="28" /></a>
<a href="https://github.com/adel-mahmoud-elazawy"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" height="28" /></a>

</div>

Third-year Artificial Intelligence Engineering student in Egypt. Most of what I do is the part of machine learning that decides whether a model is usable at all: cleaning the data, engineering the features, checking for leakage, then putting the result behind an API and a real interface.

## 🛠️ Tech stack

- **Languages** · Python, SQL (T-SQL), C
- **ML & data** · scikit-learn, pandas, NumPy, XGBoost, LightGBM, Matplotlib, Seaborn
- **Analytics** · Power BI (DAX, Power Query), Excel, SQL Server
- **Tools** · Jupyter, Git, GitHub

## 🚀 What I'm building now

<table>
<tr>
<td width="33%" valign="top">
<b>🩺 ED triage acuity app</b><br>
<sub>A FastAPI service around a saved scikit-learn pipeline, with a Next.js + TypeScript form that returns an acuity score from 1 (most severe) to 5.</sub>
</td>
<td width="33%" valign="top">
<b>🧮 Neural networks from scratch</b><br>
<sub>A fully connected network in NumPy, with backpropagation and gradient descent written by hand, trained on MNIST.</sub>
</td>
<td width="33%" valign="top">
<b>♻️ ReLink</b><br>
<sub>A working prototype of a circular-economy platform for Egypt, built with my team.</sub>
</td>
</tr>
</table>

## ⭐ Featured projects

<table>
<tr>
<td width="50%" valign="top">

<b>🏗️ <a href="https://github.com/adel-mahmoud-elazawy/Compressive-Strength_web">Concrete Compressive Strength Predictor</a></b><br>
Creativa ML course final project: <code>GradientBoostingRegressor</code> on 1,030 mix designs with four engineered ratios (water/cement, binder, water/binder, log age), flagging a mix STRONG or WEAK against the 33.72 MPa median. Gradio first, then FastAPI + Next.js.<br>
<sub>scikit-learn · GradientBoosting · feature engineering</sub>

</td>
<td width="50%" valign="top">

<b>🏥 <a href="https://github.com/adel-mahmoud-elazawy/ed-triage-web">ED Triage Acuity: full-stack ML app</a></b><br>
Triage acuity prediction as a web app: FastAPI with Pydantic validation and tests, a Next.js 15 + React 19 front end, and one saved scikit-learn pipeline carrying imputation, scaling and encoding. Returns an acuity score from 1 (most severe) to 5.<br>
<sub>scikit-learn · saved pipeline · validation and tests</sub><br>
<sub><i>Decision support only, not a medical device.</i></sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

<b>🚗 <a href="https://github.com/adel-mahmoud-elazawy/NTI_Final_project_driving_behavior_pipeline">Driving Behavior Classification Pipeline</a></b><br>
NTI final project: NORMAL / AGGRESSIVE / SLOW driving from accelerometer and gyroscope signals, with vector magnitudes, rolling-window statistics and segment-based time deltas feeding seven compared models.<br>
<sub>KNN · SVM · trees · Random Forest · XGBoost · LightGBM · AdaBoost</sub>

</td>
<td width="50%" valign="top">

<b>🚢 <a href="https://github.com/adel-mahmoud-elazawy/Assignment-01-Adel">Titanic: traditional models vs ensembles</a></b><br>
Twelve models on 891 rows, scored by 5-fold stratified cross-validation with scaling inside a pipeline. SVM led the traditional models at 0.820 CV accuracy, AdaBoost the ensembles at 0.817, and on a dataset this small that gap is within noise.<br>
<sub>scikit-learn · 12 models · stratified 5-fold CV</sub>

</td>
</tr>
<tr>
<td colspan="2" valign="top">

<b>🧠 <a href="https://github.com/adel-mahmoud-elazawy/Assignment-02-Adel">MNIST Neural Network from Scratch in NumPy</a></b><br>
A 784 → 128 → 64 → 10 network with no framework doing the work: ReLU, cross-entropy loss, manual backpropagation, mini-batch gradient descent. TensorFlow only downloads MNIST.<br>
<sub>NumPy · hand-written backprop · MNIST</sub>

</td>
</tr>
</table>

## ♻️ ReLink: waste to worth

[**ReLink**](https://github.com/adel-mahmoud-elazawy/ReLink) is a startup idea I'm building with my team: a platform linking the three sides of Egypt's recycling chain. The prototype is a working Arabic (RTL) web app, not a mockup.

- 🏭 **Businesses** register a load and see the estimated payout.
- 🚚 **Collectors** get a live map of nearby loads and issue a weighing ticket with gross/tare/net weight, a signature and a QR code.
- 🏗️ **Factories** buy aggregated bales and get a circularity certificate.
- 📈 Also in the app: an impact dashboard, role-isolated accounts, a demo mode and an admin view.
- 🧱 Static HTML/CSS/JS with a local state manager. Payments and the wallet are simulated, and optional Firebase sync is off by default.
- 📦 A second copy of the Egyptian version lives in [relink_zone_web](https://github.com/adel-mahmoud-elazawy/relink_zone_web).

## 📚 Other ML work

- 👥 **[Adult Income Classifier](https://github.com/adel-mahmoud-elazawy/-KNN_LogisticRegression_NaiveBayes_Classifier_Adult-)** · KNN, Logistic Regression and Naive Bayes on 48,842 census records; KNN (K=31, tuned by GridSearchCV) reached 86.27% accuracy and 0.915 ROC-AUC.
- 🏠 **[House Price Regression](https://github.com/adel-mahmoud-elazawy/House-price-LinearRegression-)** · `log1p` skewness handling, one-hot zipcodes, Ridge and Lasso (R² ≈ 0.778).
- 🚙 **[Car Evaluation Classifier](https://github.com/adel-mahmoud-elazawy/Car-Evaluation-Acceptability-Classifier)** · ordinal encoding, pruned trees.
- 🔍 **[Facebook Live Engagement Clustering](https://github.com/adel-mahmoud-elazawy/Facebook_Live_Engagement_Clustering.ipynb)** · K-Means, elbow and silhouette, PCA.
- 📐 **[Linear Regression notebooks](https://github.com/adel-mahmoud-elazawy/ML-Regression-Projects)** · airline delays and house prices.

## 📊 Data analysis & BI

- 📊 **[Walmart Sales Dashboard (Power BI)](https://github.com/adel-mahmoud-elazawy/data-analysis-with-Power-Bi)** · 500K+ records against temperature, fuel price, CPI and unemployment; DAX measures, star schema.
- 🛒 **[Supermarket Sales Dashboard (Power BI)](https://github.com/adel-mahmoud-elazawy/Power-BI-project)** · KPIs, monthly trends, product-line and branch performance, Power Query cleaning.
- 🗄️ **[Sales Analysis in SQL Server](https://github.com/adel-mahmoud-elazawy/data-analysis-with-SQL)** · window functions, CTEs and joins for running totals, YTD and year-over-year product performance.
- 📗 **[Car Sales Dashboard (Excel)](https://github.com/adel-mahmoud-elazawy/data-analysis-project-with-excel)** · refreshable Power Query ETL and an interactive dashboard over 23K+ records.
- 🐍 **[Car Sales EDA (Python)](https://github.com/adel-mahmoud-elazawy/data-analysis-with-python)** · cleaning, memory optimization, price correlations.
- 🧹 **[Customer Data Cleaning](https://github.com/adel-mahmoud-elazawy/clean-data-project)** · duplicates, bad ages and missing fields, then EDA on the cleaned set.

## 🧩 Earlier work

- 🌳 **[Decision Support System in C](https://github.com/adel-mahmoud-elazawy/data-structure-project)** · a binary tree asking yes/no questions to pick a device type; a data-structures exercise, not a product.
- 🤖 **[EcoLoop Bot](https://github.com/adel-mahmoud-elazawy/Eco_loop_bot)** · a Streamlit assistant scoped to the EcoLoop Campus waste project at Al Mansoura National University.

<div align="center">

<sub>Happy to talk ML pipelines, deployment, or the recycling problem in Egypt. Find me on <a href="https://www.linkedin.com/in/adel-mahmoud-elazawy">LinkedIn</a>.</sub>

</div>
