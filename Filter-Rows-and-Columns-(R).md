```
# Install tidyverse package (if not installed already): 
packages.install("tidyverse")

# Load tidyverse
library(tidyverse)

## FILTER ROWS ##

# "Where 'variable1' equals 2 and 'variable3' does NOT equal 5 OR 'variable4' is not missing "

# With dplyr
dataset <- dataset %>%
  dplyr::filter(variable1==2 & variable3!=5 | is.na(variable4)==TRUE)

# With conventional code ( dataset[<rows>, <columns>] )
dataset <- dataset[dataset$variable1==2 & dataset$variable3!=5 | is.na(dataset$variable4)==TRUE, ]



## FILTER COLUMNS ##

# Keep only variables variable1 and variable2

# With dplyr
dataset <- dataset%>%
  dplyr::select(variable1, variable2)

# With conventional code
dataset <- dataset[, c("variable1", "variabl2")]

# Alternatively, if variable1 and variable2 are column numbers 1 and 2 
#The colon means "through"
dataset <- dataset[, 1:2]

```