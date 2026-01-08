# Multiple Linear Regression

## Overview
Multiple Linear Regression (MLR) is a statistical technique used to model the relationship between **one dependent variable** and **two or more independent variables**. It assumes a linear relationship between the predictors and the outcome.

## Mathematical Model
The general form of a multiple linear regression model is:

Y = β₀ + β₁X₁ + β₂X₂ + ... + βₚXₚ + ε

Where:
- Y = Dependent (target) variable  
- X₁, X₂, ..., Xₚ = Independent (predictor) variables  
- β₀ = Intercept  
- β₁, β₂, ..., βₚ = Regression coefficients  
- ε = Error term  

## Interpretation
- Each coefficient (βᵢ) represents the expected change in Y for a one-unit change in Xᵢ, **holding all other variables constant**.
- The intercept (β₀) is the value of Y when all X variables are zero.

## Example
Predicting house prices based on:
- Size of the house (sq ft)
- Number of bedrooms
- Age of the house

Model:
Price = β₀ + β₁(Size) + β₂(Bedrooms) + β₃(Age) + ε

## Assumptions
Multiple Linear Regression relies on the following assumptions:
1. Linearity
2. Independence of observations
3. Homoscedasticity (constant variance of errors)
4. Normal distribution of residuals
5. No multicollinearity among independent variables

## Advantages
- Can handle multiple predictors
- Easy to interpret
- Widely used and well understood
- Works well as a baseline model

## Limitations
- Sensitive to outliers
- Assumes linear relationships
- Performance decreases with high multi
