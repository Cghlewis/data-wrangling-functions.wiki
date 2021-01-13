These are functions for adding metadata, such as variable and value labels, to your data. This is helpful when working with (importing/exporting) SPSS, SAS or Stata datasets that allow for this kind of embedded metadata.

## Labeling data using the `labelled` package

***

I prefer to use the `labelled` package as it's best for working with data imported or exported using the `haven` package and it works well with the `tidyverse` pipe. The examples below can apply to SPSS, SAS, or Stata datasets. However the missing value functions I cover are SPSS specific. Functions for working with SAS and Stata missing values (such as tagged NAs) are not covered here but information on those functions can be found [here](https://larmarange.github.io/labelled/).

Note: When you import data from SPSS, SAS, or Stata with value labels, the class for those variables will be *haven_labelled*
Note: When you add value labels to a variable, the class for that variable will become *haven_labelled*
Note: When you add missing value labels to a variable, the class for that variable will become *haven_labelled_spss*

### Adding value labels

* [Add value labels](https://github.com/Cghlewis/data-wrangling-functions/blob/main/add-value-labels.R)

* [Add missing value labels](https://github.com/Cghlewis/data-wrangling-functions/blob/main/add-na-value-labels.R)

### Adding variable labels

* [Add variable labels](https://github.com/Cghlewis/data-wrangling-functions/blob/main/add-variable-labels.R)

### Review labelled data

* [Review labeled data](https://github.com/Cghlewis/data-wrangling-functions/blob/main/reviewing-labelled-data.R)

## Labeling data using the `sjlabelled` package

***

If you use labeling functions from `sjlabelled` just know that you will not want to export data with `haven`, you may lose some of your metadata. You will want to export with `sjlabelled::write_spss`. Another option is to use `sjlabelled` functions and then convert your labels to labelled data using `labelled::to_labelled`.