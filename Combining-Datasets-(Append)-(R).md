```
# Install tidyverse package (if not installed already): 
packages.install("tidyverse")

# Load tidyverse
library(tidyverse)

# Example 1: Appending Two Datasets

# Bind  2 rows of two datasets (dataset1 and dataset2) 
# with identical variable names using rbind()
appended_datasets <- rbind(dataset1, dataset2)


# Example 2: Appending Multiple Datasets Using a For Loop
# We can store the datasets in a list and append them all at once

# Create an empty list to the datasets
dataset_list <- list()

# Use a for loop to iterate over a range of indices.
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