There are endless reasons why you may need to create a new variable. Some examples are:

* Create an ID variable
* Create an indicator variable based on one or more existing variables in your data
   -  Ex: control/treatment or at-risk/not at-risk 
* Calculate a rowwise summary score
* Recoding or collapsing categories of existing variables into a new variable

The most common function for creating new (and updating existing) variables in a `tidyverse` fashion is `dplyr::mutate()`. You will see examples of this function being used throughout almost all scenarios in this resource. Almost any time you recode, create, change class, etc., you will be using the `dplyr::mutate()` function. Although there are a few other ways I will demonstrate to add columns.

## Create a randomly generated column

* Add a random ID variable (See [Randomize](https://cghlewis.github.io/data-wrangling-functions/randomize/add-random-id-column.html)) 

## Create a consecutive ID

* [Add a consecutive ID based on groups](https://cghlewis.github.io/data-wrangling-functions/create-variables/add-consecutive-id.html)

## Create a calculated column

* [Calculate an age variable](https://cghlewis.github.io/data-wrangling-functions/create-variables/add-calculated-variable.html) 
* [Calculate a row sum or mean score](See [Calculate Row Values](https://github.com/Cghlewis/data-wrangling-functions/wiki/Calculate-Row-Values))

## Recode existing variables into indicator columns

* [Create a correct/incorrect score variable](https://cghlewis.github.io/data-wrangling-functions/create-variables/add-new-column-recode.html) 
* [Create multiple correct/incorrect score variables](https://cghlewis.github.io/data-wrangling-functions/create-variables/add-new-columns-recode.html) 
* [Create dummy coded variables from a single variable](https://cghlewis.github.io/data-wrangling-functions/create-variables/add-new-column-dummy.html) 
* [Create a preassigned treatment variable](https://cghlewis.github.io/data-wrangling-functions/create-variables/add-new-column-treatment.html)
* [Create an at-risk indicator variable](https://cghlewis.github.io/data-wrangling-functions/create-variables/add-new-column-indicator.html)
* [Create a completion indicator variable]([See Select Variables](https://cghlewis.github.io/data-wrangling-functions/select-vars/filter-columns-operation.html))
* [Create a single variable from multiple dummy coded variable](https://cghlewis.github.io/data-wrangling-functions/create-variables/add-new-column-race.html) 

## Create a constant value column

* [Create a constant value variable](https://cghlewis.github.io/data-wrangling-functions/create-variables/add-hand-input-column.html) 

***

**Main functions used in examples**  
|Package|Functions|
|------|---------|
|[dplyr](https://dplyr.tidyverse.org/)  | mutate(); consecutive_id()|
|[tidyr](https://tidyr.tidyverse.org/)|pivot_wider()|
|[tibble](https://tibble.tidyverse.org/)|add_column()|

**Other functions used in examples**
|Package|Functions|
|------|---------|
|[dplyr](https://dplyr.tidyverse.org/reference/rowwise.html)  | case_when(); across(); select(); if_else(); if_all()|
|[stringr](https://stringr.tidyverse.org/) | str_count(); str_detect()|
|[tidyselect](https://tidyselect.r-lib.org/reference/language.html)|contains()|  
|[janitor](https://cran.r-project.org/web/packages/janitor/vignettes/janitor.html)|clean_names()|  
|[lubridate](https://lubridate.tidyverse.org/)|interval()|  
|[base](https://stat.ethz.ch/R-manual/R-devel/library/base/html/00Index.html)|months(); round(); ceiling(); as.numeric()|
|[tidyr](https://tidyr.tidyverse.org/)|separate_rows()|

**Resources**
* https://cran.r-project.org/web/packages/stringr/vignettes/regular-expressions.html
* https://data.library.virginia.edu/working-with-dates-and-time-in-r-using-the-lubridate-package/
* https://r4ds.had.co.nz/dates-and-times.html
* https://cran.r-project.org/web/packages/lubridate/vignettes/lubridate.html  
* https://www.tidyverse.org/blog/2019/06/rlang-0-4-0/
