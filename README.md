# Central Limit Theorem (CLT) Demonstration 📊♾️
### Statistical Data Analysis & Simulation Project

This project provides an interactive simulation and visual proof of the **Central Limit Theorem (CLT)** using Python. It demonstrates how the distribution of sample means approaches a normal (Gaussian) distribution as the sample size increases, even when the underlying population is drawn from a non-normal distribution—specifically, a **Continuous Uniform Distribution**.

---

## 📌 Concept Overview: What is CLT?
The Central Limit Theorem is a cornerstone of probability theory and statistics. It states that given a sufficiently large sample size from a population with a finite level of variance, the mean of all samples from the same population will be approximately equal to the mean of the population, and the collection of those means will form a **Bell Curve** (Normal Distribution).

### Key Formulas Modeled:
* **Population Mean ($\mu$):** $\mu = \frac{a + b}{2}$
* **Population Variance ($\sigma^2$):** $\sigma^2 = \frac{(b - a)^2}{12}$
* **Standard Error of the Mean ($\sigma_{\bar{x}}$):** $\sigma_{\bar{x}} = \frac{\sigma}{\sqrt{n}}$ (where $n$ is the sample size)

---

## 🛠️ Tech Stack & Dependencies
The simulation is built entirely in Python using modern scientific and data visualization libraries:

* **NumPy:** For high-performance numerical operations and generating pseudo-random uniform distributions.
* **SciPy (scipy.stats):** For generating the theoretical Gaussian PDF (Probability Density Function) curve.
* **Matplotlib & Seaborn:** For plotting high-quality histograms, Kernel Density Estimations (KDE), and mathematical function curves.

---

## 🚀 Simulation Pipeline & Implementation
The Jupyter Notebook (`CTL for unifppppporm (1).ipynb`) executes the pipeline through these main steps:

1. **Parameter Initialization:** Defines the lower bound ($a$) and upper bound ($b$) for the continuous uniform population.
2. **Sampling Mechanism:** A vectorized Python function `sample_means(sample_size, num_samples)` that:
   * Draws random samples of size $n$ from $U(a, b)$.
   * Computes the mathematical mean of each sample group.
   * Repeats the process $100,000$ times to guarantee statistical stability.
3. **Statistical Analysis:** Automatically calculates the theoretical sample mean distribution parameters and compares them directly to the simulated empirical results.
4. **Visualization:** Overlaying three crucial components on a single plot:
   * **Histogram bars:** Showing the raw distribution density of the simulated sample means.
   * **KDE Curve (Crimson dashed line):** Showing the smoothed empirical data path.
   * **Gaussian Curve (Black solid line):** Representing the pure mathematical theoretical normal distribution.

---

## 📂 Repository Structure
```text
├── CTL for unifppppporm (1).ipynb  # Main Jupyter Notebook containing simulation functions & plots
├── README.md                       # Comprehensive Project Guide & Documentation
