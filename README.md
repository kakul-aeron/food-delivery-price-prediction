# 🍔 Food Delivery Time Prediction using Linear Regression

## 📌 Project Overview
This project predicts **food delivery time (in minutes)** using a **Linear Regression Machine Learning model**. The model is trained on a dataset containing factors that affect delivery time and then predicts the estimated delivery duration.

The workflow includes:
- Data loading
- Data cleaning
- Feature encoding
- Train-test splitting
- Model training
- Prediction
- Performance evaluation
- Visualization

---

## 📂 Dataset
Dataset used: `food.csv`

The dataset contains information related to food delivery such as:
- Distance
- Ratings
- Delivery partner details
- Restaurant details
- Other delivery-related features

Target variable:

`Delivery_Time_min`

---

## 🛠 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

---

## 📦 Required Libraries

Install dependencies using:

```bash
pip install pandas numpy matplotlib scikit-learn
```

---

## 🚀 Project Workflow

### 1. Import Libraries
Import all required Python libraries.

### 2. Load Dataset
Read the dataset using:

```python
pd.read_csv("food.csv")
```

### 3. Data Preprocessing
- Remove missing values
- Convert categorical values into numerical format
- Prepare features and target variable

### 4. Split Dataset
Dataset divided into:
- Training data (80%)
- Testing data (20%)

### 5. Train Model
Train Linear Regression model:

```python
model = LinearRegression()
model.fit(X_train, y_train)
```

### 6. Predict Results
Generate predictions using:

```python
y_pred = model.predict(X_test)
```

### 7. Evaluate Performance
Metrics used:
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score

### 8. Visualization
Graphs used:
- Actual vs Predicted values
- Error distribution
- Feature importance

---

## 📊 Model Evaluation Metrics

### Mean Squared Error (MSE)
Measures prediction error.

### Root Mean Squared Error (RMSE)
Square root of MSE.

### R² Score
Indicates model accuracy.

Higher R² value → Better model performance.

---

## 📈 Output
The model predicts:

**Estimated Food Delivery Time (minutes)**

Example:

```python
Sample Prediction: 25 minutes
```

---

## 📁 Project Structure

```
project/
│
├── food.csv
├── Food_Delivery_Prediction.ipynb
├── README.md
└── requirements.txt
```

---

## 🎯 Future Improvements

- Use advanced ML algorithms
- Improve prediction accuracy
- Deploy model using Flask or Streamlit
- Create a web interface

---

## 👩‍💻 Author

Created by: Kakul
