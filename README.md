# House Price Prediction | Ames Housing

[![Open in Google Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Nishant-Itankar/House-Price-Prediction/blob/main/House_Price_Prediction_Capstone.ipynb)
![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-Machine%20Learning-orange?logo=scikitlearn)
![Project](https://img.shields.io/badge/Project-Regression-success)

An end-to-end machine learning project that explores residential property data and builds regression models to predict house sale prices. Using the Ames Housing dataset, the project covers exploratory data analysis, data cleaning, feature engineering, preprocessing, model training, evaluation, and model interpretation.

## Project overview

The objective is to estimate a property's sale price from its characteristics, such as overall quality, living area, location, construction year, and garage or basement features.

- **Dataset:** Ames Housing
- **Observations:** 1,460
- **Features:** 80 predictors (81 columns including the target)
- **Target:** `SalePrice`
- **Problem type:** Supervised machine learning — regression

## Project workflow

1. Load and inspect the dataset.
2. Perform exploratory data analysis (EDA).
3. Analyze and handle missing values.
4. Engineer useful property-related features.
5. Preprocess numerical and categorical variables.
6. Train and compare regression models.
7. Evaluate models on a held-out test set using MAE, RMSE, and R².
8. Review predictions, residual diagnostics, and feature importance.

## Models evaluated

- Linear Regression
- Ridge Regression
- Gradient Boosting Regressor
- Random Forest Regressor

## Model performance

The following results are from the **held-out test set**. Error metrics are shown in USD and rounded to two decimal places.

| Model | MAE (USD) | RMSE (USD) | R² |
|---|---:|---:|---:|
| **Linear Regression** | **14,894.62** | **22,745.15** | **0.9326** |
| Ridge Regression | 16,393.36 | 25,058.58 | 0.9181 |
| Gradient Boosting | 16,102.43 | 29,373.26 | 0.8875 |
| Random Forest | 17,380.95 | 30,387.70 | 0.8796 |

**Best results in this comparison:** Linear Regression achieved the lowest MAE and RMSE and the highest R². The metrics are reported as produced by the notebook; the CSV's `Selected Model` flag was `False` for all four rows.

- **MAE:** average absolute prediction error; lower is better.
- **RMSE:** penalizes larger prediction errors more heavily; lower is better.
- **R²:** proportion of target variance explained by the model; higher is better.

## Project screenshots

The following gallery uses the exported notebook visualizations stored in `Screenshots/`.

### Sale price distribution
![SalePrice distribution](Screenshots/saleprice_distribution.png)

### Feature correlation
![Feature correlation](Screenshots/feature_correlation.png)

### Sale price by overall quality
![Sale price by overall quality](Screenshots/price_by_quality.png)

### Model comparison
![Model comparison](Screenshots/model_comparison.png)

### Actual vs. predicted prices
![Actual vs predicted](Screenshots/actual_vs_predicted.png)

### Residual diagnostics
![Residual diagnostics](Screenshots/residual_diagnostics.png)

## Repository structure

```text
House-Price-Prediction/
├── House_Price_Prediction_Capstone.ipynb
├── data.csv
├── model_results.csv
├── README.md
└── Screenshots/
    ├── actual_vs_predicted.png
    ├── feature_correlation.png
    ├── model_comparison.png
    ├── price_by_quality.png
    ├── residual_diagnostics.png
    └── saleprice_distribution.png
```

## Run the project

### Google Colab

1. Click the **Open in Google Colab** badge at the top of this README.
2. Upload `data.csv` to the Colab session, or place it in the location expected by the notebook.
3. Run the notebook cells from top to bottom.
4. Review the EDA charts, model metrics, predictions, and diagnostics.

### Run locally

Clone the repository and install the required packages:

```bash
git clone https://github.com/Nishant-Itankar/House-Price-Prediction.git
cd House-Price-Prediction
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
jupyter notebook
```

Keep `data.csv` in the location configured in the notebook.

## Tools and technologies

- **Language:** Python
- **Data analysis:** Pandas, NumPy
- **Visualization:** Matplotlib, Seaborn
- **Machine learning:** Scikit-learn
- **Environment:** Google Colab / Jupyter Notebook
- **Version control:** Git and GitHub

## Limitations and future improvements

- Validate the approach on additional housing datasets to assess generalization.
- Explore additional algorithms and systematic hyperparameter optimization.
- Investigate feature selection and its effect on model performance.
- Consider how differences in location, market conditions, and time affect predictions when applying the model beyond the Ames dataset.

## Acknowledgement

The Ames Housing dataset was compiled by Dean De Cock for data science education. The dataset is commonly used as a richer alternative to the Boston Housing dataset.

---

**Project repository:** [Nishant-Itankar / House-Price-Prediction](https://github.com/Nishant-Itankar/House-Price-Prediction)

