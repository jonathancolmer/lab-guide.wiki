```
## This code demonstrates how to append (i.e., combine) two or more datasets that share the same variables

# Load necessary libraries:
library(tidyverse)

# ==================================================
# Example 1: Appending Two Datasets
# ==================================================

# When you have exactly two datasets (dataset1 and dataset2) with identical variable names,
# you can use the rbind() function which "binds" the rows of the two datasets together.
appended_datasets <- rbind(dataset1, dataset2)
# 'appended_datasets' now holds the combined data from both dataset1 and dataset2.


# ==================================================
# Example 2: Appending Multiple Datasets Using a For Loop
# ==================================================

# When appending more than two datasets, it's often useful to store them in a list and then combine them all at once.
# The dplyr::bind_rows() function (from the tidyverse) efficiently binds rows together from a list of datasets.

# 1. Start by creating an empty list to hold your datasets.
dataset_list <- list()

# 2. Use a for loop to iterate over a range of indices.
# In this example, we use the indices 15 to 18, but these numbers serve as placeholders.
for (i in 15:18) {
  
  # Inside the loop, you would typically load or generate the dataset for the current iteration.
  # For demonstration, we use an ellipsis (...) to indicate where your dataset assignment goes.
  # You might replace this with code to read a file or generate data.
  dataset_in_loop <- ...  # Replace this with your own code to create/load a dataset
  
  # IMPORTANT: When adding an element to a list, use double square brackets [[ ]] to assign the dataset.
  # This line adds the current dataset to the list at position 'i'.
  dataset_list[[i]] <- dataset_in_loop
}

# 3. After the loop completes, you now have a list of datasets.
# Use dplyr::bind_rows() to combine them into one single dataset.
dataset_appended <- dplyr::bind_rows(dataset_list)
# The function bind_rows() will stack the datasets on top of each other (row-wise).

```