There are endless reasons why you may need to create a new variable. Some examples are:

* Create an ID variable
* Create an indicator variable based on one or more existing variables in your data
   -  Ex: control/treatment or at-risk/not at-risk 
* Calculate a rowwise summary score
* Recoding or collapsing categories of existing variables into a new variable

The most common function for creating new (and updating existing) variables in a `tidyverse` fashion is `dplyr::mutate()`. You will see examples of this function being used throughout almost all scenarios in this resource. Almost any time you recode, create, change class, etc., you will be using the `dplyr::mutate()` function.

The other function I will demonstrate in this section is `tibble::add_column()` for when you want to hand input values into a column.

## Add a new column/variable to a data frame

* [Add a calculated column]
* [Add a hand inputted column]

# Revise an existing column
* [Recode a column]

## Update existing column/variable in data frame

* [Update existing variable]

