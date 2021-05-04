These are functions to complete your data using values available elsewhere in your data.

This includes functions to complete long data, such as filling in missing *years* and *schools* in the columns below using existing values. You see this kind of formatting a lot in Excel spreadsheets.

|school        | year      | grade  |  num_students   |
|--------------|-----------|--------|-----------------|
|School A      | 2010      |5       | 100             |
|NA            | NA        |6       | 150             |
|NA            | NA        |7       | 160             |

As well as functions to complete wide data, such as filling in missing *gender* from the 19-20 school year, with gender reported from previous years.

|s_id          | gender_1718 |gender_1819  |gender_1920 |
|--------------|-------------|-------------|------------|
|150           | male        |male         | NA         |
|160           | NA          |female       | female     |
|170           | non-binary  | NA          | NA         |

## Complete long data

* [Complete long data](https://cghlewis.github.io/data-wrangling-functions/complete/complete-long.html)

## Complete wide data

* [Complete wide data](https://cghlewis.github.io/data-wrangling-functions/complete/complete-wide.html)

<br>

## Main packages used in examples
[tidyr](https://tidyr.tidyverse.org/)      
[dplyr](https://dplyr.tidyverse.org/index.html)