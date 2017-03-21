# Creating Graphs for data variables

Code and visuals are placed as a python notebook [here](https://github.com/lalitha-sesham/data-mgmt/blob/master/BostonHousing_EDA-wk4.ipynb)

## About Data set
**Boston housing dataset** reports the median value of owner-occupied homes in about 500 U.S. census tracts in the Boston area, together with several variables which might help to explain the variation in median value across tracts.

The "Census Tract" is an area roughly equivalent to a neighborhood established by the Bureau of Census for analyzing populations. They generally encompass a population between 2,500 to 8,000 people.

**This data set has 506 rows of data with 14 attributes.** There are no missing values in the data.

## Research Question
As part of current assignment, I’m interested in seeing the correlation between house value  and
a) Proximity from schools, employment centres  
b) Pollution levels

## Feature selection
Out of 14 available features, 1 response variable (continuous/quantitative)  and 2 categoric and 2 continuous explanatory variables  are considered for further study.

**Response variable**

Variable | Significance
---------|--------------
MDEV  |  Median value of owner-occupied homes in $1000’s

**Explanatory Variables**  

ContinuousVariable | Significance
---------|--------------
NOX  |  nitric oxides concentration (parts per 10 million)
DIS  |  weighted distances to five Boston employment centres

CategoricVariable | Significance
---------|--------------
RAD  |  index of accessibility to radial highways
CHAS  |  Charles River dummy variable (= 1 if tract bounds river; 0 otherwise)

##Frequency Distributions

For NOX and DIS quantitative variables, histograms (or distribution plots) are taken for univariate analysis and scatter plots are drawn for checking correlation with MEDV ( response variable -house value)

For RAD and CHAS are categoric variables count plots are taken for univariate analysis and factor plots are drawn for checking correlation with response variable.

