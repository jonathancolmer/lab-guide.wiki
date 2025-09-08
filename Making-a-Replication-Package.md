First and foremost, when starting a project, please refer to the [Reproducible Research Guide](https://github.com/jonathancolmer/lab-guide/wiki/Reproducible-Research). This will make your life infinitely easier!

# What is a replication package?

When submitting your manuscript to a journal (think: AEA, JPE, etc.), the journal will require that you submit all of the code and data (barring data access restrictions) needed to reproduce **all** of the figures, tables, and in-text numbers you used in your paper. Some journals will run this material to verify that your manuscript's figures/tables are actually produced by your deposit. To ensure reproducibility, you will need to submit a replication package! 

## What should my replication package look like?

This ideally contains the following: a main README highlighting a variety of components of your data and code, a main.do/.R/.py that runs all of the code, your (sometimes many) scripts called in your main script, and both the raw and processed code you used! Essentially, the replication package should cover everything from processing your raw data to creating your figures.

Example replication package structure:

<img width="1053" height="281" alt="Screenshot 2025-09-05 130248" src="https://github.com/user-attachments/assets/73993a36-d657-4e6b-8b74-9cbf9d6d0663" />

In some cases, to make things more clear, subfolders can also be created for the code and/or data.

Example code folder:

<img width="1029" height="526" alt="Screenshot 2025-09-05 131423" src="https://github.com/user-attachments/assets/c255d7fb-ab64-4165-98ed-0858a2c0256b" />

## What should my main script look like?

In order to run all code by just adjusting one script, you will need to have a setup file that creates the global directories and downloads the packages. The main file should first call the setup file and then call the other scripts for data processing, main figure and table creation, and appendix figure and table creation (if necessary).

Example main script: 


<img width="604" height="311" alt="Screenshot 2025-09-05 132829" src="https://github.com/user-attachments/assets/98dcffe0-7d8d-4800-bc63-484d48e3d914" />

The subfolders can be broken up into further subscripts by figure number/table number or contain them all in subscripts like the ones above. 

## How do I make a main README?

The README should contain the following:
* Data Availability and Provenance Statements
  * Statement about Rights - Part 1: Right to use the data
  * Statement about Rights - Part 2: Right to publish the data
*  License for Data (optional, but recommended)
*  Details on each Data Source
*  Dataset list
*  Computational requirements
   * Software Requirements
   * Controlled Randomness (as necessary)
   * Memory, Runtime, and Storage Requirements
*  Description of programs/code
*  License for Code (Optional, but recommended)
*  Instructions to Replicators
*  Details (as necessary)
*  List of tables and programs
*  References (Optional, but recommended)

We recommend you use a .md file in VSCode to create this file. That way, you can export pdfs quickly! To export a pdf of a .md file, download a .md to pdf extension in VSCode. When ready to compile, do Ctrl+Shift+P and select Markdown PDF: Export pdf.

### Common things authors forget to include in the README
* **Where** each data set is taken from and **if** a replicator would be able to access it themselves. These are often called statements on _source location_ and _access modality_
* Software packages (what version they are and when they were updated)

## General Recommendations
If you are given an unorganized project that needs organizing, start with the figure/table creation scripts. If those run, make notes of what datasets those scripts use, and work backwards accordingly! Ideally, the workflow will be as follows:
1. Replicate main figures and tables; note datasets used in figure/table creation. Organize the main figures and tables to either be numbered and clearly labeled in one larger script or break it into smaller, numbered scripts. Compile these scripts into one folder. Compile all of the figure and table output into a separate folder labeled "output" or "results."
2. If datasets are processed data (which they probably are!), find scripts that create the pertinent processed data from the raw data; make note of the raw datasets used. Create raw and processed data folders and put all necessary scripts in the folders.
3. From these scripts, compile the code that takes all of the raw data and creates all of the processed data; put all of these scripts into one folder, ideally a subdirectory in the code folder.
4. If there is an appendix, do steps 1-3 for the appendix figures and tables.
5. If there are in-text numbers, find them in the project code and separate them into a separate file 

Sounds easy enough, but there are often missing datasets or miscellaneous files in the original project folder, or the project output may be very large. Take your time!

## Working with deprecated packages

In replication cases, you will likely come into contact with packages that, for whatever reason, are no longer supported by the software you are using. To download these deprecated packages, you will have to do the following:
1. Install the software version that was compatible with the package in question. You may have to actually manually download this version of R/Stata/Python, but you may also be able to circumnavigate this by setting up a virtual environment with an older version of the software (this is especially useful and quite easy in R and Python). 
2. Find the deprecated package on the internet. An example of an archive with deprecated packages is: [Rgdal Archive](https://cran.r-project.org/src/contrib/Archive/rgdal/). If you are using someone else's materials, chances are you already have a saved version of an old package in your project's Dropbox. Alternatively, you could search for a specific package online and there may be a Github attached to it; download the package from Github.
3. Install this package into your working environment. Make sure you are doing this in a version of the software that is compatible with the package!