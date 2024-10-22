There are many situations in education research where you may need to randomly sample or randomize variable values. A few examples include:

1. Randomly sampling a group of participants for surveying
2. Randomly assigning treatment to a group of participants
3. Randomly assigning unique identifiers to participants

## Randomly sample
* [Randomly sample from groups](https://cghlewis.github.io/data-wrangling-functions/randomize/randomize-cases.html) 

## Randomize a variable
* [Randomly assign a treatment value](https://cghlewis.github.io/data-wrangling-functions/randomize/randomize-variable.html) 

## Assign a random ID variable
* [Create a random ID variable](https://cghlewis.github.io/data-wrangling-functions/randomize/add-random-id-column.html) 


***

**Main functions used in examples**  
|Package|Functions|
|-------|---------|
|[base](https://www.rdocumentation.org/packages/base/versions/3.6.2)| sample()|
|[dplyr](https://dplyr.tidyverse.org/)| slice_sample() |

**Other functions used in examples**
|Package|Functions|
|-------|---------|
|[base](https://www.rdocumentation.org/packages/base/versions/3.6.2)| set.seed()|
|[dplyr](https://dplyr.tidyverse.org/)| mutate(); across(); group_by(); pull(); filter(); n(); left_join(); distinct()|
|[janitor](https://cran.r-project.org/web/packages/janitor/vignettes/janitor.html)|tabyl() |
|[tibble](https://tibble.tidyverse.org/) | tibble()|
|[stringr](https://stringr.tidyverse.org/)|str_to_title()|
|[tidyr](https://tidyr.tidyverse.org/)|nest()

**Resources**



