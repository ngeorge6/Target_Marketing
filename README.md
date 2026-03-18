Target Marketing Classification

Project Description
This project analyzes a Portuguese bank dataset to predict customer responses to marketing campaigns. The workflow includes data preprocessing, one-hot encoding of categorical features, training multiple classification models, hyperparameter tuning, and saving evaluation metrics to an Excel file.

Dataset
Train data: data/train.csv
Test data: data/test.csv
These files should be placed in a local data/ folder.

The data includes customer demographics, financial information, and a target column y indicating the customer response.

Models
The following classifiers are trained and evaluated:
1. Decision Tree Classifier
Default
Hyperparameter-tuned using RandomizedSearchCV and GridSearchCV
2. Random Forest Classifier
Default
Hyperparameter-tuned using RandomizedSearchCV
3. Gradient Boosting Classifier
Default
Hyperparameter-tuned using RandomizedSearchCV

Output
All evaluation results are stored in a single Excel file data/TargetMarketing_Output.xlsx with multiple sheets

How to Run
Place train.csv and test.csv in the data/ folder.
Install required Python packages: pip install pandas numpy scikit-learn openpyxl
Run the Python script or notebook. All outputs will be saved automatically in data/TargetMarketing_Output.xlsx.