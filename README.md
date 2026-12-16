# 🚗 Car Price Prediction Using Machine Learning

## 📌 Project Overview
This project focuses on predicting the selling price of used cars using Machine Learning techniques. It analyzes various factors such as car name, manufacturing year, present price, kilometers driven, fuel type, seller type, transmission, and previous owners to estimate the selling price.

Two regression algorithms, Linear Regression and Lasso Regression, are implemented and compared to identify the best-performing model.

## 🎯 Objectives
- Analyze used car data to understand pricing patterns.
- Perform data preprocessing and exploratory data analysis.
- Build and compare regression models.
- Apply hyperparameter tuning using GridSearchCV.
- Develop an interactive interface for car price prediction.

## 📊 Dataset Information
- Total Records: 301
- Total Features: 9
- Target Variable: Selling_Price

## 🛠️ Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib
- IPyWidgets
- Google Colab

## ⚙️ Project Workflow

1. **Data Loading:** Import the car dataset using Pandas.
2. **Data Cleaning:** Check missing values and remove duplicate records.
3. **Exploratory Data Analysis:** Visualize selling price distribution and analyze relationships between car features.
4. **Data Preprocessing:** Apply StandardScaler for numerical features and OneHotEncoder for categorical features.
5. **Model Training:** Build Linear Regression and Lasso Regression models.
6. **Hyperparameter Tuning:** Use GridSearchCV with 5-fold cross-validation to find the optimal Lasso alpha value.
7. **Model Evaluation:** Compare models using MAE, MSE, RMSE, and R² Score.
8. **Model Saving:** Save the best-performing model using Joblib.
9. **Price Prediction:** Develop an interactive prediction interface using IPyWidgets.

## 🤖 Machine Learning Models
- Linear Regression
- Lasso Regression

**Best Model:** Lasso Regression

**Optimal Alpha:** 0.1

## 📈 Model Performance

| Evaluation Metric | Linear Regression | Lasso Regression |
|---|---:|---:|
| MAE | 1.4363 | 1.4844 |
| MSE | 7.0330 | 6.3034 |
| RMSE | 2.6520 | 2.5107 |
| R² Score | 72.71% | 75.54% |

Lasso Regression achieved a higher R² score and lower RMSE, making it the selected model for price prediction.

## 💻 Interactive Prediction System
An interactive interface is developed using IPyWidgets, allowing users to select or enter:
- Car Name
- Manufacturing Year
- Present Price
- Kilometers Driven
- Fuel Type
- Seller Type
- Transmission
- Previous Owners

The trained model predicts the estimated selling price based on the provided inputs.

## 🚀 Future Improvements
- Develop a web-based prediction interface using Streamlit or Gradio.
- Experiment with additional regression algorithms.
- Improve prediction performance through further feature engineering.
