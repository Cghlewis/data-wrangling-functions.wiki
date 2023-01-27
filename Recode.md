These are functions used for recoding values. Recoding often happens in situations such as:

* Research scales need to be reverse coded for scoring
* NA values need to be recoded
* A value was coded wrong in a survey and needs to be recoded
* A character variable needs to be recoded into a numeric variable
* Survey participants were allowed to write in responses to a question and similar responses need to be collapsed into the same categories in order to standardize your variable
* Several response categories need to be collapsed into a smaller number of categories  
* A multiple choice question needs to be scored to correct or incorrect

---

A few things to know about specific functions:

1. `dplyr::case_when()` will evaluate in order, so proceed from most specific to most general. The function will not write over a previous evaluation even if something meets a new criteria. I’ll show an example of that in Collapse Categories below. Tricky examples of work with NA values in `dplyr::case_when()` can be found in [Create Variables](https://cghlewis.github.io/data-wrangling-functions/create-variables/add-new-columns-recode.html).

2. `dplyr::if_else()` will not evaluate NAs as TRUE or FALSE and therefore will return NAs. If you want to specifically evaluate NAs you will need to call out NAs. I’ll show an example of that in Collapse Categories below.

3. The `dplyr::recode()` formula is: old value=new value, this is opposite of `dplyr::rename()`.

4. The `dplyr::recode_factor()` formula is: old value=new value, this is opposite of `dplyr::rename()`

5. The `forcats::fct_recode()` formula is: new value=old value, this is opposite of `dplyr::recode()` but the same as `dplyr::rename()`


## Recode values

* [Recode values for one variable](https://cghlewis.github.io/data-wrangling-functions/recode-values/recode-values.html)  
* [Recode factors](https://cghlewis.github.io/data-wrangling-functions/recode-values/recode-factors.html)  
* [Recode dates](https://cghlewis.github.io/data-wrangling-functions/recode-values/recode-dates.html)  
* [Recode same values for multiple variables](https://cghlewis.github.io/data-wrangling-functions/recode-values/recode-values-multiple.html)
* [Reverse code values](https://cghlewis.github.io/data-wrangling-functions/recode-values/reverse-code-values.html)
* [Recode NA](https://cghlewis.github.io/data-wrangling-functions/recode-values/recode-na.html)
* [Recode using a packaged dictionary](https://cghlewis.github.io/data-wrangling-functions/recode-values/recode-dictionary.html)

## Collapse categories

* [Collapse categories](https://cghlewis.github.io/data-wrangling-functions/recode-values/collapse-categories.html)


***

**Main functions used in examples**
|Package|Functions|
|-------|---------|
|[dplyr](https://dplyr.tidyverse.org/reference/recode.html)| recode(); recode_factor(); case_when(); na_if(); if_else()|  
|[tidyr](https://tidyr.tidyverse.org/index.html) | replace_na()| 
|[gendercoder](https://github.com/ropenscilabs/gendercoder)|recode_gender()|
|[forcats](https://forcats.tidyverse.org/)|fct_recode()|

**Other functions used in examples**
|Package|Functions|
|-------|---------|
|[dplyr](https://dplyr.tidyverse.org/reference/recode.html)| mutate(); across(); if_any(); if_all(); rename_with(); tolower(); filter(); select()|  
|[base](https://www.rdocumentation.org/packages/base/versions/3.6.2) | as.numeric(); levels(); paste0(); table(); is.numeric()|
|[janitor](https://cran.r-project.org/web/packages/janitor/vignettes/janitor.html) | tabyl()|
|[stringr](https://stringr.tidyverse.org/)|str_detect(); regex()|
|[labelled](https://cran.r-project.org/web/packages/labelled/vignettes/intro_labelled.html)|val_labels()|
|[tidyselect](https://tidyselect.r-lib.org/)|everything(); all_of()|
|[purrr](https://purrr.tidyverse.org/)|map()|

**Resources**
* https://datascienceineducation.com/c07.html
* https://www.rdocumentation.org/packages/dplyr/versions/0.7.8/topics/case_when
* http://larmarange.github.io/labelled/reference/recode.haven_labelled.html

