When working with education data, the following instances may occur where you need to edit strings in variables:

1. A string has purposefully been inserted into a variable but you want to remove it (ex: $ in salary)
2. A string has accidentally been inserted into a variable (ex: spaces in a numeric variable) and you need to remove them
3. A string has been used but you want to replace it with a better string (ex: school name is spelled wrong and you want to replace it with the correct spelling)  
4. Strings need to be combined (ex: a prefix needs to be added variable names)

## Remove values strings

* [Remove spaces from strings]
* [Remove values from strings]

## Replace values in strings

* [Replace strings]


* [Combine strings]
* [Extract strings]

***

**Main functions used in examples**
|Package|Functions|
|--------|---------|
|[stringr](https://stringr.tidyverse.org/)|str_c(); str_count(); str_length(); str_sub(); str_extract(); str_trim(); str_squish()|

**Other functions used in examples**
|Package|Functions|
|--------|---------| 


**Resources**
* https://cran.r-project.org/web/packages/stringr/vignettes/regular-expressions.html
* http://edrub.in/CheatSheets/cheatSheetStringr.pdf