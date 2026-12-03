# Statistics Advanced - 1 Assignment (DA-AG-006)

Solutions to the **Statistics Advanced - 1** assignment (Assignment Code: DA-AG-006) from PW Skills. The assignment covers random variables, discrete and continuous distributions, the binomial and standard normal distributions, the Central Limit Theorem, confidence intervals and expected value. The two practical questions are solved in Python.

## Files in this repository

| File | What it contains |
|------|------------------|
| `DA-AG-006_Statistics_Advanced_1_Assignment.pdf` | Final submission: all 10 questions with answers, Python code, output and graph |
| `DA-AG-006_practical_code.ipynb` | Jupyter / Google Colab notebook with the code for the practical questions (Q9 and Q10) |

## Questions covered

| No. | Topic | Type |
|-----|-------|------|
| 1 | What is a random variable | Theory |
| 2 | Types of random variables (discrete and continuous) | Theory |
| 3 | Discrete vs continuous distributions | Theory |
| 4 | Binomial distribution and its uses | Theory |
| 5 | Standard normal distribution and why it is important | Theory |
| 6 | Central Limit Theorem (CLT) and why it is critical | Theory |
| 7 | Significance of confidence intervals | Theory |
| 8 | Expected value of a probability distribution | Theory |
| 9 | 1000 random numbers from a normal distribution (mean = 50, SD = 5): mean, standard deviation and histogram | Practical |
| 10 | Retail daily sales: mean and 95% confidence interval using the CLT | Practical |

## Key results

| Question | Result |
|----------|--------|
| Q9 | Mean = 50.097, Standard deviation = 4.894 (seed = 42), very close to the theoretical 50 and 5 |
| Q10 | n = 20, Mean sales = 248.25, Sample SD = 17.27, Standard error = 3.86 |
| Q10 | 95% CI (normal / z = 1.96): 240.68 to 255.82 |
| Q10 | 95% CI (t-distribution, df = 19, t = 2.093): 240.17 to 256.33 |

## Tools used

- Python 3
- NumPy
- Matplotlib
- SciPy

## How to run

**Google Colab (easiest)**
1. Open [Google Colab](https://colab.research.google.com) and upload `DA-AG-006_practical_code.ipynb`.
2. Click **Runtime > Run all**.

**Locally**
```bash
pip install numpy matplotlib scipy notebook
jupyter notebook DA-AG-006_practical_code.ipynb
```
