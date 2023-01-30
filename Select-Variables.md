Selecting/removing columns is typically done using the dplyr package. However I do cover a few alternative packages to use, specifically when you want to drop empty rows or columns.

Some common reasons we might want to select columns are:
1. We want to remove columns added by a survey platform that are irrelevant for our analysis
2. We want to remove identifier variables in our dataset
3. We want to select certain variables to perform an operation on (such as filter, recode, or calculate)

Examples of selecting variables by names, as well as selecting variables using `tidyselect` selection helpers such as `starts_with()` are provided below.


## Select columns

* [Select columns](https://cghlewis.github.io/data-wrangling-functions/select-vars/filter-columns.html)  
* [Remove empty columns](https://cghlewis.github.io/data-wrangling-functions/select-vars/filter-empty-columns.html)  
* [Select columns using a data dictionary](https://cghlewis.github.io/data-wrangling-functions/select-vars/filter-columns-data-dictionary.html)  
* [Select columns within an operation](https://cghlewis.github.io/data-wrangling-functions/select-vars/filter-columns-operation.html)  
* [Select columns from each data frame in a list](see [Import Files](https://cghlewis.github.io/data-wrangling-functions/import-data/import-multiple-files-separate.html))

***

**Main functions used in examples**
|Package|Functions|
|-------|---------|
|[dplyr](https://www.rdocumentation.org/packages/dplyr/versions/0.7.8)  | select(); across()|
|[expss](https://www.rdocumentation.org/packages/expss/versions/0.10.7)  |drop_empty_columns()|
|[janitor](https://lubridate.tidyverse.org/)  |remove_empty()|

**Other functions used in examples**
|Package|Functions|
|-------|---------|
|[dplyr](https://www.rdocumentation.org/packages/dplyr/versions/0.7.8)  | filter(); pull(); mutate(); if_all(); case_when()|
|[tidyselect](https://tidyselect.r-lib.org/reference/language.html)|starts_with(); contains(); matches(); all_of(); last_col(); where()|
|[base](https://stat.ethz.ch/R-manual/R-devel/library/base/html/00Index.html)|is.numeric(); ncol(); round()|

**Resources:**
* https://dplyr.tidyverse.org/reference/across.html  
* https://tidyselect.r-lib.org/reference/all_of.html  
* https://www.tidyverse.org/blog/2021/02/dplyr-1-0-4-if-any/  
* https://dplyr.tidyverse.org/reference/across.html  
* https://datacornering.com/round-roundup-rounddown-trunc-in-r/  

