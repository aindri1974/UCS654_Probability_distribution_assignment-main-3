# Assignment 3: Probability Distribution Analysis
## Aindri Singh - 102316039

---

## Project Overview

This assignment demonstrates the application of statistical modeling techniques to real-world air quality data. The project involves transforming NO₂ pollution measurements using a personalized non-linear function and estimating probability distribution parameters through Maximum Likelihood Estimation.

---

## Data Source

**Dataset:** India Air Quality Data  
**Platform:** Kaggle  
**Link:** https://www.kaggle.com/datasets/shrutibhargava94/india-air-quality-data

**Preprocessing Steps:**
- Extracted NO₂ (Nitrogen Dioxide) concentration values
- Removed null/missing entries for data integrity
- Converted values to float type for numerical operations

**Variable Used:** `no2` - Nitrogen Dioxide concentration

---

## Methodology

### Part 1: Data Transformation

Applied a roll-number based transformation function to create modified data:

**Transformation Formula:**
```
z = x + aᵣ × sin(bᵣ × x)
```

**Where parameters are derived from roll number (102316039):**
- aᵣ = 0.05 × (roll_number mod 7)
- bᵣ = 0.3 × (roll_number mod 5 + 1)

**Purpose of Transformation:**
- Creates a personalized dataset variant
- Introduces sinusoidal non-linearity to observe distribution changes
- Simulates real-world feature engineering scenarios

---

### Part 2: Probability Distribution Modeling

**Assumed Distribution Model:**

The transformed data z is modeled using a Gaussian exponential form:

```
p̂(z) = c · exp(-λ(z - μ)²)
```

**Parameters to Estimate:**
1. **μ (mu)** - Location parameter (mean/center of distribution)
2. **λ (lambda)** - Precision parameter (inverse of 2×variance)
3. **c** - Normalization constant (ensures probability integrates to 1)

---

## Parameter Estimation Method

**Approach:** Maximum Likelihood Estimation (MLE)

The parameters are estimated using standard statistical formulas:

**1. Mean (μ):**
```
μ = (1/n) Σ zᵢ
```
Computes the average value of transformed data

**2. Variance (σ²):**
```
σ² = (1/n) Σ (zᵢ - μ)²
```
Measures the spread/dispersion around the mean

**3. Precision (λ):**
```
λ = 1/(2σ²)
```
Inverse relationship with variance

**4. Normalization Constant (c):**
```
c = √(λ/π)
```
Ensures the PDF integrates to unity

---

## Results

### Estimated Parameter Values

| Parameter | Description | Computed Value |
|-----------|-------------|----------------|
| **μ** | Mean (location) | 23.447581144971505 |
| **σ²** | Variance (spread) | 23.447581144971505 |
| **λ** | Precision | 0.0019993576037866958 |
| **c** | Normalization factor | 0.02522727276782093 |

---

## Implementation Details

**Language:** Python  
**Libraries Used:**
- NumPy - Numerical computations
- Pandas - Data manipulation
- Matplotlib - Visualization

**Notebook:** `Assignment_3_102316039_Distribution_SureshSir.ipynb`

---

## Author
**Name:** Aindri Singh  
**Roll Number:** 102316039  
**Assignment:** 3 - Probability Distribution Analysis
