# EarthquakeDamagePrediction
Earthquake Damage Prediction

Machine learning project that predicts the level of damage to buildings (low, medium, or almost complete destruction) from the 2015 Gorkha earthquake in Nepal, using building structure and geographic data.

# Problem Statement

Earthquakes cause severe damage to buildings and infrastructure. The damage a building suffers depends on factors such as its age, height, foundation type, roof type, and location. This project builds a multiclass classification model that predicts the target variable damage_grade:

Grade	Meaning
1	Low damage
2	Medium damage
3	Almost complete destruction
Business Value
Damage assessment: quickly estimate likely damage after an earthquake
Resource allocation: help relief organizations prioritize areas and buildings
Emergency planning: support post-earthquake response and recovery
Risk analysis: identify building and geographic traits linked to higher damage
Dataset

Collected through surveys by Kathmandu Living Labs and the Central Bureau of Statistics of Nepal after the Gorkha earthquake. Each row is one building, identified by building_id.

train_values.csv: building features
train_labels.csv: damage_grade for each building

# Feature groups:

Geographic: geo_level_1_id, geo_level_2_id, geo_level_3_id
Structural: count_floors_pre_eq, age, area_percentage, height_percentage
Configuration: land_surface_condition, foundation_type, roof_type, ground_floor_type, other_floor_type, position, plan_configuration
Other: superstructure and ownership indicators

Place both CSV files in the project root before running the notebook.

# Approach
Merged feature and label files on building_id
Checked missing values, duplicates, and class distribution
Exploratory data analysis (numeric distributions, categorical counts, feature vs. damage grade)
Preprocessing with a ColumnTransformer: StandardScaler for numeric columns, OneHotEncoder for categorical columns (geo IDs treated as categorical)
Stratified 80/20 train-test split
# Trained and compared five models:
Logistic Regression
Decision Tree
Random Forest
XGBoost
LightGBM
Evaluated with accuracy, precision, recall, weighted/macro/micro F1, and confusion matrix
5-fold stratified cross-validation
Hyperparameter tuning with RandomizedSearchCV for XGBoost and LightGBM
# Classification Report
         precision    recall  f1-score   support

           1       0.69      0.50      0.58      5025
           2       0.74      0.86      0.79     29652
           3       0.77      0.61      0.68     17444

    accuracy                           0.74     52121
   macro avg       0.73      0.66      0.69     52121
weighted avg       0.74      0.74      0.73     52121
# Conclusion
The project demonstrates how machine learning can be applied to earthquake-related building damage classification.

Starting from raw building and geographic information, the project followed a complete machine learning workflow consisting of data understanding, data cleaning, exploratory data analysis, feature engineering, preprocessing, model building, model comparison, cross-validation, hyperparameter tuning, evaluation, feature importance analysis, and unseen-data prediction.

The developed approach provides a systematic way to analyze building characteristics and predict one of three earthquake damage grades. The project also demonstrates the importance of comparing multiple algorithms and validating the selected model before using it for predictions.

Overall, this project provides practical experience in applying machine learning to a real-world disaster-management and building-damage assessment problem, while demonstrating an end-to-end classification workflow suitable for a data science project.
