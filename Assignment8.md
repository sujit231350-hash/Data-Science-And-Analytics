# Assignment 8
## Numerical – Hypothesis Testing

---

## Problem 1: One-Sample t-Test

### Question
Given sample data `[3.2, 3.5, 3.7, 3.9, 4.0]` and population mean μ₀ = 3.0, calculate the t-statistic and two-tailed p-value. Assume significance level α = 0.05.

### Given:
- Population Mean (μ₀) = 3.0
- Significance Level (α) = 0.05
- Sample Size (n) = 5
- Sample Data = [3.2, 3.5, 3.7, 3.9, 4.0]

### Step 1: Calculate Sample Mean (x̄)

Formula:

$$
\bar{x} = \frac{\sum x}{n}
$$

$$
\bar{x} = \frac{3.2+3.5+3.7+3.9+4.0}{5}
$$

$$
\boxed{\bar{x}=3.66}
$$

### Step 2: Calculate Sample Standard Deviation (s)

Formula:

$$
s = \sqrt{\frac{\sum(x_i-\bar{x})^2}{n-1}}
$$

$$
s = \sqrt{\frac{(3.2-3.66)^2+(3.5-3.66)^2+(3.7-3.66)^2+(3.9-3.66)^2+(4.0-3.66)^2}{4}}
$$

$$
s = \sqrt{\frac{0.412}{4}}
$$

$$
\boxed{s=0.3209}
$$

### Step 3: Calculate t-Statistic

Formula:

$$
t = \frac{\bar{x}-\mu_0}{s/\sqrt{n}}
$$

$$
t = \frac{3.66-3.0}{0.3209/\sqrt{5}}
$$

$$
t = \frac{0.66}{0.1435}
$$

$$
\boxed{t \approx 4.599}
$$

### Step 4: Calculate Degrees of Freedom

$$
df=n-1=5-1
$$

$$
\boxed{df=4}
$$

### Step 5: Calculate Two-Tailed P-Value

$$
p\text{-value}=2\times P(T>4.599)
$$

$$
\boxed{p\text{-value}\approx 0.010}
$$

### Interpretation

Since p < 0.05, we reject H₀ at α = 0.05.

---

## Problem 2: Two-Sample t-Test

### Question
Given Sample 1 `[10, 12, 14, 15, 16]` and Sample 2 `[11, 12, 13, 14, 15]`, calculate the t-statistic and two-tailed p-value assuming equal variances (α = 0.05).

### Given:

- Sample 1 = [10, 12, 14, 15, 16]
- Sample 2 = [11, 12, 13, 14, 15]
- Significance Level (α) = 0.05
- n₁ = 5
- n₂ = 5

### Step 1: Calculate Sample Means

For Sample 1:

$$
\bar{x}_1 = \frac{10+12+14+15+16}{5}
$$

$$
\boxed{\bar{x}_1=13.4}
$$

For Sample 2:

$$
\bar{x}_2 = \frac{11+12+13+14+15}{5}
$$

$$
\boxed{\bar{x}_2=13}
$$

### Step 2: Calculate Sample Variances

For Sample 1:

$$
s_1^2 = \frac{\sum(x_i-\bar{x}_1)^2}{n_1-1}
$$

$$
s_1^2 = \frac{(10-13.4)^2+(12-13.4)^2+(14-13.4)^2+(15-13.4)^2+(16-13.4)^2}{4}
$$

$$
\boxed{s_1^2=5.8}
$$

For Sample 2:

$$
s_2^2 = \frac{\sum(x_i-\bar{x}_2)^2}{n_2-1}
$$

$$
s_2^2 = \frac{(11-13)^2+(12-13)^2+(13-13)^2+(14-13)^2+(15-13)^2}{4}
$$

$$
\boxed{s_2^2=2.5}
$$

### Step 3: Calculate Pooled Variance

Formula:

$$
s_p^2 = \frac{(n_1-1)s_1^2+(n_2-1)s_2^2}{n_1+n_2-2}
$$

$$
s_p^2 = \frac{4(5.8)+4(2.5)}{8}
$$

$$
s_p^2 = \frac{23.2+10}{8}
$$

$$
\boxed{s_p^2=4.15}
$$

### Step 4: Calculate t-Statistic

Formula:

$$
t = \frac{\bar{x}_1-\bar{x}_2}{\sqrt{s_p^2(\frac{1}{n_1}+\frac{1}{n_2})}}
$$

$$
t = \frac{13.4-13.0}{\sqrt{4.15(\frac{1}{5}+\frac{1}{5})}}
$$

$$
t = \frac{0.4}{\sqrt{1.66}}
$$

$$
\boxed{t\approx 0.3105}
$$

### Step 5: Calculate Degrees of Freedom

$$
df=n_1+n_2-2
$$

$$
df=5+5-2
$$

$$
\boxed{df=8}
$$

### Step 6: Calculate Two-Tailed P-Value

$$
p\text{-value}=2\times P(T>0.3105)
$$

$$
\boxed{p\text{-value}\approx 0.764}
$$

### Interpretation

Since p > 0.05, we fail to reject H₀ at α = 0.05.

---

## Problem 3: Z-Test for Proportions

### Question
A coin flipped 100 times shows 58 heads. Test fairness (H₀: p = 0.5). Calculate z-statistic and two-tailed p-value (α = 0.05).

### Given:

- Total Number of Coin Flips (n) = 100
- Number of Heads (x) = 58
- Hypothesized Proportion (p₀) = 0.5
- Significance Level (α) = 0.05

### Hypotheses:

- Null Hypothesis (H₀): p = 0.5 (The coin is fair).
- Alternative Hypothesis (H₁): p ≠ 0.5 (The coin is not fair).

### Step 1: Calculate Sample Proportion

Formula:

$$
\hat{p}=\frac{x}{n}
$$

$$
\hat{p}=\frac{58}{100}
$$

$$
\boxed{\hat{p}=0.58}
$$

### Step 2: Calculate Z-Statistic

Formula:

$$
z=\frac{\hat{p}-p_0}{\sqrt{\frac{p_0(1-p_0)}{n}}}
$$

$$
z=\frac{0.58-0.5}{\sqrt{\frac{0.5(1-0.5)}{100}}}
$$

$$
z=\frac{0.08}{0.05}
$$

$$
\boxed{z=1.6}
$$

### Step 3: Calculate Two-Tailed P-Value

$$
p\text{-value}=2\times P(Z>1.6)
$$

$$
p\text{-value}=2\times 0.0548
$$

$$
\boxed{p\text{-value}=0.1096}
$$

### Interpretation

Since p > 0.05, we fail to reject H₀ at α = 0.05.

There is insufficient statistical evidence to conclude that the coin is unfair.

---

## Problem 4: One-Sample t-Test

### Question
Given n = 25, x̄ = 8, s = 5, and μ₀ = 10, calculate the t-statistic.

### Given:

- Sample Size (n) = 25
- Sample Mean (x̄) = 8
- Sample Standard Deviation (s) = 5
- Population Mean (μ₀) = 10

### Solution

Formula:

$$
t=\frac{\bar{x}-\mu_0}{s/\sqrt{n}}
$$

Substitute the values:

$$
t=\frac{8-10}{5/\sqrt{25}}
$$

$$
t=\frac{-2}{5/5}
$$

$$
t=\frac{-2}{1}
$$

$$
\boxed{t=-2}
$$

### Final Answer

**t-Statistic = -2**

---

## Problem 5: Two-Sample t-Test

### Question
Given Sample 1 (n₁ = 10, x̄₁ = 50, s₁ = 5) and Sample 2 (n₂ = 12, x̄₂ = 55, s₂ = 6), calculate the t-statistic assuming equal variances.

### Given:

**Sample 1:**
- n₁ = 10
- x̄₁ = 50
- s₁ = 5

**Sample 2:**
- n₂ = 12
- x̄₂ = 55
- s₂ = 6

### Step 1: Calculate Pooled Variance

Formula:

$$
s_p^2=\frac{(n_1-1)s_1^2+(n_2-1)s_2^2}{n_1+n_2-2}
$$

Substitute the values:

$$
s_p^2=\frac{9(25)+11(36)}{10+12-2}
$$

$$
s_p^2=\frac{225+396}{20}
$$

$$
s_p^2=\frac{621}{20}
$$

$$
\boxed{s_p^2=31.05}
$$

### Step 2: Calculate t-Statistic

Formula:

$$
t=\frac{\bar{x}_1-\bar{x}_2}{\sqrt{s_p^2(\frac{1}{n_1}+\frac{1}{n_2})}}
$$

Substitute the values:

$$
t=\frac{50-55}{\sqrt{31.05(\frac{1}{10}+\frac{1}{12})}}
$$

$$
t=\frac{-5}{\sqrt{31.05(0.1833)}}
$$

$$
t=\frac{-5}{\sqrt{5.6925}}
$$

$$
\boxed{t\approx -2.096}
$$

### Final Answer

**t-Statistic = -2.096**

---

## Problem 6: Goodness-of-Fit Test

### Question
A die rolled 60 times shows frequencies [10, 8, 12, 15, 7, 8]. Test fairness (expected Ei = 10 for all faces). Calculate χ² statistic.

### Given:

- Observed Frequencies (Oᵢ) = [10, 8, 12, 15, 7, 8]
- Expected Frequencies (Eᵢ) = 10 for all faces
- Total Rolls (N) = 60

### Step 1: Apply Chi-Square Formula

Formula:

$$
\chi^2=\sum_{i=1}^{6}\frac{(O_i-E_i)^2}{E_i}
$$

Substitute the values:

$$
\chi^2=\frac{(10-10)^2}{10}+\frac{(8-10)^2}{10}
$$

$$
+\frac{(12-10)^2}{10}+\frac{(15-10)^2}{10}
$$

$$
+\frac{(7-10)^2}{10}+\frac{(8-10)^2}{10}
$$

$$
\chi^2=0+0.4+0.4+2.5+0.9+0.4
$$

$$
\boxed{\chi^2=4.6}
$$

### Final Answer

**Chi-Square Statistic (χ²) = 4.6**

---

## Problem 7: Test of Independence

### Question
Calculate χ² statistic for the contingency table below (n = 100).

### Given:

| | Yes | No | Total |
|---|---:|---:|---:|
| A | 20 | 30 | 50 |
| B | 25 | 25 | 50 |
| **Total** | **45** | **55** | **100** |

- Total Observations (n) = 100

### Step 1: Calculate Expected Frequency

Formula:

$$
E=\frac{\text{Row Total}\times\text{Column Total}}{\text{Grand Total}}
$$

For A, Yes:

$$
E_{A,Yes}=\frac{50\times45}{100}=22.5
$$

For A, No:

$$
E_{A,No}=\frac{50\times55}{100}=27.5
$$

For B, Yes:

$$
E_{B,Yes}=\frac{50\times45}{100}=22.5
$$

For B, No:

$$
E_{B,No}=\frac{50\times55}{100}=27.5
$$

### Step 2: Calculate Chi-Square Statistic

Formula:

$$
\chi^2=\sum\frac{(O-E)^2}{E}
$$

Substitute the values:

$$
\chi^2=\frac{(20-22.5)^2}{22.5}
+\frac{(30-27.5)^2}{27.5}
$$

$$
+\frac{(25-22.5)^2}{22.5}
+\frac{(25-27.5)^2}{27.5}
$$

$$
\chi^2=\frac{6.25}{22.5}
+\frac{6.25}{27.5}
+\frac{6.25}{22.5}
+\frac{6.25}{27.5}
$$

$$
\boxed{\chi^2\approx 1.0101}
$$

### Final Answer

**Chi-Square Statistic (χ²) ≈ 1.0101**

---

# Summary of Final Answers

| Problem | Statistical Test | Final Result |
|---|---|---|
| Problem 1 | One-Sample t-Test | t = 4.599, p ≈ 0.010 |
| Problem 2 | Two-Sample t-Test | t = 0.3105, p ≈ 0.764 |
| Problem 3 | Z-Test for Proportions | z = 1.6, p = 0.1096 |
| Problem 4 | One-Sample t-Test | t = -2 |
| Problem 5 | Two-Sample t-Test | t ≈ -2.096 |
| Problem 6 | Goodness-of-Fit Test | χ² = 4.6 |
| Problem 7 | Test of Independence | χ² ≈ 1.0101 |

---

**End of Assignment 8**
