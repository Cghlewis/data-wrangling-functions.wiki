Filtering rows or columns is typically done using the `dplyr` package. However I do cover a few alternative packages to use, specifically when you want to drop empty rows or columns.

Filtering columns is generally straightforward using the `dplyr::select()` function. 

However, filtering rows can be more complex. There is some terminology/functions to understand first.

The and/or operator:

|Operator|Meaning|
|-------|--------|
| \|    | OR     |
|  &    | AND    |
| ,     | AND    |
| xor   |        |

The 4 versions of filter (`filter`, `filter_if`, `filter_at`, `filter_all`)

As well as `if_any` and `if_all` from the `dplyr` package to apply a function across multiple columns.

https://blog.exploratory.io/filter-data-with-dplyr-76cf5f1a258e

https://suzan.rbind.io/2018/02/dplyr-tutorial-3/#filtering-rows-based-on-a-numeric-variable