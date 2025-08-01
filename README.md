# 🧮 Probability & Statistics Simulations in Python

This repository contains Python-based simulations to demonstrate fundamental concepts in **Probability**, **Discrete & Continuous Random Variables**, and the **Central Limit Theorem**. Each problem is implemented using Python’s `random`, `numpy`, and `matplotlib` libraries.

---

## 📁 Contents

### 1. Basics of Probability

- **Coin Toss Simulation**
  - Simulate 10,000 coin tosses.
  - Compute the experimental probability of getting heads and tails.

- **Dice Sum Simulation**
  - Roll two dice multiple times.
  - Estimate the probability of getting a **sum of 7**.

- **At Least One 6 in 10 Rolls**
  - Simulate 10 rolls of a fair die per trial.
  - Estimate the probability of getting at least one `6` in each trial.

---

### 2. Conditional Probability & Bayes’ Theorem

- A bag contains `5 red`, `7 green`, and `8 blue` balls.
- A ball is drawn and replaced, repeated 1000 times.
- Simulate and compute:
  - `P(Red | Previous = Blue)`
  - Empirical verification of **Bayes’ Theorem**

---

### 3. Random Variables (Discrete)

- Generate a sample of size 1000 from a discrete distribution:
  - P(X = 1) = 0.25
  - P(X = 2) = 0.35
  - P(X = 3) = 0.40
- Compute:
  - Empirical **Mean**
  - **Variance**
  - **Standard Deviation**

---

### 4. Continuous Random Variables

- Simulate 2000 samples from an **Exponential distribution** with a mean of 5.
- Plot:
  - Histogram of the data
  - Overlay the **Probability Density Function (PDF)**

---

### 5. Central Limit Theorem (CLT)

- Generate 10,000 values from a **Uniform distribution**
- Draw 1000 samples of size 30
- Compute and plot:
  - Distribution of the **original uniform values**
  - Distribution of the **sample means**, showing the bell-shaped curve predicted by the CLT

---
