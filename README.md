# Real-Estate-Price-Prediction:
This project predicts the price of residential properties based on features such as location, number of bedrooms, area, property age, and more. It uses machine learning  XGBoost to build an accurate regression model.

# Problem Statement:
Given a dataset of property features, predict the market price of a residential property. This can help buyers, sellers, and real estate agents make better decisions.

# Tech Stack:
- Language: Python
- Libraries:
  - `pandas`, `numpy` for data manipulation
  - `scikit-learn` for preprocessing and model evaluation
  - `xgboost` for the prediction model
  - `matplotlib` for visualization

# Dataset Features
The sample dataset (`sample_data.csv`) contains:

| Column         | Description                         |
|----------------|-------------------------------------|
| `location`     | City or locality name               |
| `num_bedrooms` | Number of bedrooms in the property  |
| `area_sqft`    | Total built-up area in square feet  |
| `property_age` | Age of the property in years        |
| `price`        | Target column: Price in INR         |

You can add more features such as `amenities`, `furnishing`, etc. as needed.

# Model Used: XGBoost Regressor

XGBoost is a tree-based ensemble model known for its performance and accuracy in structured or tabular data. In this project, it's used to predict the property price after data preprocessing.

# How to Run
# 1. Clone this repo
```bash
git clone (https://github.com/parikshithmp2/Real-Estate-Price-Prediction.git)
cd Real-Estate-Price-Prediction

# 2. Install dependencies
pip install -r requirements.txt

# 3.Run the Jupyter notebook
jupyter notebook
Open Regression.ipynb and follow the cells.
