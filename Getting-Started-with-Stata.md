Stata is widely used in economics and social sciences for data cleaning, analysis, and visualization. This guide will get you up and running quickly.

---

## **1\. Setting Up Stata**

### **Installation**

If you don’t have a license to run Stata on your local device, reach out to us and we can help you get set up. We recommend purchasing the 6-month Stata BE license at a student rate ([https://www.stata.com/order/new/edu/profplus/student-pricing/](https://www.stata.com/order/new/edu/profplus/student-pricing/)). It is the most affordable option and should be sufficient for your work. 

When your order for the stata license has been processed you will receive an email with your license and Activation Key documents. 

To install Stata:

* **Download Stata**: download.stata.com  
* **Follow the instructions outlined in the installation guide** to install the edition of Stata designated on your license and activation key: [https://www.stata.com/install-guide](https://www.stata.com/install-guide)  
* **Initialize Stata.** Launch stata, enter the requested information, and import the .postcodes file attached in your order email to automatically import your license information

### **Basics**

#### **Running Code:**

* **Command Window:** Type one command at a time and hit Return.  
* **Do-Files:** Scripts with multiple lines of code. Saves your work and makes it easy to rerun. We recommend doing all of your coding in do-files.

**Running Do-Files:**  
Depending on which mode you prefer you can run a do-file in a few different ways:

* **In the Do-File Editor:** You can run a do-file, by opening (File\> Open) it in the do-file editor within Stata’s GUI and clicking the “Execute (Do)” icon to run.   
* **In Command Window**: You can also execute a stata file in the Command Window. Depending on where your stata file is located you can choose either of the following options:  
  * **If your do-file is in your Working Directory**, execute the following `do my_script.do`   
  * **If not**, enter  `do C:/Users/YourName/Documents/my_script.do`

#### **Syntax Essentials:**

* **Case Sensitivity**: Stata **is** case-sensitive for variable names. All commands are lowercase. 

* **Assignment**: Use `generate` or `replace` to create or modify variables (e.g., `generate x = 5`, creates a new variable x). By default, Stata will assign the variable type based on the entry. 

* **Comments**: Use `*` at the beginning of a line to comment out the entire line; `//` for short comments; `/* ... */` to comment out sections, especially when they stretch over multiple lines.

* **Command Syntax :** Square brackets signify optional additions to an operation.   
  `[prefix] command [varlist] [if] [in] [, options]`

* **Macros:** Macros are character strings that are given a special name. Their primary benefit is making regression, and visualisation commands shorter, particularly if you have a large dataset and only want to focus on certain variables within it. **Example:**  
  `local carvars price weight mpg headroom`  
  Defines a local macro, ‘carvars’ which includes price, weight, miles-per-gallon (mpg), and headroom. 

#### **Help & Documentation:**

* Use `help <command_name>` or `search <command_name>` to access Stata’s built-in help system.

* Example: `help regress`

#### **Working with Files & Directories:**

* The working directory is the default folder where Stata reads/writes files.

* Use `pwd` to display the current directory.

* Use `cd "your/path/here"` to change the working directory.

`Importing Data`

* Use the ‘clear’ option to start fresh by clearing the memory.   
* The following syntax implies that the data file is in the working directory. If it is not, specify the entire file path in place of the file name below

* #### **CSV Files:** `import delimited "file.csv", clear`

* #### **Excel Files:** `import excel "file.xlsx", firstrow clear`

* #### **Stata Files:** `use "file.dta", clear`  

---

## **2\. Data Wrangling (Cleaning & Transforming)**

### **Data Inspection**

Use `browse` or `list` to view raw data and `describe` to inspect structure and variable types.

### **Data Manipulation**

* `keep` / `drop`: Retain or remove variables or observations. 

* `gen` / `replace`: Create or modify variables.

* `sort`: Sort rows by specified variable(s).

* `collapse`: Create summary datasets.

#### **Example Workflow:**

`sysuse auto, clear                      //loads auto.dta data set into memory`  
`keep if foreign == 0 & turn >= 40       // Keep domestic cars (foreign == 0) and turn radius above 40`  
`gen price_per_weight = price / weight   // Create a new variable`  
`keep make price mpg price_per_weight    // Keep only specific variables`  
`replace mpg = mpg + 2                    // Assume all cars improved their mileage by 2 mpg (modifies a variable)`  
`sort price_per_weight                    // Sort cars by price per pound (lightest per dollar first)`  
`collapse (mean) price mpg price_per_weight, by(make)    // Collapse the data to one row per make, taking means`

### **Summarizing Data**

Use `summarize` to view basic descriptive stats (note: if no option is given summarize will provide summary statistics for all the variables in the dataset):

`summarize [var_name] [var_list(if defined)]`

Grouped summaries can be done using `bysort`:

`bysort [var_1]: summarize`   
This provides summary statistics for all other variables in the dataset grouped by each value in var\_1. 

#### **Example Workflow:**

`sysuse auto, clear             //load your example dataset`  
`summarize                      //summarize the dataset`  
`summarize price weight         //summarize selected variables`  
`local carvars price weight mpg headroom`  
``summarize `carvars'           //define a local macro and summarize``  
`bysort foreign: summarize price mpg  //grouped summary, by origin`

### **Additional Tips**

Stata treats missing values as extremely large numbers, so use logic carefully. Filter out missing values like this:  
`drop if <var_name> == .`

### **Example Code**

* Loops (foreach, forvalues):  
  * foreach: The command "foreach" applies to numeric or character arguments.

`*Create dummy variables for price thresholds (5000, 6000, 7000, 8000)`

`forvalues p = 5000(1000)8000 {`

    ``gen price_above_`p' = price > `p'``

`}`

* forvalues: The command "forvalues" applies to numeric arguments only.

`local vars price weight mpg    // Step 1: Define a local macro`

`foreach v of local vars {      // Step 2: Start looping over the list`

    ``quietly summarize `v'      // Step 3: Quietly compute mean and sd of the current variable``

    ``gen z_`v' = (`v' - r(mean)) / r(sd)   // Step 4: Generate a standardized version (z-score)``

`}`

* Merge (combines datasets with various features for the same index):

`* Step 1: Load the first dataset and save it`  
`sysuse auto, clear`  
`keep make price mpg`  
`save auto_part1.dta, replace`

`* Step 2: Load the second dataset and save it`  
`sysuse auto, clear`  
`keep make weight length`  
`save auto_part2.dta, replace`

`* Step 3: Merge the datasets using 'make' as the key`  
`use auto_part1.dta, clear`  
`merge 1:1 make using auto_part2.dta`

`* Result: _merge variable tells you the source of each observation`

* Append (combines similar datasets from different sources):

`* Step 1: Load the first dataset and save it`  
`sysuse auto, clear`  
`keep make price mpg`  
`save auto_part1.dta, replace`

`* Step 2: Load the second dataset and save it`  
`sysuse auto, clear`  
`keep make weight length`  
`save auto_part2.dta, replace`

`* Step 3: Merge the datasets using 'make' as the key`  
`use auto_part1.dta, clear`  
`merge 1:1 make using auto_part2.dta`

`* Result: _merge variable tells you the source of each observation`  

---

## **3\. Visualization**

### **Example Code**

* [Histogram](https://github.com/jonathancolmer/lab-guide/blob/main/example-code/stata-example-code/histogram_.do)
* [Scatterplot](https://github.com/jonathancolmer/lab-guide/blob/main/example-code/stata-example-code/scatter_plot_.do)
* [Line Graph](https://github.com/jonathancolmer/lab-guide/blob/main/example-code/stata-example-code/line_graph_.do)
* [Bar Graph](https://github.com/jonathancolmer/lab-guide/blob/main/example-code/stata-example-code/bar_graph_.do)

---

## **4\. Regression**

Stata excels at regression and other statistical modeling tasks. Use the `regress` command for ordinary least squares (OLS) regression.

An example use case for regression can be found below.

 `*Load example dataset`

`sysuse auto, clear                      // Load auto.dta`

`local carvars weight mpg headroom        // Variables we want to control for`

``regress price trunk `carvars'``

---

## **5\. Additional Tips**

For additional help with Stata, the resources below can be useful:

* [Stata cheatsheets](https://www.stata.com/flyers/stata-cheat-sheets/)  
* [Documentation](https://www.stata.com/manuals/u.pdf)

