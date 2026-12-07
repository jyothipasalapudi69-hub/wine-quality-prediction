# Wine Classification Using Machine Learning

## Project Description
This project focuses on Wine Classification using Machine Learning techniques. A Random Forest Classifier is used to classify wine samples based on their chemical properties.

The project uses a trained machine learning model and StandardScaler to preprocess input data before making predictions.

## Technologies Used
- Python
- Machine Learning
- Random Forest Classifier
- Scikit-learn
- NumPy
- Streamlit

## Project Files
- `New_RFmodel.pkl` – Trained Random Forest Classification Model.
- `New_scaler.pkl` – StandardScaler used for feature scaling.
- `requirements.txt` – Required Python libraries.
- `README.md` – Project documentation.

## Input Features
The model uses 11 input features:
1. Fixed Acidity
2. Volatile Acidity
3. Citric Acid
4. Residual Sugar
5. Chlorides
6. Free Sulfur Dioxide
7. Total Sulfur Dioxide
8. Density
9. pH
10. Sulphates
11. Alcohol

## Machine Learning Algorithm
Random Forest Classifier is used to perform wine classification.

StandardScaler is applied to scale the input features before passing them to the trained model.

## Installation

Install the required libraries:

```bash
pip install -r requirements.txt
```

## How to Run

Run the Streamlit application:

```bash
streamlit run app.py
```

## Model Files
The trained model and scaler are stored in Pickle format and loaded into the application for prediction.

## Conclusion
This project demonstrates the application of Machine Learning for wine classification using chemical properties and the Random Forest algorithm.
