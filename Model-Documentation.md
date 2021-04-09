# Dengue Case Prediction

Project AEDES predicts the number of dengue cases each month per location based on weather data describing changes in temperature and rainfall, google search trends for dengue and related terms, and lagged values for these factors. The statistical modelling is implemented in Python and among other consists of the following steps:

- Preprocess time-series data
- Check for stationarity of time-series data
- Perform differencing (if time-series data is not stationary)
- Implement feature engineering
- Split time-series into training (2015-2017) and test (2018) sets
- Perform feature selection
- Run backward stepwise regression
- Get top 3 models
- Rerun the 3 models and store predictions for training and test sets
- Revert predictions from its differenced form to the original form
- Plot dengue case predictions and actual cases

The above modelling process was done on selected Philippine regions: NCR, Eastern Visayas, Western Visayas, and ARMM for the period of 2015-2018. All jupyter notebooks containing the current version of the source code can be found in the github repository. (link) 

## Data

### Target Variable

The initial goal was to predict the `MTD_Cases` and `MTD_Deaths` for each month and location in the test set. However, the prototype only supports model prediction for `MTD_Cases`. There are pre-determined four locations as target areas - NCR, Eastern Visayas, Western Visayas, and ARMM with test set spanning all 12 months of 2018.  

### Predictor Variables

**Weather data**

- `Reg_Ave_Tem` - Average temperature (C$^o$)
- `Reg_Ave_Rainfall`	- Average rainfall (mm)

**Time Indicator**
- `Date` - Month given in dd-mm-yyyy format

**Google Search Trends**

- `GTrend_Dengue`  - Search trend data for *'dengue'*
- `GTrend_Dengue_Fever` - Search trend data for *'dengue fever'*
- `GTrend_Dengue_Cure` - Search trend data for *'dengue cure'*
- `GTrend_Dengue_Med`	 - Search trend data for *'dengue medicine'*
- `GTrend_Dengue_Sym` - Search trend data for *'dengue symptoms'*


## Data Preparation

Extracted datasets for weather, google search trends, and dengue surveillance data were combined in a single CSV per location. The time-series data covers monthly values from 2015 to 2018. Missing values were filled through imputation via seasonal means. 

## Exploratory Data Analysis

Stationarity of the time-series data was checked using the Augmented Dickey Fuller test (ADF Test). The ADF test is a statistical test used to determine whether a given time-series data is stationary or not. If the data is not stationary it needs to be differenced to make it stationary before running a statistical model. When a time-series data is stationary it is no longer dependent on time, eliminating its trend or seasonal effects and enabling statistical models make effective and more precise predictions. 

## Time-Series Modelling

**Feature Engineering**

In order to obtain a statistical model with stronger predictive performance, the time-series data must be transformed into features that would better represent as predictor variables through feature engineering.  In our dataset, cases were measured at the same as the predictor variables were measured.  It did not capture the period of time it took before predictor variables started to significantly affect dengue transmission. To account for the delayed effects of the predictor variables, we created lagged versions of all the weather and google trends data up to three months. The column containing months were also transformed into dummy variables to measure seasonality of dengue case data **(confirm with claire).** 

**Training and Test Set**

Using the lagged factors and dummy variables as predictors for dengue cases, we split the data into training and test sets. The training set covers all months between 2015 to 2017 while the test set for all monthly values of 2018. 

**Feature Selection**

To trim down the list of predictors and select only those that have a significant relationship with the target variable, each predictor is examined individually by running a univariate regression. Only with significant p-values are selected as features for statistical modelling. 

**Backward Stepwise Regression**

With backward stepwise regression, the model starts will all the candidate features and gradually eliminates the least significant predictor at a time until all the remaining predictors have p-values smaller than the set threshold. The process generated a list of models with all the possible combination of predictors. 

**Model Performance Evaluation**

Three sets of models which passed the diagnostic tests (**ask claire**) and have the highest adjusted R-square values were selected and visualized in the information portal of the dashboard.