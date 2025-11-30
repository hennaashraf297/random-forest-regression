# Random Forest Regression — Position Salaries Dataset

This project demonstrates how a **Random Forest Regression model** can be used to predict salaries based on job levels using the Position_Salaries dataset.  
The notebook includes preprocessing, model training, prediction, and visualization of regression results.

## Project Overview
- Loaded and explored the dataset  
- Preprocessed numerical features  
- Built a Random Forest Regression model  
- Compared predicted vs actual salaries  
- Visualized the regression curve  

## Algorithm Used: Random Forest Regression
**Why Random Forest?**
- Captures non-linear relationships  
- Reduces overfitting  
- Ensemble of decision trees = stable predictions  
- Produces smooth regression curves  

## Dataset Description
**File:** Position_Salaries.csv

| Column   | Description          |
|----------|-----------------------|
| Position | Job title            |
| Level    | Numeric seniority     |
| Salary   | Target variable       |

## Evaluation & Visualizations
The notebook includes:
- Predictions using Random Forest Regression  
- Real vs predicted salary comparison  
- Scatterplot + smooth regression curve  

## Project Structure
- random_forest_regression.ipynb  
- Position_Salaries.csv  
- README.md  

## How to Run
1. Install dependencies:  
   `pip install numpy pandas scikit-learn matplotlib seaborn`
2. Open Jupyter Notebook:  
   `jupyter notebook`
3. Run:  
   `random_forest_regression.ipynb`

## Key Insights
- Salary increases non-linearly with job level  
- Random Forest captures this pattern effectively  
- Perfect example of non-linear regression  

## Author
**Henna Ashraf**  
B.Tech — Computer Engineering  
Machine Learning & Data Analytics Enthusiast  
