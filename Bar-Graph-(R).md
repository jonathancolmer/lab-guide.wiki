```
# Install and load ggplot2 package if not already done
install.packages("ggplot2")
library(ggplot2)

# Generate fake dataset
data <- data.frame(
  category = c("A", "B", "C", "D"),  # Categories
  count    = c(10, 15, 7, 20)         # Corresponding counts
)

# Create a bar graph using ggplot2
ggplot(data, aes(x = category, y = count)) +
  geom_bar(stat = "identity", fill = "purple") +  # Draw bars filled with orange color
  labs(
    title = "Bar Graph",  # Add a title
    x = "Category",       # Label for x-axis
    y = "Count"           # Label for y-axis
  )
```