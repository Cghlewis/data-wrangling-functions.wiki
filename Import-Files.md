These examples cover basic file imports for the most classic types of files you might encounter (Excel, csv, and tab delimited), as well as an example of how to import files from a statistical package (such as SPSS). 

The examples cover how to import individual files from your computer as well as all files within a directory. When importing all files within a directory you can either read each file into it's own separate data frame or bind them all together to make one large data frame.

Last, I also included examples of how to import less common file types, including grabbing files from a url, importing non-tabular data, and grabbing data from Google Sheets.

Note: There are *many* other packages that can be used to import data. For most of these examples I stuck with packages that fall within the `tidyverse` as they have always worked well for me.

## Import a single file

* [Import a single file from a directory](https://cghlewis.github.io/data-wrangling-functions/import-data/import-single-file.html)
* [Import a single file from a url](https://cghlewis.github.io/data-wrangling-functions/import-data/import-from-url.html)

## Import multiple files and bind
* [Import multiple files and bind them](https://cghlewis.github.io/data-wrangling-functions/import-data/import-multiple-files.html)  
* [Import files from multiple urls and bind them](https://cghlewis.github.io/data-wrangling-functions/import-data/import-from-list-url.html)

## Import multiple files and create separate data frames
* [Import multiple files and create separate data frames](https://cghlewis.github.io/data-wrangling-functions/import-data/import-multiple-files-separate.html)
* [Import multiple files, create separate data frames, and modify the data frame names during import](See [Strings](https://cghlewis.github.io/data-wrangling-functions/strings/remove-values.html))

## Import sheets from one Excel file
* [Import multiple sheets from one Excel spreadsheet and bind them](https://cghlewis.github.io/data-wrangling-functions/import-data/import-sheets-bind.html)
* [Import multiple sheets from one Excel spreadsheet and create separate data frames](https://cghlewis.github.io/data-wrangling-functions/import-data/import-sheets-separate.html)

## Import Google Sheets
* Forthcoming



***

**Main functions used in examples**
|Package|Functions|
|-------|---------|
|[fs](https://www.tidyverse.org/blog/2018/01/fs-1.0.0/)|dir_ls() |
|[haven](https://haven.tidyverse.org/)| read_sav()|
|[readxl](https://readxl.tidyverse.org/)| read_excel(); excel_sheets()|
|[readr](https://readr.tidyverse.org/)|read_csv(); read_tsv()|
|[purrr](https://purrr.tidyverse.org/)|map_dfr(); map(); list_rbind() |

**Other functions used in examples**
|Package|Functions|
|-------|---------|
|[curl](https://jeroen.cran.dev/curl/)|curl_download()|
|[base](https://www.rdocumentation.org/packages/base/versions/3.6.2)|tempfile(); list.files(); list2env(); ls()|
|[here](https://github.com/jennybc/here_here) | here()|
|[janitor](https://rdrr.io/cran/janitor/man/compare_df_cols.html)|compare_df_cols()|
|[stringr](https://stringr.tidyverse.org/)|str_subset(); str_remove()|
|[here](https://here.r-lib.org/)| here()|
|[utils](https://stat.ethz.ch/R-manual/R-devel/library/utils/html/00Index.html#H) |head()|
|[dplyr](https://dplyr.tidyverse.org/)|select(); pull()|
|[purrr](https://purrr.tidyverse.org/)|set_names()|
|[tidyselect](https://tidyselect.r-lib.org/reference/language.html)|contains()|

**Resources**
* https://github.com/rstudio/cheatsheets/blob/master/data-import.pdf
* https://dcl-prog.stanford.edu/purrr-extras.html
* https://www.gerkelab.com/blog/2018/09/import-directory-csv-purrr-readr/
* https://rstudio.github.io/cheatsheets/html/data-import.html
* https://purrr.tidyverse.org/reference/map_dfr.html