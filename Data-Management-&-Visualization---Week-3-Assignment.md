# Exploring frequency distributions

Code is placed at [python notebook](https://github.com/lalitha-sesham/data-mgmt/blob/master/BostonHousing_EDA-wk3.ipynb)
## About Data set
**Boston Housing dataset** was taken from the StatLib library which is maintained at Carnegie Mellon University. It was created by “Harrison, D. and Rubinfeld, D.L.”, for studying impact of clean air on House value.

This dataset reports the median value of owner-occupied homes in about 500 U.S. census tracts in the Boston area, together with several variables which might help to explain the variation in median value across tracts.

The "Census Tract" is an area roughly equivalent to a neighborhood established by the Bureau of Census for analyzing populations. They generally encompass a population between 2,500 to 8,000 people.

**This data set has 506 rows of data with 14 attributes.** There are no missing values in the data.

## Research Question
As part of my research, I’m interested in seeing the correlation between house value  and

a) Proximity from schools, employment centres  
b) Pollution levels and
c) Social status

## Feature selection
Out of 14 available features, 1 response variable  and 8 explanatory variables  are considered for further study.

**Response variable**

Variable | Significance
---------|--------------
MDEV  |  Median value of owner-occupied homes in $1000’s

**Explanatory Variables**  

Variable | Significance
---------|--------------
NOX  |  nitric oxides concentration (parts per 10 million)
RAD  |  index of accessibility to radial highways
CHAS  |  Charles River dummy variable (= 1 if tract bounds river; 0 otherwise)
DIS  |  weighted distances to five Boston employment centres
PTRATIO  |  pupil-teacher ratio by town
LSTAT  |  % lower status of the population
RM  |  average number of rooms per dwelling
AGE  |  proportion of owner-occupied units built prior to 1940

##Frequency Distributions

Out of the eight  explanatory features, RAD and CHAS are categoric variables and hence frequency distributions were obtained directly.

### Feature 1 - "RAD"

RAD is an index of accessibility to radial highways. This captures locational advantages besides nearness to workplace.
Hence this should be positively correlated to house value.

**Frequency distribution of RAD feature**

Value  |  Count  |  frequency % 
-------|---------|--------------		
1  |  20  |  0.039526
2  |  24  |  0.047431
3  |  38  |  0.075099
4  |  110  |  0.217391
5  |  115  |  0.227273
6  |  26  |  0.051383
7  |  17  |  0.033597
8  |  24  |  0.047431
24  |  132  |  0.26087

Looking at the frequency distribution, around 44% of the tracts are having RAD value {4,5} and 26% have RAD value 24.

###Feature 2 - "CHAS"
CHAS indicates if tract is bound by Charles River or not. It is expected that places surrounded by rivers have higher house value.

Frequency distribution of CHAS feature

Value  |  Count  |  frequency % 
-------|---------|--------------
0  |  471  |  0.93083
1  |  35  |  0.06917



Looking at frequency distribution, it is visible that only 7% of the sample data is bound by Charles River. In further studies, I would like to see if this variable impacts house value positively or not , and if yes, how stroong the impact is.

## Managed variables

The variable "RM" has its values spread between 3 and 9. I believe it would be more meaningful to consider a value rounded off to nearest integer. So introduced a manged variable RM_ABS

###Feature 3 - "RM_ABS"
**Frequency distribution of RM_ABS feature**

Value  |  Count  |  frequency % 
-------|---------|--------------		
4  |  5 |  0.009881
5  |  37 |  0.073123
6  |  312 |  0.616601
7  |  125 |  0.247036
8  |  24  |  0.047431
9  |  3 |  0.005929

Around 62 % of the houses have 6 rooms  and 25 % have 7 rooms. 

###Feature 4 - "PTRATIO_ABS "

PTRATIO refers to pupil - Teacher ratio . The lower it is, the better education is. Parents who can afford, prefer lower PTRATIO and houses in such areas would be comparatively expensive
PTRATIO_ABS is a feature derived from PTRATIO, by rounding off PTRATIO to nearest integer.

**Frequency distribution of PTRATIO_ABS feature**

| Value | Count | frequency % |
|-------|-------|-------------|
| 13    | 15    | 0.029644    |
| 14    | 2     | 0.003953    |
| 15    | 58    | 0.114625    |
| 16    | 21    | 0.041502    |
| 17    | 48    | 0.094862    |
| 18    | 70    | 0.13834     |
| 19    | 75    | 0.148221    |
| 20    | 161   | 0.318182    |
| 21    | 54    | 0.106719    |
| 22    | 2     | 0.003953    |
From above stats, we can see that around 70 % of the data has PTRATIO_ABS between 18 and 21.

