# Results & Limitations Write-Up (Project 4)

> *(Run `Titanic_ML_Classifier_Project_04.ipynb` in Google Colab and replace the `__` blanks with your exact printed results.)*

## Prediction Task
Predict whether a Titanic passenger survived (`survived`) from four features: ticket class (`pclass`), gender (`sex`), age (`age`), and ticket fare (`fare`).

## Results Summary
- **Majority-Class Baseline Accuracy:** `__` (always predicting the most common outcome in the training set)
- **Decision Tree (`max_depth=4`) Test Accuracy:** `__` | **Test MSE:** `__`
- **Logistic Regression Test Accuracy (comparison):** `__`
- **Confusion Matrix (Test Set, 179 passengers):**
  - True Negatives (correctly predicted not survived): `__`
  - False Positives (predicted survived, actually did not): `__`
  - False Negatives (predicted not survived, actually survived): `__`
  - True Positives (correctly predicted survived): `__`
- **Top Features:** `__` (`__`) and `__` (`__`) contributed the most to the Decision Tree splits.
- **Overfitting Check (`max_depth` 1–12):** Test accuracy peaked at `max_depth=__` (`__`), while deeper trees kept increasing training accuracy without helping test accuracy.

## Limitations
1. **Small Dataset & Single Split:** With 891 passengers total (179 in the test set), a single train/test split can be noisy; cross-validation would give a more reliable score.
2. **Limited Feature Set & Imputation:** Only 4 features were included (`sibsp`, `parch`, and `embarked` were excluded), and missing `age` values had to be imputed using the training median.
