There are endless reasons why you may need to create a new variable. Some examples are:

* Create an ID variable
* Create an indicator variable based on one or more existing variables in your data
   -  Ex: control/treatment or at-risk/not at-risk 
* Calculate a rowwise or group summary score
* Recoding or collapsing categories of existing variables into a new variable

Typically you will create a new variable for one of two cases:

1. Add a new column to your data frame. For example, in the case below, you created a new column "sum_score" which is a rowwise sum of item1 through item3.

before

|stu_id | item1  | item2  | item3  |
|-------|--------|--------|--------|
| 234   |  4     |   3    | 2      |
| 255   |  3     | 5      | 2      | 
| 276   |  1     | 2      | 4      | 

after

|stu_id | item1  | item2  | item3  |sum_score|
|-------|--------|--------|--------|---------|
| 234   |  4     |   3    | 2      | 9       |
| 255   |  3     | 5      | 2      | 10      |
| 276   |  1     | 2      | 4      | 7       |



2. You may also want a column based on a group in your data. For example in the case below, you can group your data by school and you may want to know the total number of students in each school

before

|sch_id | grade  | num_stud|
|-------|--------|--------|
| 234   |  4     |   63    |
| 234   |  3     | 55      | 
| 234   |  2     | 42      |
| 235   |  4     |   49    |
| 234   |  3     | 50      | 
| 234   |  2     | 55      |

after

|sch_id | total  |
|-------|--------|
| 234   |  160     |
| 234   |   154    | 


## Add new variable to data frame

* [Create new variable]

## Update existing variable in data frame

* [Update existing variable]

## Create new group variable/s

* [Create grouped variable]

