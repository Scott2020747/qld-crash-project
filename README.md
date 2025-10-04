# qld-crash-project
This project applies data cleaning, spatial analysis, and machine learning to Queensland road crash data (2001–2023). The goal is to identify persistent crash hotspots and build interpretable, calibrated models for predicting crash severity across regions and years.
Features

Data Pipeline: Load and harmonise six TMR crash datasets; filter invalid records; encode severity and derive time features.

Contextual Variables: Region–year rates for speeding, drink-driving, fatigue, vehicle defects, and driver demographics.

Spatial Analysis: Gi* hotspot clustering with maps of high-risk locations.

Statistical Summaries: Tables of variable distributions and cluster characteristics.

Machine Learning Models: Logistic regression, Random Forest, and XGBoost with calibration and SHAP interpretability.

Outputs:

Tables: Data sources, cluster summaries, variable summaries, model performance.

Figures: Hotspot maps, calibration curves, SHAP plots.

Tech Stack

Python, Jupyter

Libraries: pandas, geopandas, shapely, libpysal, esda, scikit-learn, xgboost, shap, matplotlib, seaborn

How to Run

Clone the repo.

Install dependencies:

pip install -r requirements.txt


Place raw crash datasets in data/.

Run the notebook to generate outputs in outputs/.
