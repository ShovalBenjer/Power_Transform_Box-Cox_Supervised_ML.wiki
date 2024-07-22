
Titanic Machine Learning Problem Wiki Page
Overview
The Titanic Machine Learning Problem is a popular introductory competition on Kaggle where participants develop predictive models to determine the survival of passengers on the RMS Titanic. The goal is to predict whether a passenger survived or did not survive based on various features such as age, gender, class, and other socio-economic factors.

Objective
Participants aim to build models that predict the survival of passengers based on the provided dataset. The challenge serves as a practical exercise in data cleaning, feature engineering, model selection, and evaluation.

User's Approach
Initial Steps
Dataset Exploration:

Understanding the dataset provided, including training and test data.
Identifying key features that might influence survival, such as Pclass, Sex, Age, Fare, SibSp, Parch, Embarked.
Data Cleaning:

Handling missing values in columns like Age, Cabin, and Embarked.
Imputing missing values using various techniques such as mean, median, or mode.
Converting categorical variables into numerical formats using dummy variables.
Feature Engineering
Feature Transformation:

Applying Box-Cox transformation to skewed features.
Creating new features like FamilySize by combining SibSp and Parch.
Adding domain-specific features such as Title extracted from passenger names.
Combining Features:

Creating composite features like TotalSF, Total_sqr_footage, Total_Bathrooms, Total_porch_sf, and YrBltAndRemod.
Model Selection and Evaluation
Base Models:

Training initial models like Lasso, ElasticNet, Kernel Ridge, Gradient Boosting Regressor, XGBoost, and LightGBM.
Evaluating these models using cross-validation techniques and RMSLE as the evaluation metric.
Advanced Techniques:

Implementing Recursive Feature Elimination (RFE) and Recursive Feature Addition (RFA) with Random Forest and SVM models.
Using a Voting Classifier to blend models for better performance.
Exploring Stratified K-Folds for better validation and minimizing bias from transformations.
Performance Tuning
Parameter Tuning:

Utilizing tools like Optuna for hyperparameter tuning.
Preferring specific parameters for RandomForestClassifier over extensive hyperparameter tuning.
Error Analysis:

Identifying 'hard predictions' where models fail to detect certain survival patterns.
Making use of kernels on Kaggle to improve understanding and performance.
Current Status
Training Accuracy: Above 82% for the Titanic dataset.
Actual Results: Stuck at 78% on the Kaggle leaderboard.
Goals: Improving actual results to match cross-validation scores (~0.84) by refining data imputation methods and addressing biases introduced by transformations.
Tools and Techniques Used
Libraries: Python, Pandas, Numpy, scikit-learn, LightGBM, XGBoost, Optuna.
Methodologies: Cross-Validation, Box-Cox Transformation, Dummy Variables, Feature Engineering, Recursive Feature Selection, Voting Classifier.
Learning and Resources
Followed Trevor Stephens' Titanic tutorial for understanding the application of Random Forests.
Utilized Kaggle kernels and community resources to improve model understanding and performance.
Conclusion
The Titanic Machine Learning Problem is a valuable exercise in data science, providing a practical introduction to data preprocessing, feature engineering, and model evaluation. The user's approach reflects a thorough and systematic method of tackling the problem, leveraging various tools and techniques to enhance predictive accuracy.

References
Kaggle Titanic Competition: Kaggle Titanic
Trevor Stephens' Titanic Tutorial: Trevor Stephens' Tutorial