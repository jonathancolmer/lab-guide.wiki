```
# Install tidyverse package (if not installed already): 
packages.install("tidyverse")

# Load tidyverse
library(tidyverse)

# Merge two datasets based on a shared column called "keyvar."
# Only rows with matching "keyvar" values in both datasets will be kept.
merged_inner_join <- merge(x = dataset1, y = dataset2, by = "keyvar") 

# Merge two datasets using two common columns ("keyvar1" and "keyvar2") to match records.
# This merge keeps every row from dataset1, and adds information from dataset2 where the key values match.
merged_left_join <- merge(x = dataset1, y = dataset2, by = c("keyvar1", "keyvar2"), all.x = TRUE)

# Use the left_join function (from dplyr) to achieve the same result as the previous left join.
left_joined <- left_join(x = dataset1, y = dataset2, by = c("keyvar1", "keyvar2"))

# If both datasets have their rows in the same order already,
# you can simply attach their columns side-by-side using cbind.
columns_binded <- cbind(dataset1, dataset2)
```