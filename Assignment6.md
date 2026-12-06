## QN1. Short Note on PDF (Probability Density Function)

**PDF (Probability Density Function)** is a mathematical function used to describe the probability distribution of a continuous random variable. It shows how probability is distributed over different values of a random variable.

### Characteristics of PDF

1. PDF is used for continuous random variables.
2. The value of PDF is always non-negative, i.e., `f(x) ≥ 0`.
3. The total area under the PDF curve is equal to 1.
4. Probability is calculated over an interval, not at a single point.
5. The area under the curve between two points represents the probability of that interval.

### Formula

For a continuous random variable X:

$$
P(a \leq X \leq b) = \int_a^b f(x)\,dx
$$

Where:
- `f(x)` = Probability Density Function
- `a` = Lower limit
- `b` = Upper limit

### Example

The **Normal Distribution** is a common example of a probability density function. It is used to represent data such as human height, examination marks, and measurement errors.

### Conclusion

PDF is an important concept in probability and statistics used in Data Science and Analytics to understand continuous probability distributions and calculate probabilities over a given range.
