There are many situations in education research where you may need to randomly sample or randomize something. A few examples include:

1. Randomly sampling a group of participants for surveying
2. Randomly assigning treatment to a group of participants
3. Randomly assigning unique identifiers to participants

## Randomly sample
* [Randomly sample from groups](https://cghlewis.github.io/data-wrangling-functions/calculate-row-values/row-calcs.html) 

## Randomize a variable
* [Randomly assign a treatment value](https://cghlewis.github.io/data-wrangling-functions/calculate-row-values/row-calcs.html) 

## Assign a random ID variable
* [Create a random ID variable](https://cghlewis.github.io/data-wrangling-functions/create-variables/add-random-id-column.html) 


***

**Main functions used in examples**  
|Package|Functions|
|-------|---------|
|[base](https://www.rdocumentation.org/packages/base/versions/3.6.2)| rowSums(); rowMeans()|
|[dplyr](https://dplyr.tidyverse.org/reference/rowwise.html)| rowwise() |
|[janitor](https://rdrr.io/cran/janitor/man/adorn_totals.html)|adorn_totals() |

**Other functions used in examples**
|Package|Functions|
|-------|---------|
|[dplyr](https://dplyr.tidyverse.org/reference/rowwise.html)| mutate(); across(); c_across(); select() |
|[tidyselect](https://tidyselect.r-lib.org/reference/select_helpers.html)| starts_with(); contains()|
|[base](https://www.rdocumentation.org/packages/base/versions/3.6.2)| sum();round(); ifelse()|
|[labelled](https://cran.r-project.org/web/packages/labelled/vignettes/intro_labelled.html)| na_values() |

**Resources**



