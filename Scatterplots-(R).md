```
# Install and load ggplot2 package if not already done
install.packages("ggplot2")
library(ggplot2)

# Generate example data (replace this section with real data)
set.seed(123)  # for reproducibility
data <- data.frame(
  variable1 = rnorm(100),
  variable2 = 2 * rnorm(100) + 1  # generate a relationship with some noise
)

# Create scatterplot with a line of best fit and a 99% confidence interval
ggplot(data, aes(x = variable1, y = variable2)) +
  geom_point(color = "red") +   # Scatterplot points in red
  geom_smooth(method = "lm",    # Linear model
              se = TRUE,        # Display confidence interval
              level = 0.95,     # Set to 95% confidence interval
              color = "blue") + # Best fit line colored blue
  labs(title = "Scatterplot with Line of Best Fit and 99% Confidence Interval",
       x = "Variable 1", 
       y = "Variable 2")
```