# WIA1006 Machine Learning: Group and Individual Projects

Coursework for WIA1006 Machine Learning, Faculty of Computer Science and Information Technology, Universiti Malaya.

## Group project: Singapore HDB Resale Flat Price Prediction

Predicts resale prices of Singapore public housing (HDB) flats from historical transaction data published on data.gov.sg (1990 onwards), combined with each street's distance to the nearest MRT station.

**Pipeline**
- **Data cleaning:** missing values, column clean-up and outlier removal
- **Feature engineering and encoding** of categorical features
- **Feature scaling:** min-max and z-score normalisation
- **Exploration:** correlation analysis, aggregation and visualisation

**Models compared**
- Linear Regression
- Ridge Regression
- Decision Tree Regression
- K-Nearest Neighbours Regression
- Linear Support Vector Regression
- Random Forest Regression

Random Forest performed best. It was then tuned and evaluated on the test set using MSE, RMSE, MAE and MAPE.

**Files:** `Group_Assignment/notebook/WIA1006_GroupAssignment_Group67.ipynb`, with the data in `Group_Assignment/data/`.

## Individual lab: Crab Age Prediction

Predicts the age of crabs from their physical measurements using Linear Regression.

- **Data preparation:** cleaning, IQR outlier removal and encoding of categorical data
- **Exploration:** exploratory data analysis
- **Feature engineering:** ratios, interactions and polynomial features
- **Comparison:** a model using all features against a model using a single feature, evaluated with R² and MSE

**Files:** `Individual_Assignment/Lab1_Crab_Age_Prediction.ipynb` and `ModifiedCrabAgePrediction.csv`

## Tech

Python, pandas, NumPy, scikit-learn, matplotlib, seaborn, Google Colab

## Team (group project)

- Dennis Aimin Oon bin Jeffrey Oon
- Adib Rusyaidi Bin Mohd Zaki
- Irfan Najmi bin Khairunizam
- Muhammad Hadif Amar bin Razali
- Muhammad Imran bin Ilias
