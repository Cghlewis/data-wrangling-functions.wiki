Selecting/removing columns is typically done using the dplyr package. However I do cover a few alternative packages to use, specifically when you want to drop empty rows or columns.

Some common reasons we might want to filter/select columns are:
1. We want to remove columns added by a survey platform that are irrelevant for our analysis
2. We want to remove identifier variables in our dataset
3. We want to select certain variables to perform an operation on


## Select columns

* [Select columns](https://cghlewis.github.io/data-wrangling-functions/select-variables/filter-columns.html)  
* [Remove empty columns](https://cghlewis.github.io/data-wrangling-functions/select-variables/filter-empty-columns.html)  
* [Select columns using a data dictionary](https://cghlewis.github.io/data-wrangling-functions/select-variables/filter-columns-dictionary.html)  
* [Select columns within an operation](https://cghlewis.github.io/data-wrangling-functions/select-variables/filter-columns-operation.html)  

***

**Main packages used in examples**
* [dplyr](https://www.rdocumentation.org/packages/dplyr/versions/0.7.8)  
* [expss](https://www.rdocumentation.org/packages/expss/versions/0.10.7)  
* [janitor](https://lubridate.tidyverse.org/)  

**Other packages referred to**
* [tidyselect](https://tidyselect.r-lib.org/reference/language.html)

**Resources:**
* https://dplyr.tidyverse.org/reference/across.html  
* https://tidyselect.r-lib.org/reference/all_of.html  
* https://www.tidyverse.org/blog/2021/02/dplyr-1-0-4-if-any/  
* https://dplyr.tidyverse.org/reference/across.html  
* https://datacornering.com/round-roundup-rounddown-trunc-in-r/  

