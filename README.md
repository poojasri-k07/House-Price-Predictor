# 🏠 House Price Predictor – Regression

## 📌 Project Overview

This project focuses on predicting house prices using Machine Learning Regression Algorithms. It uses the California Housing Dataset and compares Linear Regression and Random Forest Regression to identify the best-performing model.

## 🎯 Project Objectives

- Load and explore the California Housing Dataset.
- Perform data preprocessing and feature scaling.
- Split the dataset into 80% training and 20% testing.
- Train Linear Regression and Random Forest models.
- Evaluate models using MAE, RMSE and R² Score.
- Visualize Actual vs Predicted house prices.
- Save the best-performing model using Joblib.

## 📊 Dataset Information

- Dataset: California Housing Dataset
- Total Records: 20,640
- Input Features: 8
- Target Variable: MedHouseVal
- Missing Values: 0

### Features
1. MedInc – Median Income
2. HouseAge – Median House Age
3. AveRooms – Average Rooms
4. AveBedrms – Average Bedrooms
5. Population – Population
6. AveOccup – Average Occupancy
7. Latitude – Geographic Latitude
8. Longitude – Geographic Longitude

Target: MedHouseVal (Median House Value).

## 🛠️ Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn
- Joblib
- GitHub

## ⚙️ Project Workflow

1. Load the California Housing Dataset.
2. Perform Exploratory Data Analysis (EDA).
3. Analyze feature correlations.
4. Split the dataset into training and testing sets (80:20).
5. Build a Linear Regression Pipeline using StandardScaler.
6. Train a Random Forest Regressor with 100 estimators.
7. Evaluate both models using MAE, RMSE and R².
8. Visualize Actual vs Predicted values.
9. Export the best-performing model using Joblib.

## 📈 Model Performance Comparison

| Model | MAE | RMSE | R² Score |
|---|---:|---:|---:|
| Linear Regression | 0.5332 | 0.7456 | 0.5758 |
| Random Forest | 0.3274 | 0.5051 | 0.8053 |

### 🏆 Best Model: Random Forest Regressor

Random Forest achieved better performance than Linear Regression.

- Lower MAE
- Lower RMSE
- Higher R² Score
- R² Score: 80.53%

Therefore, Random Forest was selected as the final model.

## 📉 Visualization

The project includes a scatter plot comparing actual house values with predicted house values.

File: `predicted_vs_actual.png`

## 💾 Exported Model

The trained Random Forest model is saved as:

`best_house_price_model_xz.joblib`

The model uses XZ compression to reduce its file size for storage and sharing.

## 🚀 How to Run

1. Download or clone this repository.
2. Open the Jupyter Notebook in Google Colab.
3. Install the required libraries if necessary:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn joblib
```

4. Run the notebook cells sequentially.
5. View the model comparison and visualization.

### Load the Exported Model

```python
import joblib

model = joblib.load("best_house_price_model_xz.joblib")

print("Model loaded successfully!")
```

## 📁 Project Structure

```text
House-Price-Predictor/
│
├── House_Price_Predictor (1).ipynb
├── california_housing.csv
├── best_house_price_model_xz.joblib
├── predicted_vs_actual.png
└── README.md
```

## 📌 Conclusion

This project demonstrates the application of Machine Learning Regression techniques for house price prediction.

After comparing Linear Regression and Random Forest, Random Forest achieved the best results with an R² Score of 0.8053.

The project helped develop practical knowledge of data preprocessing, regression modelling, model evaluation, visualization and model deployment preparation.

---

**Project:** House Price Predictor (Regression)  
**Domain:** Artificial Intelligence & Machine Learning  
**Language:** Python  
**Platform:** Google Colab
