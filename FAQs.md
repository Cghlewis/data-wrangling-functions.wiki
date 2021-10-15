Below are foundational concepts that I think need to be understood before working with the functions in this wiki. Full disclosure: I am not an expert and am still learning every day. Below is my best interpretation of each. 

## Tidyverse

The examples in this wiki are `tidyverse` focused. That is what I am most comfortable with using and it allows all of your data manipulation to have an underlying framework which I find really helpful in keeping your code cohesive. When you `install.packages("tidyverse")` you will install a collection of packages that make up the tidyverse framework. While many packages will be installed simply by installing the `tidyverse`, some affiliated packages may not automatically install and will need to be added separately.

https://www.tidyverse.org/

## %>%

Many of these examples will include the use of the pipe `%>%` from the `magrittr` package. This package is part of the `tidyverse`. The pipe allows you to seamlessly pipe the output of one function into another function. 
You can think of code like this: data %>% function %>% function %>% function
As: Use this data THEN do this THEN do this THEN do this

https://magrittr.tidyverse.org/reference/pipe.html

https://bioconnector.github.io/workshops/r-dplyr-yeast.html#the_pipe:_%%

## NSE

This will be some information about non standard evaluation.

## c()

Throughout the examples you will see c() used. c stands for *combine*. Oftentimes we are combining variables (column names) into a vector to do some sort of selection/manipulation on. 

https://www.rdocumentation.org/packages/base/versions/3.6.2/topics/c

## ~

## Tidy Evaluation

https://dplyr.tidyverse.org/articles/programming.html