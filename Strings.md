When working with education data, the following are a few examples of why you may need to edit strings in variables:

1. A string has purposefully been inserted into a variable but you want to remove it (ex: $ in salary)
2. A string has accidentally been inserted into a variable (ex: spaces in a numeric variable) and you need to remove them
3. A string has been used but you want to replace it with a better string (ex: school name is spelled wrong and you want to replace it with the correct spelling)  
4. Strings need to be combined (ex: a prefix needs to be added variable names)

Regular expressions (regex) are a huge part of matching patterns when working with strings. It is important to get familiar with regex language: https://stat.ethz.ch/R-manual/R-devel/library/base/html/regex.html

Here is a helpful regular expression editor: https://rubular.com/

## Truncate strings

* [Truncate strings](https://cghlewis.github.io/data-wrangling-functions/strings/truncate-strings.html)

## Remove values strings

* [Remove spaces from strings](https://cghlewis.github.io/data-wrangling-functions/strings/remove-spaces.html)
* [Remove values from strings](https://cghlewis.github.io/data-wrangling-functions/strings/remove-values.html)
* [Remove non-numeric values](https://cghlewis.github.io/data-wrangling-functions/strings/remove-non-numeric.html)

## Replace values in strings

* [Replace strings](https://cghlewis.github.io/data-wrangling-functions/strings/replace-values.html)
* [Replace strings in variable names](See [Name Variables](https://cghlewis.github.io/data-wrangling-functions/name-variables/modify-names.html))

## Combine strings

* [Combine strings in long data](https://cghlewis.github.io/data-wrangling-functions/strings/combine-values-long.html)
* [Combine strings in wide data](https://cghlewis.github.io/data-wrangling-functions/strings/combine-values-wide.html)
* [Combine strings in variable names](See [Name Variables](https://cghlewis.github.io/data-wrangling-functions/name-variables/concatenate-names.html))

## Locate strings

* [Detect patterns in strings](See several examples throughout [Filter](https://github.com/Cghlewis/data-wrangling-functions/wiki/Filter) and [Recode](https://cghlewis.github.io/data-wrangling-functions/recode-values/collapse-categories.html))

## Split strings

* [Split strings](See [Separate](https://github.com/Cghlewis/data-wrangling-functions/wiki/Separate))

## Count strings

* [Count strings](https://cghlewis.github.io/data-wrangling-functions/strings/count-values.html)
* [Sum row occurrences of strings](See [Calculate Row Values](https://cghlewis.github.io/data-wrangling-functions/calculate-row-values/row-calcs-strings.html))

## Extract values in strings

* [Extract values by location](https://cghlewis.github.io/data-wrangling-functions/strings/extract-values-location.html)
* [Extract values by pattern](https://cghlewis.github.io/data-wrangling-functions/strings/extract-values-pattern.html)
* [Extract and combine values](https://cghlewis.github.io/data-wrangling-functions/strings/extract-values-combine.html)

***

**Main functions used in examples**
|Package|Functions|
|--------|---------|
|[stringr](https://stringr.tidyverse.org/)|str_remove(); str_c(); str_count(); str_length(); str_sub(); str_extract(); str_trim(); str_squish(); str_detect(); str_replace(); str_trunc()|
|[tidyr](https://tidyr.tidyverse.org/)   | extract()|
|[readr](https://readr.tidyverse.org/reference/parse_number.html)|parse_number()|

**Other functions used in examples**
|Package|Functions|
|--------|---------|
|[stringr](https://stringr.tidyverse.org/)|str_to_lower()|
|[dplyr](https://dplyr.tidyverse.org/)|mutate(); across(); group_by(); summarize()|
|[tidyr](https://tidyr.tidyverse.org/)|pivot_wider(), unite()|
|[base](https://stat.ethz.ch/R-manual/R-devel/library/base/html/00Index.html)|paste(); paste0(); basename(); list2env(); ls(); nchar(); max(); lapply()|
|[janitor](https://cran.r-project.org/web/packages/janitor/vignettes/janitor.html)|tabyl()|
|[fs](https://www.tidyverse.org/blog/2018/01/fs-1.0.0/)|dir_ls()|
|[here](https://here.r-lib.org/)|here()|
|[purrr](https://purrr.tidyverse.org/)|set_names()|


**Resources**
* https://cran.r-project.org/web/packages/stringr/vignettes/regular-expressions.html
* http://edrub.in/CheatSheets/cheatSheetStringr.pdf  
* https://luisdva.github.io/RLadiesSTLregex/#/title-slide
* https://stackoverflow.com/questions/68978199/if-any-string-values-in-a-character-vector-are-in-a-column-of-a-data-frame-retu