Some of the most common variable classes you will encounter include:

* Character
* Numeric (Double)
* Integer
* Factor
* Date
* POSIXt
* Logical

And common data types include:

* Character
* Numeric (Double)
* Integer
* Logical

## Review variable structure

* [Review data types](https://cghlewis.github.io/data-wrangling-functions/data-type/review-data-type.html)

## Convert variable class

* [Convert variable class to numeric](https://cghlewis.github.io/data-wrangling-functions/data-type/convert-variable-class-numeric.html)  
* [Remove non-numeric values and convert to numeric](See [Strings](https://cghlewis.github.io/data-wrangling-functions/strings/remove-non-numeric.html))
* [Convert variable class to character](https://cghlewis.github.io/data-wrangling-functions/data-type/convert-variable-class-character.html)  
* [Convert variable class to factor](https://cghlewis.github.io/data-wrangling-functions/data-type/convert-variable-class-factor.html)   
* [Convert variable class to date](https://cghlewis.github.io/data-wrangling-functions/data-type/convert-variable-class-date.html)

## Convert variable class using a dictionary

* [Convert variable class using a dictionary](https://cghlewis.github.io/data-wrangling-functions/data-type/convert-data-dictionary.html)


***

**Main functions used in examples**
|Package|Functions|
|-------|--------|
|[base](https://www.rdocumentation.org/packages/base/versions/3.6.2)|class(); typeof(); as.factor(); as.numeric(); as.character()|
|[utils](https://www.rdocumentation.org/packages/utils/versions/3.6.2)|str() |
|[lubridate](https://lubridate.tidyverse.org/)|as_date(); as_datetime(); mdy(); parse_date_time() |
|[forcats](https://forcats.tidyverse.org/reference/fct_relevel.html)| as_factor(); fct_relevel()|
|[janitor](https://cran.r-project.org/web/packages/janitor/vignettes/janitor.html)|excel_numeric_to_date() |
|[dplyr](https://dplyr.tidyverse.org/)| glimpse()|

**Other functions used in examples**
|Package|Functions|
|-------|--------|
|[base](https://www.rdocumentation.org/packages/base/versions/3.6.2)|attributes(); levels(); paste0()|
|[dplyr](https://dplyr.tidyverse.org/)| mutate(); across(); all_of(); pull()|
|[purrr](https://purrr.tidyverse.org/)|map() |
|[tidyselect](https://tidyselect.r-lib.org/reference/language.html)| everything(); where()|
|[lubridate](https://lubridate.tidyverse.org/)|month(); day()|

**Resources**
* https://tibble.tidyverse.org/articles/types.html
* https://swcarpentry.github.io/r-novice-inflammation/13-supp-data-structures/
* https://resbaz.github.io/2014-r-materials/lessons/01-intro_r/data-structures.html
* https://mgimond.github.io/ES218/Week02a.html
* https://stackoverflow.com/questions/8855589/a-comprehensive-survey-of-the-types-of-things-in-r-mode-and-class-and-type
* https://evoldyn.gitlab.io/evomics-2018/ref-sheets/R_lubridate.pdf
* https://www.youtube.com/watch?v=_rPde-SPDVE
* https://www.youtube.com/watch?v=OEweA4yVAuI
* https://www.r-bloggers.com/2013/08/date-formats-in-r/
* https://rdrr.io/cran/janitor/man/excel_numeric_to_date.html  
* https://epirhandbook.com/en/working-with-dates.html