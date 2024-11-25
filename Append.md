There are many use cases for appending/stacking data. Some examples include:

* Combining similar data across cohorts
* Combining similar data collected from different sites or links
* Combining similar data collected across time

<img src="https://cghlewis.com/blog/joins/img/fig11.PNG" width="500"/>

The examples in this page use `dplyr::bind_rows()`. Using this function, columns are matched by variable names. Therefore, it is imperative that variables are named and formatted identically across datasets (e.g., same variable types).

## Append data

*  [Append data](https://cghlewis.com/blog/joins/#vertical-joins) (This link will take you to examples in an external blog post)

***

**Main functions used in examples**
|Package|Functions|
|--------|---------|
|[dplyr](https://dplyr.tidyverse.org/index.html)|bind_rows()|

**Other functions used in examples**
|Package|Functions|
|--------|---------| 
|[janitor](https://cran.r-project.org/web/packages/janitor/vignettes/janitor.html)|compare_df()|
|[dplyr](https://dplyr.tidyverse.org/index.html)|mutate(); relocate()|

**Resources**

* https://stackoverflow.com/questions/42887217/difference-between-rbind-and-bind-rows-in-r