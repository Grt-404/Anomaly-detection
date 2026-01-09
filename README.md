# Server Anomaly Detection Algorithm

This repository contains an implementation of an Anomaly Detection algorithm based on the **Gaussian (Normal) Distribution** model. The project fits a probability distribution to dataset features to detect failing servers in a network.

## 📋 Project Outline

1.  **Problem Statement**: Detect anomalous behavior in server computers based on throughput (mb/s) and latency (ms).
2.  **Algorithm**: Gaussian Distribution (Univariate and Multivariate).
3.  **Threshold Selection**: Optimizing $\epsilon$ (epsilon) using the $F_1$ score on a cross-validation set.
4.  **Application**: Applied to both a 2D dataset (for visualization) and a high-dimensional dataset (11 features).

## 🛠️ Technologies Used
* **Python 3**
* **NumPy**: For matrix operations and vectorization.
* **Matplotlib**: For data visualization.

## 🧮 Theoretical Background

### 1. Gaussian Distribution
The algorithm assumes that the features of the dataset follow a Gaussian (Normal) distribution. For a given feature $x_i$, the probability density is given by:

$$p(x ; \mu, \sigma^2) = \frac{1}{\sqrt{2 \pi \sigma^2}} \exp\left( - \frac{(x - \mu)^2}{2 \sigma^2} \right)$$

Where:
* $\mu$ is the mean.
* $\sigma^2$ is the variance.

### 2. Parameter Estimation
To fit the model, we calculate the mean and variance for each feature $j$ in the dataset:

$$\mu_j = \frac{1}{m} \sum_{i=1}^m x_j^{(i)}$$
$$\sigma_j^2 = \frac{1}{m} \sum_{i=1}^m (x_j^{(i)} - \mu_j)^2$$

### 3. Anomaly Detection Logic
An example $x$ is flagged as an anomaly if the probability $p(x)$ is lower than a threshold $\epsilon$:

$$y = \begin{cases} 1 & \text{if } p(x) < \epsilon \text{ (Anomaly)} \\ 0 & \text{if } p(x) \ge \epsilon \text{ (Normal)} \end{cases}$$

## 📂 Implementation Details

### `estimate_gaussian`
This function calculates the mean and variance of all features in the dataset. It utilizes vectorized NumPy operations (`np.mean` and `np.var`) for efficiency.

### `select_threshold`
This function determines the optimal threshold $\epsilon$ by iterating through probability steps. It calculates the **$F_1$ Score** to balance Precision and Recall on a cross-validation set.

$$F_1 = \frac{2 \cdot prec \cdot rec}{prec + rec}$$

## 📊 Results

### Dataset 1: 2D Server Latency & Throughput
* **Features:** 2 (Latency, Throughput)
* **Training Examples:** 307
* **Best Epsilon:** `8.99e-05`
* **Best F1 Score:** `0.875`

### Dataset 2: High-Dimensional Compute Data
* **Features:** 11
* **Training Examples:** 1000
* **Best Epsilon:** `1.38e-18`
* **Best F1 Score:** `0.615`
* **Anomalies Found:** 117

