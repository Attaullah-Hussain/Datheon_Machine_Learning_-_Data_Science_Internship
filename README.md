# Datheon Machine Learning & Data Science Internship

This repository contains my completed projects and deliverables for the **Datheon Machine Learning & Data Science Internship**.

## Repository Structure

* **`Task_1_Classification_Pipeline/`**: Multi-class supervised classification pipeline on the Iris dataset (`iris.csv`) using Scikit-Learn. Includes exploratory pairplots, an 80/20 train-test split, feature normalization with `StandardScaler`, Logistic Regression vs. Decision Tree benchmarking (accuracy, precision, recall, F1-score), confusion matrix heatmaps, and decision boundary visualizations.
* **`Task_2_Housing_Price_Prediction/`**: Continuous regression pipeline predicting California median house values (`housing.csv`). Includes missing-value imputation, interaction feature engineering, correlation heatmaps, `StandardScaler` and `OneHotEncoder` preprocessing, OLS, Ridge (L2), and Lasso (L1) models tuned with `GridSearchCV`, RMSE/MAE/$R^2$ comparison, and predicted-vs.-actual plus residual error plots.

## Tools & Technologies Used

* **Programming Language:** Python
* **Libraries:** Scikit-Learn, Pandas, NumPy, Matplotlib, Seaborn
* **Notebook Environment:** Jupyter Notebook / Google Colab

## How to Run the Notebooks

1. Open any `.ipynb` file in **Google Colab** or local **Jupyter Notebook**.
2. Ensure the corresponding `.csv` dataset (`iris.csv` or `housing.csv`) is in the working directory or uploaded to session storage.
3. Run all cells sequentially from top to bottom to reproduce the metrics and charts.
