# House Price Prediction & iBuyer Profit Analysis

A deep learning project exploring **home price prediction and automated property valuation** using Multilayer Perceptrons (MLPs), with a focus on how prediction accuracy translates into real-world iBuyer profitability.

## Overview

The goal of this project was to build and evaluate neural network models for predicting home values and then use those predictions to simulate an **iBuyer pricing strategy**.

Rather than focusing only on prediction accuracy, the project examines the business implications of model performance - including **overpricing, underpricing, offer acceptance, and profit margins.**

## Modeling Approach

We developed and compared multiple MLP architectures using **PyTorch**, progressively introducing deeper networks and regularization techniques.

Models explored included:

* 2-layer MLP
* 4-layer deep MLP
* L2 regularization
* Dropout
* LeakyReLU activation
* Adam and AdamW optimizers

The best-performing model combined **L2 regularization, dropout, LeakyReLU, and AdamW**, achieving a validation MER of **0.0813**.

## Model Comparison

| Model               | Key Configuration               | Validation MER |
| ------------------- | ------------------------------- | -------------: |
| Baseline MLP        | (256, 128), ReLU, Adam          |         0.1071 |
| Deeper MLP          | (512, 256, 128, 64), ReLU, Adam |         0.1071 |
| + L2 Regularization | L2 = 1e-4                       |         0.1041 |
| + Dropout           | L2 + Dropout + AdamW            |     **0.0813** |

The results showed that simply increasing network depth did not improve generalization. **Regularization had a much larger impact on validation performance**, with the final model substantially reducing overfitting.

## Prediction Performance

The final model's prediction errors were concentrated around zero, indicating that most predicted home values were relatively close to actual values.

The overall prediction bias was approximately **+3.01%**, indicating a tendency to over-predict actual sale prices.

This distinction became particularly important when the predictions were used to make automated purchase offers.

## iBuyer Profit Analysis

To evaluate the model from a business perspective, we simulated an iBuyer strategy using:

**Target Profit Margin (α): 12%**
**Offer Acceptance Discount (β): 10%**

### All Offers Accepted

If every homeowner accepted the model's offers:

**Average Profit: 13.58%**

This was approximately **1.58 percentage points above the 12% target margin.**

### Accepted Offers

When applying the offer acceptance rule:

**Acceptance Rate: 44.63%**
**Mean Profit: -2.62%**

Despite achieving a reasonable acceptance rate, the model generated a **negative average profit** among accepted offers.

The prediction bias for accepted offers increased substantially to approximately **+19.12%**, revealing a critical weakness in using the model directly for automated purchasing decisions.

## Key Takeaways

**1. Deeper isn't always better.**
Increasing network depth alone did not improve validation performance. Regularization played a much larger role in controlling overfitting.

**2. Prediction accuracy ≠ business success.**
A model can produce reasonable prediction errors while still making poor purchasing decisions when those predictions are translated into offers.

**3. Offer acceptance changes the economics.**
The model appeared profitable when assuming all offers were accepted, but the accepted-offer subset produced a negative average profit.

**4. Bias matters.**
The substantial positive bias among accepted offers suggests that the model's errors can become amplified when predictions are used to determine which properties to purchase.

## Tools & Technologies

**Python · PyTorch · Neural Networks · MLP · Deep Learning · Adam/AdamW · L2 Regularization · Dropout · Data Visualization**

## What I Learned

This project showed me that evaluating a machine learning model shouldn't stop at metrics like validation error. **The real test is how model predictions affect business decisions.**

By connecting home price predictions to an iBuyer offer and profit simulation, we were able to see how model bias, regularization, and acceptance behavior can directly influence profitability.
