# Target Marketing Classification

## Project Description
This project analyzes a Portuguese bank dataset to predict customer responses to marketing campaigns. The workflow includes data preprocessing, one-hot encoding of categorical features, training multiple classification models, hyperparameter tuning, and saving evaluation metrics to an Excel file.

## Dataset
- Train data: `data/train.csv`  
- Test data: `data/test.csv`  
- Place these files in a local `data/` folder  
- The data includes customer demographics, financial information, and a target column `y` indicating customer response

## Models
The following classifiers are trained and evaluated:  

1. **Decision Tree Classifier**  
   - Default  
   - Hyperparameter-tuned using `RandomizedSearchCV` and `GridSearchCV`  

2. **Random Forest Classifier**  
   - Default  
   - Hyperparameter-tuned using `RandomizedSearchCV`  

3. **Gradient Boosting Classifier**  
   - Default  
   - Hyperparameter-tuned using `RandomizedSearchCV`  

## Output
- Output file: `data/TargetMarketing_Output.xlsx`  
- Evaluation results saved in multiple sheets within the Excel file  

## How to Run
1. Place `train.csv` and `test.csv` in the `data/` folder  
2. Install required Python packages:  
```
pip install pandas numpy scikit-learn openpyxl
```  
3. Run the Python script or notebook. All outputs will be saved automatically in `data/TargetMarketing_Output.xlsx`  

## Project Structure
```
project_folder
│
├── data
│   ├── train.csv
│   ├── test.csv
│   └── TargetMarketing_Output.xlsx
│
├── TargetMarketing_Classification.ipynb
└── README.md
```
