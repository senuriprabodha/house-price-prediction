# 🏠 House Price Prediction
End-to-end machine learning project predicting California house prices
with deep EDA and 4 regression models.

## 📊 Dataset
- Source: Scikit-learn California Housing Dataset
- 20,640 samples | 8 original features + 3 engineered features

## 🔍 Project Steps
1. Exploratory Data Analysis (EDA)
2. Feature Engineering
3. Model Training & Comparison
4. Evaluation & Visualization

## 🤖 Models & Results
| Model               | RMSE   | MAE    | R²     |
|---------------------|--------|--------|--------|
| Linear Regression   | 0.6738 | 0.4874 | 0.6535 |
| Ridge Regression    | 0.6738 | 0.4874 | 0.6535 |
| Random Forest       | 0.5060 | 0.3299 | 0.8046 |
| Gradient Boosting   | 0.5384 | 0.3668 | 0.7788 |

## 📈 Key Visualizations
![Price Distribution](images/price_distribution.png)
![Correlation Heatmap](images/correlation_heatmap.png)
![Geo Map](images/geo_map.png)
![Model Comparison](images/model_comparison.png)
![Actual vs Predicted](images/actual_vs_predicted.png)
![Feature Importance](images/feature_importance.png)

## 🛠️ Tools & Libraries
Python | Pandas | NumPy | Scikit-learn | Matplotlib | Seaborn

## 🚀 How to Run
pip install -r requirements.txt
jupyter notebook notebooks/house_price_analysis.ipynb