# Mobile_Money_Stress
A Machine learning project that predicts whether a customer gets stressed financially or not from given data.
# Predicting Financial Stress from Mobile Money Data

**Course:** [Data Science and Machine learning] | **Team:** [Mwanret James Panji (Number 82)] | **Tutor:** [Mr Isreal Odeojo]

## The problem
Using six months of mobile money activity, predict which customers are likely
to experience financial stress in the next 30 days. Predictions are scored
by Log Loss (60%) and ROC-AUC (40%).

## What's in this repository
- `mobile_money_stress_simple.ipynb` - the notebook with all the code,
  explanations and results.
- `README.md` - this file.

The dataset is not included.

## How to run it
1. Open the notebook in Google Colab.
2. Choose Runtime > Run all.
3. When the upload box appears, select both `Train.csv` and `Test.csv`.
4. The last cell downloads `submission.csv`.

## Approach
1. **Baseline:** guess the same 15% stress chance for every customer.
2. **New columns:** compare the first 3 months with the last 3 months for
   money in, money out and balance, because stress tends to show up as a
   change in behaviour.
3. **Model:** LightGBM, checked with 5-fold cross-validation.
4. **Comparison:** also tried logistic regression, a simpler model.

## Results (cross-validation on the training data)
| Model | Log loss (lower is better) | AUC (higher is better) |
|---|---|---|
| Baseline (15% for everyone) | 0.4227 | 0.50 |
| Logistic regression | 0.3742 | 0.754 |
| LightGBM | 0.2491 | 0.908 |

## Limitations
- I assumed month 6 is the most recent month and month 1 the oldest.
- The model settings were not tuned.  The dials on the settings are honest and reasonable guesses and I did not try changing it one after the other to see how it affects my end score.
- I did not test how much each new column helps on its own. All the columns were added all at once and not individually to see how it affects the output individually.


