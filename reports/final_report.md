# Caishen Financial Fraud Detection Report

## 1. Which insights did you gain from your EDA?

The EDA had a severe imbalance between fraudulent and non-fraudulent transactions, making accuracy alone an unreliable measure of model fitting. Fraud was concentrated in specific transaction types, with transfer having the highest fraud rate (0.77%), followed by CASH_OUT (0.18%). Transaction amount had the strongest correlation with fraud (0.077), while 'step' had a weaker positive correlation (0.032). The account balance variables had correlations close to zero, suggesting that no single numerical variable strongly explained fraud. Overall, these findings suggest that fraud detection may depend on interactions and nonlinear patterns among multiple transaction features, supporting the use of a Random Forest classifier.

## 2. How did you determine which columns to drop or keep?

I dropped 'nameOrig' and 'nameDest' because they are unique account identifiers and do not provide meaningful predictive information for the model. I kept the remaining features because they describe important transaction characteristics, including transaction type, amount, timing, and account balances. My EDA showed that transaction type and amount had the strongest relationships with fraud, so these variables were retained. I also kept 'isFlaggedFraud' because it represents the bank's existing fraud detection rule and could provide useful information for comparison.

## 3. Which hyperparameter tuning strategy did you use?

I used RandomizedSearchCV instead of GridSearchCV because the dataset contains over 6.3 million transactions. With such a expansive dataset, using RandomizedSearchCV was the better option. RandomizedSearchCV allowed me to test a selected number of combinations more efficiently while still identifying effective hyperparameters for the Random Forest model.

## 4. How did your model's performance change after discovering optimal hyperparameters?

The initial Random Forest model achieved an F1 score of 0.8735. After hyperparameter tuning, the model's best cross-validation F1 score was 0.8379. This indicates that the tuned model did not improve upon the initial model's F1 performance during cross-validation.

## 5. What was your final F1 Score? What is your interpretation of precision vs recall?

The initial Random Forest model achieved an F1 score of 0.8735. The best cross-validation F1 score from hyperparameter tuning was 0.8379. Precision measures how many transactions predicted as fraudulent were actually fraudulent, while recall measures how many actual fraudulent transactions the model successfully identified. For fraud detection, recall is especially important because false negatives represent fraudulent transactions that the bank failed to detect. However, precision is also important because too many false positives could cause legitimate transactions to be incorrectly flagged for review
