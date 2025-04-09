```
# Install and load ggplot2 package if not already done
install.packages("ggplot2")
library(ggplot2)

# Generate a fake dataset
set.seed(123)  # Set seed for reproducibility
data <- data.frame(
  time = 1:100,                # Create a 'time' variable from 1 to 100
  value = cumsum(rnorm(100))    # Generate a 'value' variable as a cumulative sum of random numbers (random walk)
)

# Create a line graph using ggplot2
ggplot(data, aes(x = time, y = value)) +
  geom_line(color = "blue") +      # Draw a green line connecting the data points
  labs(
    title = "Line Graph",           # Set the plot title
    x = "Time",                   # Label for the x-axis
    y = "Value"                   # Label for the y-axis
  )
```