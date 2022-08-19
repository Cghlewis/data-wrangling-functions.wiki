Here I cover both filtering rows (subsetting data) and filtering columns (selecting/removing variables).

Some common reasons we might want to filter/select columns are:
1. We want to remove columns added by a survey platform that are irrelevant for our analysis
2. We want to remove identifier variables in our dataset

Filtering columns is generally straightforward using the `dplyr::select()` function. However I do cover a few alternative packages to use, specifically when you want to drop empty rows or columns.

***

However, filtering rows can be more complex. There is some terminology/functions to understand first.

Filtering operators: `>`, `<`, `>=`, `<=`, `==`, `!=`, `%in%`, `between`

Operators used to filter multiple columns:

|Operator|Meaning          |
|--------|-----------------|
| \|     | AND/OR          |
|  &     | AND             |
| ,      | AND             |
| xor    | OR (not both)   |

There are also filtering joins (`semi_join` and `anti_join`) that can be used to filter your dataset based on the values in another dataset.
1. I think a great example of this is using a filtering join to see who does not exist in both of two datasets (i.e. someone took a pre-test but not a post-test or vice-versa).  
2. Another common example is using a filtering join to narrow a dataset down to just those in your study using a roster dataset.

## Filter columns

* [Filter columns](https://cghlewis.github.io/data-wrangling-functions/filter-data/filter-columns.html)
* [Filter empty columns](https://cghlewis.github.io/data-wrangling-functions/filter-data/filter-empty-columns.html)
* [Filter columns using a data dictionary](https://cghlewis.github.io/data-wrangling-functions/filter-data/filter-columns-data-dictionary.html) --in progress

## Filter rows

* [Filter rows on one criteria](https://cghlewis.github.io/data-wrangling-functions/filter-data/filter-rows-one.html)  
* [Filter rows on multiple criteria](https://cghlewis.github.io/data-wrangling-functions/filter-data/filter-rows-multiple.html) 
* [Filter rows on variable type](https://cghlewis.github.io/data-wrangling-functions/filter-data/filter-rows-type.html) 
* [Filter rows on criteria that apply to all variables](https://cghlewis.github.io/data-wrangling-functions/filter-data/filter-rows-all.html)  
* [Filter rows on NA values](https://cghlewis.github.io/data-wrangling-functions/filter-data/filter-rows-na.html)   
* [Conditionally filter rows](https://cghlewis.github.io/data-wrangling-functions/filter-data/conditional-filtering.html)
* [Filter empty rows](https://cghlewis.github.io/data-wrangling-functions/filter-data/filter-empty-rows.html)
* [Filter rows using joins](https://cghlewis.github.io/data-wrangling-functions/filter-data/filter-rows-joins.html)


***

**Main packages used in examples**
* [dplyr](https://www.rdocumentation.org/packages/dplyr/versions/0.7.8)
* [expss](https://www.rdocumentation.org/packages/expss/versions/0.10.7)
* [janitor](https://lubridate.tidyverse.org/)
* [tidyr](https://tidyr.tidyverse.org/)

**Other packages referred to**
* [tidyselect](https://tidyselect.r-lib.org/reference/language.html)
* [lubridate](https://lubridate.tidyverse.org/)
* [stringr](https://stringr.tidyverse.org/)

**Resources:**
* https://blog.exploratory.io/filter-data-with-dplyr-76cf5f1a258e
* https://suzan.rbind.io/2018/02/dplyr-tutorial-3/
* https://dplyr.tidyverse.org/articles/colwise.html#-if-at-all
* https://dplyr.tidyverse.org/reference/across.html
* https://dplyr.tidyverse.org/reference/filter.html
* https://www.tidyverse.org/blog/2021/02/dplyr-1-0-4-if-any/
* https://statisticsglobe.com/remove-rows-with-na-using-dplyr-package-in-r
* https://kyleueyama.com/blog/2021-02-21-filtering-observations-with-dplyr/
* https://www.marsja.se/how-to-use-in-in-r/
* https://www.statmethods.net/management/operators.html  
* https://statisticsglobe.com/r-dplyr-join-inner-left-right-full-semi-anti  
* https://dplyr.tidyverse.org/reference/mutate-joins.html
* https://dplyr.tidyverse.org/reference/filter-joins.html

Thank you to TJ Mahr for suggesting to add examples of using filtering joins!

