# Exploratory-Data-Analysis-on-Boston-Housing
A notebook that performs statistical analysis and visualization on the Boston Housing dataset.

## This Contains
📁 ./ <br>
- `BostonHousingEDA.ipynb` : Jupyter Notebook containing the whole process of EDA
- `requirements.txt` : Libraries/Packages to be installed

## Project Case Scenario
You are a Data Scientist with a housing agency in Boston MA, you have been given access to a previous dataset on housing prices derived from the U.S. Census Service to present insights to higher management. Based on your experience in Statistics, what information can you provide them to help with making an informed decision? Upper management will like to get some insight into the following.

- Is there a significant difference in the median value of houses bounded by the Charles river or not?
- Is there a difference in median values of houses of each proportion of owner-occupied units built before 1940?
- Can we conclude that there is no relationship between Nitric oxide concentrations and the proportion of non-retail business acres per town?
- What is the impact of an additional weighted distance to the five Boston employment centres on the median value of owner-occupied homes?

<br>

## Dataset

Dataset is taken from https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/IBMDeveloperSkillsNetwork-ST0151EN-SkillsNetwork/labs/boston_housing.csv with the following variables:

- `CRIM` : per capita crime rate by town
- `ZN` : proportion of residential land zoned for lots over 25,000 sq.ft.
- `INDUS` : proportion of non-retail business acres per town.
- `CHAS` : Charles River dummy variable (1 if tract bounds river; 0 otherwise)
- `NOX` : nitric oxides concentration (parts per 10 million)
- `RM` : average number of rooms per dwelling
- `AGE` : proportion of owner-occupied units built prior to 1940
- `DIS` : weighted distances to five Boston employment centres
- `RAD` : index of accessibility to radial highways
- `TAX` : full-value property-tax rate per $10,000
- `PTRATIO` : pupil-teacher ratio by town
- `LSTAT` : % lower status of the population
- `MEDV` : Median value of owner-occupied homes in $1000's

<br>

## Libraries and Models Used
- `pandas` : loading, cleaning and analyzing data
- `seaborn` : visualization library with styled plots
- `matplotlib.pyplot` – Plotting and charting library.
- `scipy.stats` – Statistical functions and hypothesis testing.
- `statsmodels.api` – Statistical modeling and regression analysis.
- `statsmodels.formula.api (ols)` – Ordinary Least Squares regression model.

<br>

## Setup Instructions
1. Clone the repository
   ```
    git clone https://github.com/JhoenDev/xploratory-Data-Analysis-on-Boston-Housing.git
   ```
2. Create a Virtual Environment
   ```
    python -m venv venv
    source venv/bin/activate   # On Mac/Linux
    venv\Scripts\activate      # On Windows
   ```
3. Install Dependencies
   ```
    pip install -r requirements.txt
   ```
4. Run the Notebook
   ```
    jupyter notebook
   ```



