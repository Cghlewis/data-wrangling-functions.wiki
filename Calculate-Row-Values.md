In education, we often create sum scores or means scores for different measures. And when your data is structured in a wide format, one row per participant, you will want those scores to be calculated row-wise for every individual in your data. 

|stu_id 

You may also want to calculate a total for something like total number of students in a school but your data is disaggregated by grade level. For example, **# of 6th grade students + # of 7th grade students + # of 8th grade students**, to get a total number of students per school. And again, depending on how your data is structured, those numbers may need to be calculated row-wise.

There are several different ways to achieve this.

In the `tidyverse` the two most common methods of calculating row sums, means, etc. is to use:

`base::rowSums()` or `base::rowMeans()`

or 

`dplyr::rowwise()`

There has been some debate whether which function is more efficient. Some people have said that `rowwise` is less efficient and will slow you down because it essentially is a `dplyr::group_by()` for every row in your data. However, others have said that `rowwise` has been reinvigorated and is the preferred method now. Both work well so I say take your pick.

https://twitter.com/Cghlewis/status/1428710074869030916

## Calculate row values

*  [Calculate row sums or means](https://cghlewis.github.io/data-wrangling-functions/calculate-row-values/row-calcs.html)


***

**Main packages used in examples**  
* [dplyr](https://dplyr.tidyverse.org/reference/rowwise.html)  
* [base](https://www.rdocumentation.org/packages/base/versions/3.6.2)  
* [janitor](https://rdrr.io/cran/janitor/man/adorn_totals.html)

**Other packages referred to**
* [tidyselect](https://tidyselect.r-lib.org/reference/select_helpers.html)

**Resources**
* https://dplyr.tidyverse.org/articles/rowwise.html