# Assignment 10

## Qn.1) Simple Linear Regression

### Introduction

**Simple Linear Regression** is a statistical method used to study the relationship between two variables: one independent variable (X) and one dependent variable (Y).

### General Equation of Simple Linear Regression

$$
Y = a + bX
$$

**Where:**

- Y = Predicted value of dependent variable.
- X = Independent variable.
- a = Intercept (value of Y when X = 0).
- b = Slope or regression coefficient.

### Example

Predicting a student's exam marks based on the number of hours they study.

- **Independent Variable (X):** Study hours.
- **Dependent Variable (Y):** Exam marks.

---

## Qn.2) Multivariate Linear Regression Example

### Question

We want to predict a student's final exam score (Y) based on:

- Hours studied (X₁)
- Number of practice exams taken (X₂)

### Given Data

| Student | Hours (X₁) | Practice Exams (X₂) | Final Score (Y) |
|---|---:|---:|---:|
| 1 | 2 | 1 | 60 |
| 2 | 3 | 2 | 75 |
| 3 | 4 | 2 | 85 |
| 4 | 5 | 3 | 95 |
| 5 | 6 | 4 | 100 |

### Solution

### Step 1: Matrix Setup

The regression model is:

$$
Y = \beta_0+\beta_1X_1+\beta_2X_2
$$

Matrix X:

$$
X=
\begin{bmatrix}
1&2&1\\
1&3&2\\
1&4&2\\
1&5&3\\
1&6&4
\end{bmatrix}
$$

Matrix Y:

$$
Y=
\begin{bmatrix}
60\\
75\\
85\\
95\\
100
\end{bmatrix}
$$

### Step 2: Compute XᵀX

$$
X^TX=
\begin{bmatrix}
5&20&12\\
20&90&55\\
12&55&34
\end{bmatrix}
$$

### Step 3: Compute XᵀY

$$
X^TY=
\begin{bmatrix}
415\\
1760\\
1065
\end{bmatrix}
$$

### Step 4: Calculate Regression Coefficients

Using the formula:

$$
\hat{\beta}=(X^TX)^{-1}X^TY
$$

The inverse matrix is:

$$
(X^TX)^{-1}=
\begin{bmatrix}
2.3333&-1.3333&1.3333\\
-1.3333&1.7333&-2.3333\\
1.3333&-2.3333&3.3333
\end{bmatrix}
$$

Multiplying the matrices:

$$
\hat{\beta}=
\begin{bmatrix}
41.67\\
12.33\\
-3.33
\end{bmatrix}
$$

Therefore:

- β₀ = 41.67
- β₁ = 12.33
- β₂ = -3.33

### Final Regression Equation

$$
\boxed{\hat{Y}=41.67+12.33X_1-3.33X_2}
$$

### Step 5: Model Evaluation

#### 1. Calculate Mean of Y

Formula:

$$
\bar{Y}=\frac{\sum Y}{n}
$$

$$
\bar{Y}=\frac{60+75+85+95+100}{5}
$$

$$
\boxed{\bar{Y}=83}
$$

#### 2. Total Sum of Squares (SST)

Formula:

$$
SST=\sum(Y_i-\bar{Y})^2
$$

$$
SST=(60-83)^2+(75-83)^2
$$

$$
+(85-83)^2+(95-83)^2+(100-83)^2
$$

$$
\boxed{SST=1030}
$$

#### 3. Residual Sum of Squares (SSE)

Formula:

$$
SSE=\sum(Y_i-\hat{Y}_i)^2
$$

$$
SSE=(-3)^2+(3)^2+(0.67)^2
$$

$$
+(1.67)^2+(-2.33)^2
$$

$$
\boxed{SSE\approx26.67}
$$

#### 4. Regression Sum of Squares (SSR)

Formula:

$$
SSR=SST-SSE
$$

$$
SSR=1030-26.67
$$

$$
\boxed{SSR\approx1003.33}
$$

### Step 6: Calculate R² and Adjusted R²

#### 1. R-Squared (R²)

Formula:

$$
R^2=1-\frac{SSE}{SST}
$$

$$
R^2=1-\frac{26.67}{1030}
$$

$$
\boxed{R^2\approx0.9741}
$$

**R² = 97.41%**

#### 2. Adjusted R-Squared

Formula:

$$
R^2_{adj}=1-\left(\frac{n-1}{n-p-1}\right)(1-R^2)
$$

Where:

- n = Number of observations.
- p = Number of independent variables.
- R² = Coefficient of determination.

Substitute the values:

$$
R^2_{adj}=1-\left(\frac{5-1}{5-2-1}\right)(1-0.9741)
$$

$$
R^2_{adj}=1-\left(\frac{4}{2}\right)(0.0259)
$$

$$
\boxed{R^2_{adj}\approx0.9482}
$$

**Adjusted R² = 94.82%**

### Step 7: Predictions and Residuals

Using the regression equation:

$$
\hat{Y}=41.67+12.33X_1-3.33X_2
$$

| Student | Actual Y | Predicted Ŷ | Residual (Y − Ŷ) |
|---|---:|---:|---:|
| 1 | 60 | 63.00 | -3.00 |
| 2 | 75 | 72.00 | 3.00 |
| 3 | 85 | 84.33 | 0.67 |
| 4 | 95 | 93.33 | 1.67 |
| 5 | 100 | 102.33 | -2.33 |

---

## Summary of Final Answers

| Parameter | Result |
|---|---:|
| Intercept (β₀) | 41.67 |
| Coefficient (β₁) | 12.33 |
| Coefficient (β₂) | -3.33 |
| Regression Equation | Ŷ = 41.67 + 12.33X₁ - 3.33X₂ |
| Mean of Y | 83 |
| SST | 1030 |
| SSE | 26.67 |
| SSR | 1003.33 |
| R-Squared (R²) | 0.9741 (97.41%) |
| Adjusted R-Squared | 0.9482 (94.82%) |

---

**End of Assignment 10**
