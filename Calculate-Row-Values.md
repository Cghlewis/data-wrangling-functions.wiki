In education, we often create sum scores or means scores for different measures. And when your data is structured in a wide format, you will want those scores to be calculated row-wise for every individual in your data. 

You may also want to calculate a total for something like a demographic as well, **like # of male students + # of female students**, to get a total number of students per teacher, school or district. And again, depending on how your data is structured, those numbers may need to be calculated row-wise.

There are several different ways to achieve this.

In the `tidyverse` the two most common methods of calculating row sums, means, etc. is to use:

`base::rowSums()` or `base::rowMeans()`

or 

`dplyr::rowwise()`

## Calculate row values

*  [Complete long data](https://cghlewis.github.io/data-wrangling-functions/complete/complete-long.html)

<br>

## Main packages used in examples    
[dplyr](https://dplyr.tidyverse.org/index.html)

