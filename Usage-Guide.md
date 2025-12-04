# Usage Guide

The `loan-risk-predictor` package can be used in two main ways: as a simple command-line tool to run the entire training pipeline, or as a Python library to use its functions in your own code.

## 1. Command-Line Usage

This is the most straightforward way to use the package. The command runs the full pipeline defined in the `train.py` module. This includes:
1.  Loading the dataset included with the package.
2.  Cleaning and preprocessing the data.
3.  Training the Decision Tree model.
4.  Printing the model's accuracy and a classification report.

**Command:**
```bash
python -m loan_risk_predictor.train
```
Example Output:

```text
Loading data...
Preprocessing data...
Training model...
Model Accuracy: 0.8754
Classification Report:
              precision    recall  f1-score   support
           0       0.88      0.99      0.93     44123
           1       0.49      0.08      0.14      6277
    accuracy                           0.88     50400
   macro avg       0.68      0.54      0.53     50400
weighted avg       0.83      0.88      0.83     50400
Training complete.
```

## 2. Programmatic (Library) Usage
For more control and integration into other projects, you can import the package's modules directly into your Python scripts. This allows you to use the data processing and model training functions independently.
The main functions you will use are:
- load_data(): Loads the training dataset.
- preprocess_data(df): Takes a DataFrame and returns the scaled features, target variable, and the fitted scaler/encoders.
- train_model(X, y): Takes features and a target and returns the trained model object.

Example Python Script (run.py):
```python
from loan_risk_predictor.data_preprocessing import load_data, preprocess_data
from loan_risk_predictor.model import train_model
def main():
"""
An example showing how to programmatically use the package's functions.
"""
print("--- Starting Custom Machine Learning Pipeline ---")

# Step 1: Load the raw data from the package
print("Loading data...")
raw_dataframe = load_data()
print(f"Successfully loaded data with shape: {raw_dataframe.shape}")

# Step 2: Preprocess the data
# This function handles cleaning, encoding, and scaling.
print("Preprocessing data...")
X_scaled, y, scaler, _ = preprocess_data(raw_dataframe)
print("Data preprocessing complete.")

# Step 3: Train the model
# The train_model function also handles the train-test split and evaluation.
print("Training the model...")
model = train_model(X_scaled, y)
print("Model training complete.")

# The `model` object is now a fully trained scikit-learn model.
# You can now use it for predictions on new data (after applying
# the same preprocessing steps with the saved `scaler`).
print("Trained model object is ready for use.")
print("--- Pipeline Finished ---")

if name == "main":
main()