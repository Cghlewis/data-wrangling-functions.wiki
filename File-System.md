Any time you are programming in R you will need to know how to interface with your file system. At minimum you will need to know things like
1. What directory are you working in?
2. What is the path to your file?
3. What files exist in your directory?

And at a more functional level, working with packages/functions that interface with your file system allows you to programmatically work with objects in your system, rather than manually doing things like create folders, copy files, and rename files.

Consider a scenario where you collect classroom observations every day.

Each day you do the following: 
1. Create a new folder for that day's observations (ex: "obs_YYYY-MM-DD").
2. Drop that day's observations into that folder.
3. Create a summary file from those observations.
4. Then copy that summary file into another folder (ex: "all_obs) that houses all the summary files from each day, and rename each summary file with a date attached (ex: "summary_obs_YYYY-MM-DD").

We could programmatically do many of these steps including creating folders, copying files, and renaming files.

## Review files

* [Review files in a directory](https://cghlewis.github.io/data-wrangling-functions/file-system/review-files.html)

## Create folders

* [Create folders](https://cghlewis.github.io/data-wrangling-functions/file-system/create-folders.html)

## Rename files

* [Rename files](https://cghlewis.github.io/data-wrangling-functions/file-system/rename-files.html)

## Copy files

* [Copy files](https://cghlewis.github.io/data-wrangling-functions/file-system/copy-files.html)

## Check files exist

* [Check files exists](https://cghlewis.github.io/data-wrangling-functions/file-system/check-files.html)

## Delete files

* [Delete files](https://cghlewis.github.io/data-wrangling-functions/file-system/delete-files.html)

***

**Main functions used in examples**

|Package|Functions|
|-------|---------|
|[here](https://here.r-lib.org/)|here() |
|[fs](https://www.tidyverse.org/blog/2018/01/fs-1.0.0/)|dir_ls(); file_info(); dir_create(); file_move(); file_copy(); file_delete()|
|[base](https://www.rdocumentation.org/packages/base/versions/3.6.2)|basename(); file.exists(); exists()|

**Other functions used in examples**

|Package|Functions|
|-------|---------|
|[dplyr](https://dplyr.tidyverse.org/)|select(); slice(); arrange(); slice_head(); pull() |
|[readxl](https://readxl.tidyverse.org/)|read_excel() |
|[stringr](https://stringr.tidyverse.org/)| str_replace(); str_subset(); str_extract_all(); str_replace()|
|[base](https://www.rdocumentation.org/packages/base/versions/3.6.2)|which.max(); paste0(); as.character(); length()|
|[lubridate](https://lubridate.tidyverse.org/)|today()|
|[purrr](https://purrr.tidyverse.org/)|map_dfr()|

**Resources**
* https://cran.r-project.org/web/packages/fs/vignettes/function-comparisons.html
* https://epirhandbook.com/en/directory-interactions.html
* https://cfss.uchicago.edu/notes/safe-filepaths/
* https://bash-intro.rsquaredacademy.com/
* http://jenrichmond.rbind.io/post/how-to-use-the-here-package/  
* https://www.anyamemensah.com/blog/check-for-file
* https://rfortherestofus.com/2025/01/fs-file-management
