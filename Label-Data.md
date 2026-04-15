These are functions for adding metadata, such as variable and value labels, to your data in R. There are several reasons you may want to work with labelled data. 

1. It improves interpretation if you are importing/exporting to programs that allow for this kind of embedded metadata (SPSS, SAS, or Stata datasets). 
2. It can also aid in interpretation of information while working in R. You can see variable labels when you view the data.  
3. It improves readability of outputs such as graphs, tables, and codebooks. Check out Shannon Pileggi's [blog post](https://www.pipinghotdata.com/posts/2022-09-13-the-case-for-variable-labels-in-r/) and Posit Conf [slides](https://www.pipinghotdata.com/talks/2024-08-13-context-is-king/), as well as my R-Ladies NYC [presentation](https://cghlewis.com/talk/rladies_nyc/) for examples of how labelled data is used in various outputs.

Almost all functions I cover here come from the `haven` or `labelled` package (with a brief dip into the `rio` and `sjPlot` package). I use `labelled` mainly because it works best for my workflow, where I typically import/export data using the `haven` package and it works well with the `%>%` operator as well. 

However, I do not cover the `labelled::labelled_spss()` function in my examples because I find it has compatibility issues with other functions in the `labelled` package. You can read about it [here](https://github.com/Cghlewis/data-wrangling-functions/blob/main/labelling-data/labelled-spss.md) for more information.

The examples below can apply to SPSS, SAS, or Stata datasets. However the missing value functions I cover are SPSS specific. Functions for working with SAS and Stata missing values (such as tagged NAs) are not covered here but information on those functions can be found [here](https://larmarange.github.io/labelled/).

Several Notes: 

1. When you add value labels using the `labelled` package, the class for those variables will become *haven_labelled*, unless you add value labels using `labelled::labelled_spss()`, then the class will be *haven_labelled_spss*. 
2. When you add missing value labels to a variable using any function in `labelled`, the class for that variable will become *haven_labelled_spss*. 
3. When you add variable labels to a dataset those variables will not change class to *haven_labelled* or *haven_labelled_spss* unless you also add value labels or missing value labels using any `labelled` function or add variable labels using `labelled::labelled_spss()`.
4. When you import data from SPSS, SAS, or Stata with labels using `haven`, the same rules as above will apply. Any variable with simply a variable label will not change class (ex: numeric). However, any variable with a value label will be *haven_labelled*. Also, if you import an SPSS file with `haven` using the *user_na=TRUE* option and you have missing value labels in your data, then the class for those variables will be *haven_labelled_spss*. 

There is another package `sjlabelled` that has similar label adding functions but do not update the variable class. The `sjlabelled` package can be a great one for adding labels for the purposes of plotting, when you don't necessarily want to change your variable classes. More information on `sjlabelled` can be found [here](https://www.rdocumentation.org/packages/sjlabelled/versions/1.1.7).

----

**A word of warning.** There are times when the ordering of how you apply labels may matter. Every once in a while I have labels disappear (say if I apply the variable labels first and then later apply the value labels, my variable labels may disappear, I’m not sure why). If you have issues with labels disappearing, consider applying them in this order to preserve information:  
1. value labels
2. assign missing values
3. variable labels


## Add value labels

* [Add value labels](https://cghlewis.github.io/data-wrangling-functions/labelling-data/add-value-labels.html)
* [Add value labels using a wide formatted data dictionary](https://cghlewis.github.io/data-wrangling-functions/labelling-data/add-value-labels-dictionary-wide.html)
* [Add value labels using a long formatted data dictionary](https://cghlewis.github.io/data-wrangling-functions/labelling-data/add-value-labels-dictionary.html)

## Assign missing values

* [Assign missing values](https://cghlewis.github.io/data-wrangling-functions/labelling-data/add-na-value-labels.html)

## Add variable labels

* [Add variable labels](https://cghlewis.github.io/data-wrangling-functions/labelling-data/add-variable-labels.html)
* [Add variable labels using a data dictionary](https://cghlewis.github.io/data-wrangling-functions/labelling-data/add-variable-labels-dictionary.html)

## Review labelled data

* [Review labelled data](https://cghlewis.github.io/data-wrangling-functions/labelling-data/reviewing-labelled-data.html)

## Copy labels

* [Copy labels](https://cghlewis.github.io/data-wrangling-functions/labelling-data/copy-labels.html)

## Convert numeric values to labels

* [Convert numeric values to labels](https://cghlewis.github.io/data-wrangling-functions/labelling-data/convert-values-to-labels.html)

## Import/Export labelled data

* [Import/export labelled data](https://cghlewis.github.io/data-wrangling-functions/labelling-data/import-export-labelled-data.html)

## Calculating variables with labelled NA

* [Calculate row sums or means with labelled NA values](See [Calculate Row Values](https://cghlewis.github.io/data-wrangling-functions/calculate-row-values/row-calcs.html))


***

**Main functions used in examples**
|Package|Functions|
|-------|---------|
|[haven](https://haven.tidyverse.org/)| read_sav(); write_sav()|
|[labelled](http://larmarange.github.io/labelled/)|set_value_labels(); val_labels(); add_value_labels(); labelled(); set_na_values(); na_values(); set_variable_labels(); var_label(); look_for(); copy_labels_from()|
|[sjPlot](https://strengejacke.github.io/sjPlot/reference/view_df.html)| view_df()|
|[rio](https://cran.r-project.org/web/packages/rio/vignettes/rio.html)| characterize()|

**Other functions used in examples**
|Package|Functions|
|-------|---------|
|[dplyr](https://dplyr.tidyverse.org/)|across(); mutate(); filter(); select(); all_of()|
|[snakecase](https://cran.r-project.org/web/packages/snakecase/snakecase.pdf)| to_sentence_case()|
|[tidyselect](https://tidyselect.r-lib.org/reference/language.html)|starts_with(); everything()|
|[knitr](https://cran.r-project.org/web/packages/kableExtra/vignettes/awesome_table_in_html.html)| kable()|   
|[base](https://www.rdocumentation.org/packages/base/versions/3.6.2)| as.list()|    
|[openxlsx](https://ycphs.github.io/openxlsx/reference/index.html) | write.xlsx()|  
|[purrr](https://purrr.tidyverse.org/)|map()|
|[stringr](https://stringr.tidyverse.org/)|str_replace_all()|
|[tibble](https://tibble.tidyverse.org/)|deframe()|

**Resources**
* https://www.pipinghotdata.com/posts/2020-12-23-leveraging-labelled-data-in-r/
* https://cran.r-project.org/web/packages/labelled/vignettes/intro_labelled.html
* https://cran.r-project.org/web/packages/labelled/labelled.pdf
* https://www.rdocumentation.org/packages/labelled/versions/2.7.0
* https://martinctc.github.io/blog/working-with-spss-labels-in-r/
* https://joseph.larmarange.net/intro_labelled.html
* http://larmarange.github.io/labelled/reference/var_label.html
* https://raw.githubusercontent.com/rstudio/cheatsheets/main/labelled.pdf  
* https://wlm.userweb.mwn.de/SPSS/wlmsmiss.htm 
* https://stackoverflow.com/questions/43529972/set-missing-values-for-multiple-labelled-variables
* https://www.kylehusmann.com/posts/2024/why-scientists-prefer-proprietary
* https://interlacer.kylehusmann.com/