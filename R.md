# **Getting Started with R** 

R is a free, open-source programming language and environment designed specifically for statistical computing and graphics. It is often used for data cleaning, running regressions, and creating figures. 

## **1\. Setting Up R**

## Installation

Download and install R from the [Comprehensive R Archive Network (CRAN)](https://cran.r-project.org/#:~:text=CRAN%20is%20a%20network%20of,use%20the%20CRAN%20mirror) website. Once R is installed, you must choose an environment to write and run R code:

**RStudio** is the most popular integrated development environment (IDE) for R, but does not have integrated AI features. 

* Download RStudio from the [Posit website](https://posit.co/download/rstudio-desktop/#download).  
* RStudio will automatically detect your R installation, so you can begin using R by opening RStudio without further installation steps. 

You can also write and run R code in **VS Code.**

* Install the R extension in VS Code (version: v2.8.4, developer: REditorSupport)  
* Install the “languageserver” package in R  
  * Open RStudio and run this line of code: `install.packages("languageserver")`)

## Basics

Here are some essential things to know when working with R:

* **Running Code:**  
  * R executes commands one line at a time.   
  * Highlight chunks of code, then click “Run” to execute multiple lines at once.   
* **Syntax Essentials:**  
  * **Case Sensitivity:** R distinguishes between uppercase and lowercase letters.  
  * **Assignment Operator:** Use `<-` (e.g., `x <- 5`) to assign values.  
  * **Comments:** Begin lines with `#` to add notes that the interpreter ignores.  
* **Documentation:**  
  * Use `?function_name` or `help(function_name)` to access built-in documentation.

* **Working Areas (RStudio):**  
  * Write longer pieces of code in the script editor (the box in the top left) so they can be saved.   
  * The console can be used to test individual commands.  
* **Packages:**  
  * A bundled collection of functions, data, and documentation that allows you to add new features and tools to your environment  
  * Install new packages with `install.packages("packageName")` and load them using `library(packageName)`.  
* **Working Directory**  
  * The working directory is the folder where R reads and writes files  
  * Set the working directory at the start of your script.  
  * Use `getwd()` to display the current working directory  
  * Use `setwd("your/path/here")` to change the working directory.  
  * After setting a working directory, when uploading files, you only need to enter the file path beyond what is included in your working directory  
* **Functions:**  
  * Reusable blocks of code that perform specific tasks  
  * Call a function by writing its name followed by parentheses containing any required inputs (parameters)  
  * Many useful functions have been programmed into packages, but you can also write your own  
    * Example: `sum(3, 5)`  
* `Working Direcory`

---

## **2\. Data Wrangling**

Data wrangling is essential in research for cleaning and transforming raw data into analysis-ready formats. The tidyverse provides a suite of integrated packages that simplify these tasks through consistent syntax and design.

As always, when coding, keep your script as easy-to-read as possible, and use comments generously. The [tidyverse style guide](https://style.tidyverse.org/) provides wonderful best-practices for R. 

## Setting a Working Directory

* The working directory is the folder where R reads and writes files  
* Set the working directory at the start of your script.  
* Use `getwd()` to display the current working directory.  
* Use `setwd("your/path/here")` to change the working directory.  
* After setting a working directory, when uploading files, you only need to enter the file path beyond what is included in your working directory

Example Code:

`# Check the current working directory`

`current_dir <- getwd()`

`print(current_dir)  # Displays the current working directory`

`# Set the working directory to the folder that contains your data file`

`setwd("C:/Users/kwv4pt/The Lab Dropbox/Kate Bachman/EPA_pollution_figures/Data/Raw Data")`

`# Now, you can upload the file by specifying only the file name`

`data <- read_csv("naaqs-concentrations-data_co.csv")`

##### `# This is equivalent to the full path:`

`# data <- read_csv("C:/Users/kwv4pt/The Lab Dropbox/Kate Bachman/EPA_pollution_figures/Data/Raw Data/naaqs-concentrations-data_co.csv")`

## Importing Data

CSV Files:

* Use the package `readr` (tidyverse):

  * ##### `read_csv("file.csv")` 

Excel Files:

* Use the `readxl` package:

  * ##### `read_excel("file.xlsx")` 

Stata, SPSS, SAS Files:

* Use the *haven* Package:

  * ##### `read_dta("file.dta")` to import Stata files.

Output:

* These functions return a data frame R’s core table structure.  
* Inspect your data with `head()` or `str()`.

## Data Manipulation 

Use *dplyr*, a core tidyverse package for data manipulation. Key functions of *dyplr* include: 

* filter(): Subset rows based on conditions.  
* select(): Choose specific columns.  
* mutate(): Create or transform columns.  
* arrange(): Sort rows.  
* summarise(): Compute aggregate statistics.

Many simple data tasks can be completed using *dyplr* or standard R code. *Dyplr* has the advantage on many fronts – it is easier to read, work with, and integrated with other functions in the tidyverse package.

Example Workflow:

`library(dplyr)  # Load the dplyr package for data manipulation`

`data <- read_csv("mydata.csv") %>%  # Read data from "mydata.csv" into a data frame`

`filter(year == 2020, country == "USA") %>%  # Keep only rows where 'year' is 2020 and 'country' is "USA"`

`mutate(gdp_pc = GDP / population) %>%  # Create a new column 'gdp_pc' by dividing the 'GDP' by 'population'`

`select(country, year, gdp_pc, unemployment_rate)  # Select only the specified columns for further analysis`

\* Note: The pipe operator %\>% allows you to chain these operations in a clear, left-to-right flow, which saves you from needing to specify the data being modified in every function. 

## Summarizing and Reshaping Data

Grouped Summaries:

* Combine group\_by() with summarise() to calculate statistics by group:

Data Reshaping:

* Use the *tidyr* package (part of the tidyverse) for reshaping tasks:  
  * pivot\_longer(): Converts wide data to long format.  
  * pivot\_wider(): Converts long data to wide format.

Example Workflow:   
`# Load the dplyr package for data manipulation functions`

`library(dplyr)`

`# Assume 'data' is your data frame containing the columns 'year' and 'gdp_pc'`

`summary_data <- data %>%` 

`group_by(year) %>%          # Group the data by the 'year' column`

`summarise(mean_gdp_pc = mean(gdp_pc, na.rm = TRUE))  # Compute the mean of 'gdp_pc' for each group, ignoring missing values (NA)`

`# Print the summary data frame to display the results`

`print(summary_data)`

## Additional Tips

Data Integrity:

* Always keep raw data unchanged and use scripts to transform it, ensuring reproducibility.

Handling Missing Values:

* Most functions offer an *na.rm* parameter to manage missing values  
  * **na.rm \= TRUE:** Instructs functions to ignore or remove any missing values (NAs) during calculations, ensuring that summary statistics (like mean, sum, etc.) are computed only on available data.

  * **na.rm \= FALSE:** Tells functions to include missing values in the calculation. If any NA is present, the result may be NA, reflecting incomplete data in the calculation.

---
