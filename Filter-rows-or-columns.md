Filtering rows (subsetting data) and filtering columns (selecting variables) is typically done using the `dplyr` package. However I do cover a few alternative packages to use, specifically when you want to drop empty rows or columns.

Filtering columns is generally straightforward using the `dplyr::select()` function. 

However, filtering rows can be more complex. There is some terminology/functions to understand first.

Filtering operators: `>`, `<`, `>=`, `<=`, `==`, `!=`, `%in%`

Operators used to filter multiple columns:

|Operator|Meaning          |
|--------|-----------------|
| \|     | AND/OR          |
|  &     | AND             |
| ,      | AND             |
| xor    | OR (not both)   |

It's also good to know the two [predicate functions](https://dplyr.tidyverse.org/reference/across.html) `if_any()` and `if_all()` that can be used to filter select columns. 

## Filter columns

* [Filter columns](https://cghlewis.github.io/data-wrangling-functions/filter-data/filter-columns.html)
* [Filter empty columns](https://cghlewis.github.io/data-wrangling-functions/filter-data/filter-empty-columns.html)

## Filter rows

* [Filter rows](https://cghlewis.github.io/data-wrangling-functions/filter-data/filter-rows.html)
* [Filter empty rows](https://cghlewis.github.io/data-wrangling-functions/filter-data/filter-empty-rows.html)

<br>

## Main packages used in examples

* [dplyr](https://www.rdocumentation.org/packages/dplyr/versions/0.7.8)
* [expss](https://www.rdocumentation.org/packages/expss/versions/0.10.7)
* [janitor](https://lubridate.tidyverse.org/)

## Other packages referred to

* [tidyselect](https://tidyselect.r-lib.org/reference/language.html)

## Resources:

https://blog.exploratory.io/filter-data-with-dplyr-76cf5f1a258e

https://suzan.rbind.io/2018/02/dplyr-tutorial-3/

https://dplyr.tidyverse.org/articles/colwise.html#-if-at-all

https://dplyr.tidyverse.org/reference/across.html

https://dplyr.tidyverse.org/reference/filter.html