# Forecasting Party Affiliation Using Congressional Trading Data

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![Scikit-Learn](https://img.shields.io/badge/Library-Scikit--Learn-orange)
![Pandas](https://img.shields.io/badge/Library-Pandas-150458)

## Overview
In this project we apply ML methods to financial disclosures from both U.S. Chambers of Congress (House & Senate). The goal is to illuminate differences in **financial trading behavior** (e.g. sector choice, stock selection, transaction amounts/types, trading volume, etc.) which contain enough signal to forecast a representative's **party alignment** (Democrat vs Republican).

The project compares three **supervised learning** classifiers, and includes an additional **unsupervised clustering** method (DBSCAN). The resulting analysis will explore any structural comparisons in the portfolios of opposing parties.

## Objectives
* **Data Cleaning:** Normalized ticker symbols and resolved missing Sector data using the S&P 500.
* **Feature Engineering:** Log-transformed transaction amounts and One-Hot Encoded categorical variables (Transaction Type, Sector).
* **Unsupervised Discovery:** Used **DBSCAN** to find clusters in trading data without knowledge of the party labels.
* **Supervised Prediction:** Trained Logistic Regression, Random Forest, and Gradient Boosting models to predict party affiliation.

## Summary of Results

| Model | Type | Accuracy | F1 Score | ROC-AUC | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Logistic Regression** | Supervised | **68.3%** | **0.603** | **0.728** | Best overall performance. |
| **Gradient Boosting** | Supervised | 68.2% | 0.579 | 0.724 | Strong predictive power, runner-up. |
| **DBSCAN** | Unsupervised | 60.0% | 0.577 | N/A | high F1 score relative to RF. |
| **Random Forest** | Supervised | 65.3% | 0.575 | 0.683 | Lowest performance among classifiers. |

### Insights
* **Trading is Partisan (somewhat):** Achieving ~68% accuracy suggests "Democrat" and "Republican" trading patterns are discernable, largely driven by sector preference (tech vs energy), date/time disclosed, and chamber (Senate vs House)
* **Surprising Unsupervised Performance:** DBSCAN achieved a competitive F1 score (0.577). This proves that the data naturally separates into distinct behavioral groups that correlate with political ideology
* **Linearity of the Data:** The success of the Logistic Regression model suggests that the data is highly linear with respect to the selected features. Logistic Regression produced an impressive ROC-AUC score of 0.728, the highest of all the classifier methods used
* **The Overlap:** 60-68% accuracy is not as high as we'd hope. The majority of congress (minus a select few representatives) trades in a "bipartisan" fashion (standard blue-chip stocks) with marginal differences from the average investor, making their affiliation indistinguishable solely using financial data. 

## Usage

### Prerequisites
* Python 3.8+
* Excel

### Setup
1.  Clone the repository
2.  Install dependencies:
    ```bash
    pip install pandas numpy scikit-learn matplotlib json re seaborn plotly
    ```

### Analysis
The core analysis is contained in `Congressional-Trading-Patterns.ipynb`.
1. Open the file and run all cells

## Future Considerations
* **Hybrid Modeling:** Using the Cluster ID from DBSCAN as a feature in the Logistic Regression + other methods for boosting the accuracies above 80%
* **Performance Tracking:** Calculating the actual ROI (as opposed to just frequency and volume of trades) of these portfolios to see if one party (or individual representative) consistently outperforms the market
