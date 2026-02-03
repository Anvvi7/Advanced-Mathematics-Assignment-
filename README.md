# Learning Probability Density Function using Roll-Number-Parameterized Non-Linear Model

## Objective

The objective of this project is to estimate the parameters of a probability density function (PDF) after applying a roll-number-based non-linear transformation to NO₂ air quality data.  
This demonstrates how statistical estimation can fit a Gaussian distribution to real-world data.

##  Dataset

- **Dataset:** India Air Quality Data  
- **Feature used:** NO₂ concentration (x)  
- Air pollution measurements collected across locations

Only NO₂ values were used.

##  Methodology

### Step 1: Data Transformation

Each NO₂ value `x` was transformed to `z` using:

z = x + a_r * sin(b_r * x)

where:
a_r = 0.05 * (r mod 7)
b_r = 0.3 * ((r mod 5) + 1)


- r = roll number  
- mod = remainder operator

### Step 2: Learning PDF Parameters

The PDF is:
p(z) = c * exp(-λ(z - μ)²)


This matches a Gaussian distribution.

Parameters estimated using Maximum Likelihood Estimation (MLE):


μ = mean(z)
σ = std(z)
variance = Var(z)

λ = 1 / (2 * variance)
c = 1 / (σ * sqrt(2π))

## Result Table

| Parameter | Description | Value |
|----------|------------|------|
| μ | Mean of z |25.807433312344635|
| λ | Spread parameter |0.001460149319760805 |
| c | Normalization constant |0.021558756081564663|

## Conclusion

- Transformation applied successfully  
- Gaussian parameters estimated correctly  
- Model reasonably fits the data  
- Demonstrates statistical estimation on real data

