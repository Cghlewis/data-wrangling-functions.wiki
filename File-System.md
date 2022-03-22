The examples here are all about working with your file system. Any time you are programming in R you will need to know how to interface with your file system. At the bare minimum you will need to know things like
1. What directory are you working in?
2. What is the path to my file?
3. What files exist in my directory?

And at a more functional level, working with packages/functions that interface with your file system allows you to programmatically work with objects in your system, rather than manually doing things like create folders, copy files, and rename files.

Ex: Consider a scenario where I collect classroom observations every day.

Each day I do the following: 
1. Create a new folder for that day's observations (ex: "obs_YYYY-MM-DD").
2. Drop all that days' observations into that file.
3. Create some sort of summary file from those observations.
4. Then copy that summary file into another folder (ex: "all_obs) that houses all the summary files from each day, and rename each summary file with a date attached (ex: "summary_obs_YYYY-MM-DD").

We could programmatically do many of these steps including creating folders, copy files, and rename files.

## Review files

* [Review files in a directory](https://cghlewis.github.io/data-wrangling-functions/directories/review-files.html)

## Create folders

* [Create folders](https://cghlewis.github.io/data-wrangling-functions/directories/create-folders.html)

## Rename files

* [Rename files](https://cghlewis.github.io/data-wrangling-functions/directories/rename-files.html)

## Copy files

* [Copy files](https://cghlewis.github.io/data-wrangling-functions/directories/copy-files.html)

## Delete files

* [Delete files](https://cghlewis.github.io/data-wrangling-functions/directories/delete-files.html)

***

**Main packages used in examples**
* [here](https://here.r-lib.org/)
* [fs](https://www.tidyverse.org/blog/2018/01/fs-1.0.0/)

**Other packages utilized**

**Resources
* https://epirhandbook.com/en/directory-interactions.html
* https://cfss.uchicago.edu/notes/safe-filepaths/
* https://bash-intro.rsquaredacademy.com/
