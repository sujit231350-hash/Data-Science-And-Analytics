
# Normalization and Its Types

## 1. Normalization

Normalization is a data preprocessing technique used in Data Science and Machine Learning to scale numerical data into a common range, usually between 0 and 1.

It helps reduce differences in the scale of features and improves the performance of machine learning algorithms.

**Example:** If age ranges from 18–60 and salary ranges from 10,000–100,000, normalization brings both values into a similar range.

## 2. Types of Normalization

### 1. Min-Max Normalization
- It scales data into a fixed range, usually between 0 and 1.
- It preserves the relationship between the original values.

**Formula:**

`X' = (X - X_min) / (X_max - X_min)`

### 2. Z-Score Normalization (Standardization)
- It transforms data so that its mean becomes 0 and standard deviation becomes 1.
- It is useful when data follows a normal distribution.

**Formula:**

`Z = (X - μ) / σ`

### 3. Decimal Scaling Normalization
- It normalizes data by moving the decimal point of values.
- It brings values into a smaller range.

**Formula:**

`X' = X / 10^j`

Where `j` is the smallest integer that makes the maximum absolute value less than 1.

### 4. Robust Normalization
- It uses the median and interquartile range (IQR) to scale data.
- It is useful when the dataset contains outliers.

**Formula:**

`X' = (X - Median) / IQR`
