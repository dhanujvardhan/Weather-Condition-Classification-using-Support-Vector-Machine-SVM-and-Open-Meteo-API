# Weather Condition Classification using Support Vector Machine (SVM)

## Objective

To classify weather conditions as Warm or Cool using meteorological data collected from the Open-Meteo API and an SVM classifier with the RBF kernel.

---

## API Documentation

https://open-meteo.com/

---

## Libraries Used

- Pandas
- NumPy
- Matplotlib
- Requests
- Scikit-learn

---

## Methodology

1. Collected weather data from the Open-Meteo API.
2. Converted the JSON response into a Pandas DataFrame.
3. Created the Weather_Class target variable.
4. Checked for missing values.
5. Encoded the target variable.
6. Split the dataset into 80% training and 20% testing.
7. Standardized the feature values using StandardScaler.
8. Built an SVM classifier using the RBF kernel.
9. Evaluated the model using Accuracy, Precision, Recall, F1-score, and Confusion Matrix.

---

## Results

- Accuracy: 98.70%
- Precision: 98.70%
- Recall: 100.00%
- F1-score: 99.35%

---

## Conclusion

The SVM classifier successfully classified weather conditions with excellent performance. Feature scaling significantly improved model effectiveness, while the RBF kernel enabled the model to classify non-linear patterns efficiently. The dataset was highly imbalanced, which affected the classification of the Cool class.
