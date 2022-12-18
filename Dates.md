Dates can be tricky to work with for many reasons including time zones, daylight savings, leap years, and more. Below are a few examples of working with date and times in R.

## Convert a character or numeric variable to a date

* Convert a variable to a date (See [Data Types](https://cghlewis.github.io/data-wrangling-functions/data-type/convert-variable-class-date.html)) 

## Calculate a difference between dates

* Calculate the number of months between two dates(See [Data Types](https://cghlewis.github.io/data-wrangling-functions/create-variables/add-calculated-variable.html))

***

**Main functions used in examples**  
|Package|Functions|
|------|---------|
|[lubridate](https://lubridate.tidyverse.org/)|mdy();as_datetime(); as_date(); interval()| 
|[janitor](https://cran.r-project.org/web/packages/janitor/vignettes/janitor.html)|excel_numeric_to_date()|  

**Other functions used in examples**
|Package|Functions|
|------|---------|
|[dplyr](https://dplyr.tidyverse.org/reference/rowwise.html)  | mutate()|
|[base](https://stat.ethz.ch/R-manual/R-devel/library/base/html/00Index.html)|class(); as.numeric(); months(); ceiling(); round()|

**Resources**



