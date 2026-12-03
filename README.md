# Comparative Analysis of Regression Models for California Housing Price Prediction

An independent machine learning project comparing four regression algorithms on the California Housing dataset, with an additional experiment investigating the effect of IQR-based outlier capping on model performance.

## Project Overview

The objective of this project is to compare different regression algorithms for predicting California housing prices and investigate how outlier treatment affects their predictive performance.

## Dataset

- **Dataset:** California Housing Dataset
- **Source:** Scikit-learn
- **Observations:** 20,640
- **Input features:** 8
- **Target variable:** `MedHouseVal`

The target represents median house value in units of $100,000.

## Machine Learning Models

Four regression algorithms were implemented:

1. Linear Regression
2. Ridge Regression
3. Random Forest Regression
4. Gradient Boosting Regression

## Methodology

The project followed these steps:

1. Dataset loading and exploratory data analysis.
2. Missing-value and statistical analysis.
3. Feature correlation and distribution analysis.
4. Train-test split using an 80:20 ratio.
5. Feature scaling for linear models.
6. Training and evaluation of four baseline regression models.
7. Identification of potential outliers using the Interquartile Range (IQR) method.
8. Outlier capping using training-derived IQR boundaries.
9. Retraining and evaluating all four models on the capped dataset.
10. Comparing model performance before and after outlier treatment.

## Evaluation Metrics

The models were evaluated using:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score

## Experimental Results

| Model | Dataset | MAE | RMSE | R² |
|---|---|---:|---:|---:|
| Linear Regression | Original | 0.5332 | 0.7456 | 0.5758 |
| Ridge Regression | Original | 0.5332 | 0.7456 | 0.5758 |
| Random Forest | Original | 0.3277 | 0.5060 | 0.8046 |
| Gradient Boosting | Original | 0.3716 | 0.5422 | 0.7756 |
| Linear Regression | Capped | 0.4964 | 0.6761 | 0.6512 |
| Ridge Regression | Capped | 0.4964 | 0.6761 | 0.6512 |
| Random Forest | Capped | 0.3292 | 0.5066 | 0.8041 |
| Gradient Boosting | Capped | 0.3703 | 0.5399 | 0.7776 |

## Key Findings

- Random Forest achieved the best performance on the original dataset, with an R² score of 0.8046.
- Ridge Regression and Linear Regression produced almost identical results.
- IQR-based outlier capping improved the performance of the linear models.
- Random Forest performance remained nearly unchanged after capping.
- Gradient Boosting showed a slight improvement after capping.

## Conclusion

Among the four evaluated algorithms, Random Forest achieved the best predictive performance on the original California Housing dataset.

The outlier treatment experiment also demonstrated that preprocessing decisions can affect different regression algorithms differently.

This project provided practical experience with exploratory data analysis, regression modelling, feature preprocessing, model evaluation, and comparative experimentation.

## Limitations and Future Work

- Hyperparameter tuning has not yet been performed.
- Cross-validation can be incorporated to obtain more robust model comparisons.
- Further experiments can investigate alternative outlier-treatment techniques.
- Additional regression algorithms can be evaluated.

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Type

Independent applied machine learning project.
