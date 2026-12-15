# Assignment 9

## ANOVA (Analysis of Variance)

### Introduction

**Analysis of Variance (ANOVA)** is a statistical method used to test differences between two or more means.

- It compares the variance between groups to the variance within groups to determine if the group means are statistically different.
- It helps identify whether there is a significant difference among multiple group means.

---

## Types of ANOVA

ANOVA is of three types:

### 1. One-Way ANOVA

- It is used to compare the means of three or more groups based on one independent variable.
- It examines the effect of a single factor on the dependent variable.
- **Example:** Comparing students' marks using three different teaching methods.

### 2. Two-Way ANOVA

- It is used to study the effect of two independent variables on one dependent variable.
- It also determines the interaction between two factors.
- **Example:** Comparing students' marks based on teaching method and gender.

### 3. Repeated Measures ANOVA

- It is used when the same subjects are measured multiple times under different conditions or time periods.
- It compares the means of repeated observations.
- **Example:** Comparing students' marks before training, after one month, and after three months.

---

## Formula of ANOVA

The main formula of ANOVA is:

$$
F = \frac{MSB}{MSW}
$$

**Where:**

- F = F-statistic
- MSB = Mean Square Between Groups
- MSW = Mean Square Within Groups

---

## Sum of Squares (SS) and Degrees of Freedom (df)

### 1. Total Sum of Squares (SST)

It measures the total variation of all observations from the grand mean.

**Formula:**

$$
SS_{total} = \sum_{i=1}^{N}(X_i-\bar{X})^2
$$

### 2. Between-Group Sum of Squares (SSB)

It measures the variation between group means and the grand mean.

**Formula:**

$$
SS_{between} = \sum_{j=1}^{k}n_j(\bar{X}_j-\bar{X})^2
$$

### 3. Within-Group Sum of Squares (SSW)

It measures the variation of observations within each group.

**Formula:**

$$
SS_{within}=SS_{total}-SS_{between}
$$

---

## Degrees of Freedom (df)

### 1. Between-Group Degrees of Freedom

$$
df_{between}=k-1
$$

### 2. Within-Group Degrees of Freedom

$$
df_{within}=N-k
$$

### 3. Total Degrees of Freedom

$$
df_{total}=N-1
$$

**Where:**

- N = Total number of observations
- k = Number of groups
- nⱼ = Number of observations in group j
- Xᵢ = Individual observation
- X̄ = Grand mean
- X̄ⱼ = Mean of group j

---

## Summary of ANOVA Formulas

| Description | Formula |
|---|---|
| F-Statistic | F = MSB / MSW |
| Total Sum of Squares | SST = Σ(Xᵢ − X̄)² |
| Between-Group Sum of Squares | SSB = Σnⱼ(X̄ⱼ − X̄)² |
| Within-Group Sum of Squares | SSW = SST − SSB |
| Between-Group df | k − 1 |
| Within-Group df | N − k |
| Total df | N − 1 |

---

**End of Assignment 9**
