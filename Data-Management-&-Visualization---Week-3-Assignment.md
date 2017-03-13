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

###Feature 5 - "AGE_GRP"
AGE variable indicates the proportion of owner-occupied units built prior to 1940. That means its an indicator of how old or how modern a tract or colony is. This is a continuous variable.

For converting AGE variable into categoric variable, data has been binned into 4 buckets and the values are stored as new managed variable - AGE_GRP

`bins=[0,25,50,75,100]`
`age_grp=["ultra-modern","modern","old","very-old"]`

For example, if a tract(colony) has 80% of the houses built prior to 1940, this will be binned as "very-old"
**Frequency distribution of AGE_GRP feature**

| Value        | Count | frequency % |
|--------------|-------|-------------|
| very-old     | 262   | 0.517787    |
| old          | 97    | 0.1917      |
| modern       | 98    | 0.193676    |
| ultra-modern | 49    | 0.096838    |

From frequency distributions, it is observed that more than 51% of the tracts are very old and only 30 % of the tracts have atleast 50% of the houses built after 1940. These might be of higher house values. 


###Feature 6 - "LSTAT_GRP"

LSTAT is the % of Low status population. The higher LSTAT is, the lower should be the house value in that tract.

From actual LSTAT values, its observed that LSTAT is a continuous variable with max value being ~38%. This has been binned into 4 buckets and stored into a new managed variable - LSTAT_GRP.

`bins=[0,10,20,30,100]`
`lstat_grp=["lt_10","10_to_20","20_to_30","gt_30"]`

**Frequency distribution of LSTAT_GRP feature**

| Value    | Count | frequency % |
|----------|-------|-------------|
| lt_10    | 219   | 0.432806    |
| 10_to_20 | 213   | 0.420949    |
| 20_to_30 | 62    | 0.12253     |
| gt_30    | 12    | 0.023715    |

It is observed that around 43% of the tracts have < 10 % of lower status population. Also, only 2.3% of the tracts / colonies have lower status population % > 30 %. These tracts should be having lesser housing value.
