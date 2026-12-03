# FraudShield – Credit Card Fraud Detection using Machine Learning

FraudShield is a machine learning-based credit card fraud detection project that identifies potentially fraudulent transactions using transaction patterns and customer spending behaviour. It uses Logistic Regression to classify transactions and provides an interactive Streamlit interface for testing individual transactions.

## Overview

Credit card fraud detection is a classification problem where the objective is to distinguish legitimate transactions from fraudulent ones.

This project builds a machine learning pipeline that processes transaction-related features, trains a classification model, evaluates its performance, and deploys it through a Streamlit application.

The model also generates fraud probabilities, allowing users to understand the predicted risk associated with a transaction.

## Key Features

- **Transaction Classification:** Predicts whether a transaction is fraudulent or legitimate.
- **Data Preprocessing:** Handles numerical and binary features using appropriate preprocessing techniques.
- **Machine Learning Pipeline:** Combines preprocessing and Logistic Regression into a single Scikit-learn pipeline.
- **Class Imbalance Handling:** Uses class-weight balancing during model training.
- **Model Evaluation:** Evaluates predictions using precision, recall, F1-score, confusion matrix, and PR-AUC.
- **Fraud Probability:** Provides a probability score for each transaction.
- **Risk Categorization:** Displays Low, Medium, or High risk based on the predicted fraud probability.
- **Interactive Interface:** Allows users to enter transaction details and obtain predictions through Streamlit.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Scikit-learn | Preprocessing, model training and evaluation |
| Logistic Regression | Classification algorithm |
| Joblib | Saving and loading the trained model |
| Streamlit | Interactive application |

## Dataset

The project uses transaction data containing 1,000,000 records and 8 columns.

The dataset includes the following features:

| Feature | Description |
|---|---|
| distance_from_home | Distance of the transaction from the cardholder's home |
| distance_from_last_transaction | Distance from the previous transaction |
| ratio_to_median_purchase_price | Transaction amount relative to the median purchase price |
| repeat_retailer | Indicates whether the transaction occurred at a repeat retailer |
| used_chip | Indicates whether a card chip was used |
| used_pin_number | Indicates whether a PIN was used |
| online_order | Indicates whether the transaction was online |
| fraud | Target variable indicating fraudulent or legitimate transactions |

The target variable is `fraud`, where 1 represents a fraudulent transaction and 0 represents a legitimate transaction.

**Class distribution:**
- Legitimate transactions: approximately 91.26%
- Fraudulent transactions: approximately 8.74%

This imbalance makes recall and precision particularly important evaluation metrics.

*Note: The dataset file is not currently included in the GitHub repository.*

## Model Development

### 1. Data Preprocessing

- Separated input features and the target variable.
- Split the dataset into training and testing sets using an 80:20 ratio.
- Used stratified sampling to maintain class distribution.
- Applied median imputation and StandardScaler to numerical features.
- Applied most-frequent imputation to binary features.

### 2. Model Training

Logistic Regression was selected as the classification algorithm.

The model was implemented using a Scikit-learn Pipeline and ColumnTransformer to combine preprocessing and classification into one workflow.

The model uses:

- `class_weight='balanced'` to account for class imbalance.
- `max_iter=500` for model convergence.

### 3. Model Evaluation

The trained model was evaluated using:

- Precision
- Recall
- F1-score
- Accuracy
- Confusion Matrix
- Precision-Recall AUC (PR-AUC)

**Recorded model results:**

| Evaluation Metric | Result |
|---|---:|
| Accuracy | 93.47% |
| Fraud Precision | 57.71% |
| Fraud Recall | 94.80% |
| Fraud F1-score | 71.75% |
| PR-AUC | 75.72% |

The model achieves high recall for fraudulent transactions, meaning it identifies a large proportion of actual fraud cases. However, its precision indicates that some legitimate transactions may also be flagged as fraudulent.

## Streamlit Application

The trained model is integrated into an interactive Streamlit application.

Users can enter transaction details, including:

- Distance from home
- Distance from the last transaction
- Purchase amount relative to typical spending
- Repeat retailer status
- Chip usage
- PIN usage
- Online order status

After clicking the **Predict** button, the application displays:

1. Fraud probability.
2. Predicted transaction classification.
3. Risk level.

The risk levels are determined using the following thresholds:

| Fraud Probability | Risk Level |
|---|---|
| Below 0.30 | Low |
| 0.30 to below 0.70 | Medium |
| 0.70 and above | High |

## Project Structure

```text
FraudShield/
│
├── README.md
├── frauddetection.ipynb
├── fraud_model.joblib
└── streamlit_app.py
```

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/tanishka2209/FraudShield.git
cd FraudShield
```

### 2. Install dependencies

```bash
pip install pandas numpy matplotlib scikit-learn joblib streamlit jupyter
```

### 3. Run the Streamlit application

```bash
streamlit run streamlit_app.py
```

The application will open in your browser.

**Note:** The trained model file `fraud_model.joblib` must be present in the project directory. To retrain the model using the notebook, place the dataset file named `card_transdata.csv` in the working directory and execute the notebook.

## Limitations

- The model is based on a limited set of transaction-related features.
- False positives and false negatives are possible.
- Risk thresholds are predefined and may require adjustment for different use cases.
- The application is a student portfolio demonstration and is not intended for deployment as a production banking fraud detection system.

## Future Improvements

- Experiment with additional classification algorithms.
- Explore techniques for handling imbalanced datasets.
- Improve fraud detection precision while maintaining high recall.
- Introduce more comprehensive model evaluation and explainability.
- Enhance the application with additional transaction insights.

## Author

**Tanishka Jain**

GitHub: [@tanishka2209](https://github.com/tanishka2209)

Project Repository: [FraudShield](https://github.com/tanishka2209/FraudShield)
