```
# Install and load ggplot2 package if not already done
install.packages("ggplot2")
library(ggplot2)

# Generate example data (replace this section with real data)
set.seed(123)  # for reproducibility
data <- data.frame(
  variable = rnorm(200, mean = 50, sd = 10)
)

# Create a histogram of 'variable' from the 'data' dataset
ggplot(data, aes(x = variable)) +
  geom_histogram(
    binwidth = 5,      # Set the width of each histogram bin to 5 units
    fill = "blue",     # Fill the bars with blue color
    color = "black"    # Outline the bars with black
  ) +
  labs(
    title = "Histogram of Variable",  # Title of the histogram
    x = "Value",                      # Label for the x-axis
    y = "Frequency"                   # Label for the y-axis
  )
```