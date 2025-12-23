# Forecasting Party Affiliation Using Congressional Trading Data

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![Scikit-Learn](https://img.shields.io/badge/Library-Scikit--Learn-orange)
![Pandas](https://img.shields.io/badge/Library-Pandas-150458)

## Overview
In this project we apply ML methods to financial disclosures from both U.S. Chambers of Congress (House & Senate). The goal is to illuminate differences in **financial trading behavior** (e.g. sector choice, stock selection, transaction amounts/types, trading volume, etc.) which contain enough signal to forecast a representative's **party alignment** (Democrat vs Republican).

The project compares three **supervised learning** classifiers, and includes an additional **unsupervised clustering** method (DBSCAN). The resulting analysis will explore any structural comparisons in the portfolios of opposing parties.

## 🎯 Objectives
* **Data Cleaning:** Normalize ticker symbols (e.g., FB -> META) and resolve missing Sector data using the `yfinance` API.
* **Feature Engineering:** Log-transform transaction amounts and One-Hot Encode categorical variables (Transaction Type, Sector).
* **Unsupervised Discovery:** Use **DBSCAN** to find natural clusters in trading behavior without knowing the party labels.
* **Supervised Prediction:** Train Logistic Regression, Random Forest, and Gradient Boosting models to predict party affiliation.

## 📊 Summary of Results

| Model | Type | Accuracy | F1 Score | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **Logistic Regression** | Supervised | **68.3%** | **0.603** | Best overall performance. |
| **Gradient Boosting** | Supervised | 68.2% | 0.579 | Strong predictive power, runner-up. |
| **DBSCAN** | Unsupervised | 60.0% | 0.577 | high F1 score relative to RF. |
| **Random Forest** | Supervised | 65.3% | 0.575 | Lowest performance among classifiers. |

### 💡 Insights
* **Trading is Partisan (mostly):** Achieving ~68% accuracy suggests there are distinct "Democrat" and "Republican" trading patterns, likely driven by sector preferences (e.g., Energy vs. Tech) or trade timing.
* **The "Unsupervised" Surprise:** DBSCAN achieved a competitive F1 score (0.577) without ever seeing the party labels. This proves that the data naturally separates into distinct behavioral groups that correlate with political ideology.
* **The Overlap:** 60-68% accuracy is far from perfect. A significant portion of Congress trades in a "bipartisan" manner (standard blue-chip stocks), making them indistinguishable by financial data alone.

## 🛠️ Installation & Usage

### Prerequisites
* Python 3.8+
* Jupyter Notebook

### Setup
1.  Clone the repository:
    ```bash
    git clone [https://github.com/yourusername/capitol-gains.git](https://github.com/yourusername/capitol-gains.git)
    ```
2.  Install dependencies:
    ```bash
    pip install pandas numpy scikit-learn yfinance matplotlib
    ```

### Running the Analysis
The core analysis is contained in `Con.ipynb` (or your filename).
1.  Launch Jupyter: `jupyter notebook`
2.  Open the notebook and run all cells.
    * *Note:* The DBSCAN section includes a safety sampler (`MAX_SAMPLES=10000`) to prevent crashing on large datasets.

## 📂 Project Structure
