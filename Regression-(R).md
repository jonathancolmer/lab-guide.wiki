```
# Load necessary packages
library(tidyverse)  # For data manipulation
library(AER)        # For instrumental variable (IV) regression
library(lmtest)     # For testing and obtaining robust standard errors
library(sandwich)   # For robust covariance matrix estimators

# Assume your dataset, 'dataset', includes the following variables:
# - income: continuous outcome (e.g., annual income)
# - education: years of education (may be endogenous)
# - experience: years of work experience
# - nearcollege: a binary instrument for education (e.g., living near a college)
# - employed: binary variable (1 = employed, 0 = not employed)
# - gender: gender of an individual (for interacting with education)

### 1. Ordinary Least Squares (OLS) Regression with an Interaction Term (education*experience)
ols_model_interaction <- lm(income ~ education * experience, data = dataset)
summary(ols_model_interaction)

# Optionally, obtain robust standard errors for the OLS model
robust_se_ols <- coeftest(ols_model_interaction, vcov = sandwich)
print(robust_se_ols)


### 2. Instrumental Variable (IV) Regression
# The formula before the "|" specifies the equation, while the formula after lists instruments.
iv_model <- ivreg(income ~ education + experience | nearcollege + experience, data = dataset)
summary(iv_model)


### 3. Logistic Regression
logit_model <- glm(employed ~ education + experience, data = dataset, family = binomial)
summary(logit_model)

```