```
# Check the current working directory
current_dir <- getwd()
print(current_dir)  # Displays the current working directory

# Set the working directory to the folder that contains your data file
setwd("C:/Users/kwv4pt/The Lab Dropbox/Kate Bachman/EPA_pollution_figures/Data/Raw Data")

# Now, you can upload the file by specifying only the file name
data <- read_csv("naaqs-concentrations-data_co.csv")
# This is equivalent to the full path:
# data <- read_csv("C:/Users/kwv4pt/The Lab Dropbox/Kate Bachman/EPA_pollution_figures/Data/Raw Data/naaqs-concentrations-data_co.csv")
```