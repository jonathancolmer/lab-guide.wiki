## Why Visualizations Matter
Visualizations are important for every project the lab works on. They often convey the most important information from the project in an easy-to-understand way. Thus, it is important to ensure that your visualizations convey that important information in an easily interpretable way. This guide covers a series of best practices for making good figures and tables.

## Getting Started
`ggplot2` is a great package for making figures in R. Packages like `terra`, `sf`, `knitr`, and `patchwork` are helpful for maps, tables, and combining plots. 


## General Tips
- AI is very helpful for producing figures quickly and cheaply. As long as you know what you want, AI does a good job applying changes and making small edits to plots — for example, "move the legend into the bottom corner" or "add an annotation in 2011 noting the coal shock." If you're not sure what type of figure works best, ask AI to produce a few versions from the same data and pick whichever tells the story most clearly. Understanding the basic principles of `ggplot2` and figure design will help you make manual edits on top of what AI produces.


- Browse the [R Graph Gallery](https://r-graph-gallery.com/) for examples and sample code.

- Some of your figures are exploratory, which means they are for helping identify patterns and share initial trends. These should have titles, and potentially subtitles and source captions so that they are interpretable with little context. However, when it comes time to make figures publishable, they should have no in-plot title or caption because these should be added directly into LaTeX.  

- Add reference lines where needed. Context is essential to understanding patterns and tensions. A reference line marking a specific event or baseline value often helps the reader know what to take away from the figure.

- Define your variables clearly. The most common way a good-looking figure misleads people is an underspecified variable definition. Before you caption anything, be able to understand how the figure was weighted, how the formula was calculated, what the unit of analysis is, and what this is being compared to. Make sure this is all documented so that it stays consistent throughout the project. 


## Working with the Gridded-EIF
The Gridded-EIF is a data set that the lab uses frequently. These practices are especially helpful when visualizing and interpreting it.

### Making Maps
One advantage of the GEIF is its extremely granular data. However, that granularity can add noise when visualizing results. **Morton curve aggregation** helps with this: it creates population-weighted, 1,000-person clusters of nearby grid cells, then aggregates to the cluster level by averaging within each cluster. This reduces noise and makes figures easier to interpret without blurring the underlying results.


<table>
<tr>
<td><img width="400" alt="bottom2_block_map" src="https://github.com/user-attachments/assets/75ad1bdc-a713-4d1d-99c0-6c66cf4aaf82" /></td>
<td><img width="400" alt="bottom2_raw_cell_map" src="https://github.com/user-attachments/assets/f7643484-40d7-4453-b6ef-d48046c6fce1" /></td>
</tr>
<tr>
<td align="center"><em>Morton-Curve aggregated</em></td>
<td align="center"><em>Raw cell-level</em></td>
</tr>
</table>



- Because the GEIF can be aggregated to virtually any level of analysis, always consider what unit of analysis is appropriate for what you're measuring. 

- When a map has multiple nested boundaries (counties inside a region inside a country), draw the least important one thinnest/lightest and the most important one thickest/darkest, layered in that order (background → data → minor boundary → major boundary), so the eye's hierarchy matches the boundary's importance.


**Color palettes:**
(These are some of my preferences, but explore what makes the most sense to you as well)
 
| Goal | Palette |
|---|---|
| Highlight a single extreme (e.g., high or low population density) | `magma` or `plasma` (viridis) |
| Highlight both high and low values | `RdYlBu` (blue = high, yellow = middle, red = low) |
 
- It can help to center the palette on a meaningful value, such as "zero change" or "the U.S. average," for better interpretability. For project-wide categorical variables, choose one color palette and use it consistently throughout the project.

### Common Figures 
The GEIF has a unique set of variables. These are some potential ways to visualize these variables.
 
#### Income Decile Distribution by Subregion

<img width="600" alt="income_decile_dist_subregions_2012v2024" src="https://github.com/user-attachments/assets/5555e164-af8e-490f-bbc3-2f3a0a32c40f" />

*Figure: Distribution of income deciles across Appalachian subregions, comparing 2012 to 2024.*

**Notes:**
- This figure shows one way to represent income decile distributions in the GEIF. I find it helpful to add a line that shows the U.S. baseline (which is always flat), and you can also add a second layer of bars for a direct comparison
- facet_wrap() and `patchwork` are a command in `ggplot2` and a package which allow for the graph to combine many smaller graphs. facet_wrap() is the basic command in `ggplot2` which creates the multiple sections, but `patchwork` allows for you to arrange plots in any way (I use it to center the bottom two graphs here). You can also facet_wrap() by race, age, or other categories.
- Horizontal lines are essential, but vertical lines sometimes add unnecessary noise

#### Income Ratio Time-Series

<img width="600" alt="income_ratio_us_subregions" src="https://github.com/user-attachments/assets/03ef4ebc-5273-4688-98d7-742133b7e43c" />


*Figure: Appalachia Subregion Mean Income Relative to the U.S.*

**Notes:**
- Use the race x income decile mean income AGI table in the GEIF dropbox to add income values to the GEIF. The best practice is to weight by race and income decile combination for each gridcell to calculate the average income. Adding in income values helps make decile measurements more interpretable. 
- The GEIF goes back to 1999, but it is often better to choose 2000 as the starting year for time-series for consistency. 
- Again, vertical lines often add unnecessary noise but the annotation draws the eye to the most important trend.
- It's helpful to base measurements in easily interpretable scales. The income ratio keeps the comparison directly related to the U.S. baseline, which provides additional context to the measurement. 





## Making Tables
The economics standard for tables is the `booktabs` package in LaTeX.
 
- Prefer a **wide/transposed** layout (groups as columns, metrics as rows) over a long one.
- If generating LaTeX output, check your table library's default spacing and escaping behavior. For `knitr::kable()`:
  - Pass `linesep = ""` to remove the default extra spacing every 5 rows.
  - Use plain ASCII punctuation (e.g., `--`) in row names instead of raw LaTeX escape sequences, which get double-escaped.
- Fix significant figures/decimal places once, per column type, and apply it everywhere that type of number appears — dollars to the nearest whole unit, percentages to one decimal, p-values to three, and so on.
- State the reference period and any exclusions in the table itself. Tables should always have captions attached even in the publishing stage. Look at tables in Econ papers to get a sense of what items should be included


