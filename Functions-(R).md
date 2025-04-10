Functions in R are reusable blocks of code that take inputs, perform computations, and return outputs. They help simplify complex tasks by encapsulating operations so you can call (run) the function multiple times with different arguments. 

```
# Install tidyverse package (if not installed already): 
packages.install("tidyverse")

# Load tidyverse
library(tidyverse)

# Functions can be used to run two sets or arguments in parallel.

## Intuitive Example: Attaching Year Information to a Dataset ##

# The following example attaches two columns of year data to a dataset.

# Define two sequences:
# - 'year_t_list' contains the current years (e.g., 2010, 2011, 2012)
# - 'year_tminus1_list' contains the corresponding previous years (e.g., 2009, 2010, 2011)
year_t_list      <- 2010:2012       # Current year tags
year_tminus1_list <- 2009:2011      # Previous year tags

# Create an empty list to store the modified datasets
append_list <- list()

# Define a function that takes a current year (i) and a previous year (s),
# then attaches these as new columns to the dataset.
append_function <- function(i, s) {
  
  # Add the current year 'i' to a new column called 'year_t'
  dataset_in_loop$year_t <- i
  
  # Add the previous year 's' to a new column called 'year_tminus1'
  dataset_in_loop$year_tminus1 <- s
  
  # Append the modified dataset to the global list 'append_list'
  # The double arrow <<- is used to modify the 'append_list' outside the function's local scope.
  append_list[[i]] <<- dataset_in_loop
}

# Call the function to loop over the year sequences in parallel using mapply.
# For each pair (current year, previous year), the function 'append_function'
# is applied, creating a new, tagged version of the dataset.
mapply(i = year_t_list, s = year_tminus1_list, append_function)
```
