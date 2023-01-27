These functions help you name or rename your variables for the following types of situations.

1. You have data with no column names and if you do not assign variable names, R will add default column names such as X1, X2, X3 and so on.
2. You have data with nonsensical variable names and need to rename them for clarity. 
3. You may want to rename your variables to make them more descriptive, shorter, remove special characters or spaces, or to concatenate a prefix or suffix to your variables. 

The following examples cover common variable naming, renaming, and cleaning functions you can use.

Some variable naming best practices are to make variable names:
1. Short but descriptive
2. No spaces between words
3. No special characters included

Common variable naming styles:
* snake_case
* SCREAMING_SNAKE_CASE
* UpperCamelCase or PascalCase
* camelCase
* kebab-case

---

A few things to know about specific functions:

* The `dplyr::rename()` formula is *new value=old value*, this is opposite of `dplyr::recode()`.

## Name variables

* [Set all variable names](https://cghlewis.github.io/data-wrangling-functions/name-variables/set-variable-names.html)
* [Rename select variables](https://cghlewis.github.io/data-wrangling-functions/name-variables/rename-variables.html)
* [Name variables using a data dictionary](https://cghlewis.github.io/data-wrangling-functions/name-variables/name-variables-using-data-dict.html)

## Modify existing variable names

* [Modify existing variable names](https://cghlewis.github.io/data-wrangling-functions/name-variables/modify-names.html)
* [Concatenate to existing variable names](https://cghlewis.github.io/data-wrangling-functions/name-variables/concatenate-names.html)
* [Clean existing variable names](https://cghlewis.github.io/data-wrangling-functions/name-variables/clean-names.html)


***

**Main functions used in examples**
|Package|Functions|
|-------|---------|
|[purrr](https://purrr.tidyverse.org/) | set_names()|
|[dplyr](https://www.rdocumentation.org/packages/dplyr/versions/0.7.8) | rename(); rename_with()|
|[janitor](https://cran.r-project.org/web/packages/janitor/vignettes/janitor.html) | clean_names()|

**Other functions used in examples**
|Package|Functions|
|-------|---------|
|[base](https://www.rdocumentation.org/packages/base/versions/3.6.2) | names(); paste0(); toupper(); tolower()|
|[tidyselect](https://tidyselect.r-lib.org/reference/language.html) |all_of(); contains()|  
|[stringr](https://www.rdocumentation.org/packages/stringr/versions/1.4.0) | str_replace(); str_remove(); str_to_upper(); str_c()|
|[tibble](https://tibble.tidyverse.org/reference/enframe.html)|deframe()|
|[readxl](https://readxl.tidyverse.org/)|read_excel()|; 

**Resources**
* http://kbroman.org/dataorg/pages/names.html
* https://twitter.com/allison_horst/status/1205702878544875521/photo/1
* https://cran.r-project.org/web/packages/janitor/vignettes/janitor.html#clean-data.frame-names-with-clean_names
* https://dplyr.tidyverse.org/reference/select.html
* https://dplyr.tidyverse.org/reference/rename.html
* https://cran.r-project.org/web/packages/stringr/vignettes/regular-expressions.html
* https://github.com/rstudio/cheatsheets/blob/master/strings.pdf
* https://www.tidyverse.org/blog/2020/03/dplyr-1-0-0-select-rename-relocate/
* https://www.mattroumaya.com/post/52-different-ways-to-rename-a-column-in-r/
* https://tidyselect.r-lib.org/reference/faq-external-vector.html