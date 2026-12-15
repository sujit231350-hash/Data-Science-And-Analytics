# Problem 1: One-Sample t-Test

### Question
Given sample data `[3.2, 3.5, 3.7, 3.9, 4.0]` and population mean μ₀ = 3.0, calculate the t-statistic and two-tailed p-value. Assume significance level α = 0.05.

### 1. Given Data

- Sample Data = [3.2, 3.5, 3.7, 3.9, 4.0]
- Population Mean (μ₀) = 3.0
- Significance Level (α) = 0.05
- Sample Size (n) = 5

### 2. Calculate Sample Mean

Formula:

x̄ = Σx / n

x̄ = (3.2 + 3.5 + 3.7 + 3.9 + 4.0) / 5

x̄ = 18.3 / 5

**Sample Mean = 3.66**

### 3. Calculate Sample Standard Deviation

Formula:

s = √[Σ(xᵢ - x̄)² / (n - 1)]

| X | X - Mean | (X - Mean)² |
|---|---:|---:|
| 3.2 | -0.46 | 0.2116 |
| 3.5 | -0.16 | 0.0256 |
| 3.7 | 0.04 | 0.0016 |
| 3.9 | 0.24 | 0.0576 |
| 4.0 | 0.34 | 0.1156 |
| **Total** | | **0.4120** |

s = √(0.412 / 4)

s = √0.103

**Standard Deviation = 0.3209**

### 4. Calculate t-Statistic

Formula:

t = (x̄ - μ₀) / (s / √n)

Substitute the values:

t = (3.66 - 3.0) / (0.3209 / √5)

t = 0.66 / 0.1435

**t-Statistic = 4.5984**

### 5. Calculate Two-Tailed p-Value

Degrees of Freedom:

df = n - 1

df = 5 - 1 = 4

Using the t-distribution:

**p-value = 0.0100**

### 6. Hypothesis Testing

**Null Hypothesis (H₀):**

μ = 3.0

**Alternative Hypothesis (H₁):**

μ ≠ 3.0

Decision Rule:

- If p-value < α, reject H₀.
- If p-value ≥ α, fail to reject H₀.

Here:

0.0100 < 0.05

Therefore, we reject the null hypothesis (H₀).

### 7. Final Conclusion

The calculated t-statistic is **4.5984**, and the two-tailed p-value is **0.0100**.

Since the p-value is less than the significance level (0.05), we reject the null hypothesis.

There is statistically significant evidence that the population mean is different from 3.0.

### Final Answer

| Parameter | Result |
|---|---:|
| Sample Mean | 3.66 |
| Standard Deviation | 0.3209 |
| Degrees of Freedom | 4 |
| t-Statistic | 4.5984 |
| Two-Tailed p-Value | 0.0100 |
| Significance Level | 0.05 |
| Decision | Reject H₀ |
