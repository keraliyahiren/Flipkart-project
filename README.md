# Flipkart Customer Service Satisfaction Analysis

A data science project exploring customer support interactions and predicting customer satisfaction (CSAT) from service-related information.

## Project contents

| File | Description |
|---|---|
| `Flipkart_CSAT_ML_Submission_.ipynb` | Main notebook for data preparation, exploratory analysis, feature engineering, and model development |
| `Customer_support_data.csv` | Source dataset used by the notebook |
| `Flipkart_CSAT_Business_Presentation.pptx` | Business-oriented project presentation |

## Problem statement

Customer satisfaction is an important measure of customer support quality. This project studies patterns in support interactions and explores whether available interaction features can help classify customer satisfaction.

## Workflow

1. Load and inspect customer support data.
2. Assess data quality, missing values, and duplicates.
3. Explore issue categories, channels, shifts, tenure, response times, and CSAT scores.
4. Perform feature engineering and preprocessing.
5. Train and compare classification models.
6. Evaluate model performance using class-sensitive metrics.
7. Summarize findings and limitations.

## Technology stack

- Python
- Jupyter Notebook
- pandas and NumPy
- Matplotlib, Seaborn, and Plotly
- scikit-learn

## Getting started

Use Python 3.9 or later.

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
python -m pip install --upgrade pip
pip install pandas numpy matplotlib seaborn plotly scikit-learn jupyter
jupyter notebook
```

Open `Flipkart_CSAT_ML_Submission_.ipynb` and run the cells in order. The notebook references `Customer_support_data.csv`; keep the CSV in the expected working directory or update the notebook's data path.

## Data and privacy

The dataset file is approximately 20 MB. Confirm that you have the right to redistribute it before sharing this repository publicly. Remove any personal, confidential, or customer-identifying information before publication.

## Important interpretation note

Classification performance should be evaluated beyond overall accuracy, especially when CSAT classes are imbalanced. Review per-class precision, recall, F1-score, the confusion matrix, and the chosen decision threshold. Model results are exploratory and should not be treated as a production-ready customer decision system without further validation.

## Project presentation

See [Flipkart CSAT Business Presentation](Flipkart_CSAT_Business_Presentation.pptx).

## Author

**Hiren Keraliya**  
[GitHub](https://github.com/keraliyahiren) · [LinkedIn](https://linkedin.com/in/keraliyahiren/)
