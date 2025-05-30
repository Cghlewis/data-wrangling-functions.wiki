**Row Sums and Means**

When calculating row sums or means, we are often creating a new variable (containing a new value for each row) to be added to our existing data set.

In education, there are many reasons why we may want to calculate row sums or means.

One example is that we often create sum scores or means scores for different measures, and when your data is structured in a wide format (one row per participant), you will want those scores to be calculated row-wise for every individual in your data. 

|stu_id | item1  | item2  | item3  |sum_score|
|-------|--------|--------|--------|---------|
| 234   |  4     |   3    | 2      | 9       |
| 255   |  3     | 5      | 2      | 10      |
| 276   |  1     | 2      | 4      | 7       |

You may also want to calculate a row-wise total for something like total number of students in a school when your data is disaggregated by a category such as grade level per school. 

|sch_id | grade_6  | grade_7  | grade_8 |total|
|-------|--------|--------|--------|---------|
| 4578   |  120    |   113    | 142      | 375       |
| 5900   |  55   | 48     | 61      | 164     |
| 5787   |  180    | 175      | 154      | 509       |

There are several different ways to achieve this.

In the `tidyverse` the two most common methods of calculating row sums, means, etc. is to use:

`base::rowSums()` or `base::rowMeans()`

or 

`dplyr::rowwise()`

There has been some debate around which function is more efficient. Some people have said that `rowwise` is less efficient and will slow you down because it essentially is a `dplyr::group_by()` for every row in your data. However, others have said that `rowwise` has been reinvigorated and is the preferred method now. Both work well so I say take your pick.

I also want to note, that as someone who works with a lot of .sav files and users who use SPSS, **I have also included an example of how to calculate row values when your variables contain labelled NA values** (as used often in SPSS). R does not recognize labelled NA (like -999 as user-defined missing value) as an NA value in rowwise calculations. Therefore I have included an example, in [Calculate row sums or means](https://cghlewis.github.io/data-wrangling-functions/calculate-row-values/row-calcs.html), of how you may want to work with these types of variables.

**Column Sums and Means**

We may also need to calculate sums and means for columns (i.e., mean test score for the sample, sum of students across all classrooms, and so forth). Here we are usually summarizing our data, rather than adding new columns to our existing data sets.

Here is an example where we want to calculate a mean math score across all students in our sample.

|stu_id | math1  | math2  | math3  |math_score|
|-------|--------|--------|--------|---------|
| 234   |  4     |   3    | 2      | 9       |
| 255   |  3     | 5      | 2      | 10      |
| 276   |  1     | 2      | 4      | 7       |

mean_math_score  
8.67

***

## Calculate row values

* [Calculate row sums or means](https://cghlewis.github.io/data-wrangling-functions/calculate-row-values/row-calcs.html) 
* [Sum row occurrences of strings](https://cghlewis.github.io/data-wrangling-functions/calculate-row-values/row-calcs-strings.html) 
* [Calculate row sums of NA values](https://cghlewis.github.io/data-wrangling-functions/calculate-row-values/row-calcs-na.html)
* [Calculate percent agreement per pair](https://cghlewis.github.io/data-wrangling-functions/calculate-row-values/row-calcs-percent-reliable.html)

## Calculate column values

* [Calculate column sums or means](https://cghlewis.github.io/data-wrangling-functions/calculate-row-values/col-calcs.html)
* [Calculate percent adherence](https://cghlewis.github.io/data-wrangling-functions/calculate-row-values/col-calcs-percent-adhere.html)

***

**Main functions used in examples**  
|Package|Functions|
|-------|---------|
|[base](https://www.rdocumentation.org/packages/base/versions/3.6.2)| rowSums(); rowMeans()|
|[dplyr](https://dplyr.tidyverse.org/reference/rowwise.html)| rowwise(); summarise()|
|[janitor](https://rdrr.io/cran/janitor/man/adorn_totals.html)|adorn_totals() |

**Other functions used in examples**
|Package|Functions|
|-------|---------|
|[dplyr](https://dplyr.tidyverse.org/reference/rowwise.html)| mutate(); across(); c_across(); select(); case_when(); summarise(); group_by(); if_all()|
|[tidyselect](https://tidyselect.r-lib.org/reference/select_helpers.html)| starts_with(); contains()|
|[base](https://www.rdocumentation.org/packages/base/versions/3.6.2)| sum(); mean(); round(); ifelse(); diff()|
|[labelled](https://cran.r-project.org/web/packages/labelled/vignettes/intro_labelled.html)| na_values() |
|[stringr](https://stringr.tidyverse.org/)|str_detect()|
|[tidyr](https://tidyr.tidyverse.org/)|pivot_longer()|
|[haven](https://haven.tidyverse.org/)|zap_labels()|

**Resources**
* https://twitter.com/Cghlewis/status/1428710074869030916
* https://cran.r-project.org/web/packages/dplyr/vignettes/rowwise.html
* https://stackoverflow.com/questions/50646133/dplyr-if-else-vs-base-r-ifelse