# Human-Activity-Modeling
This repository presents a hybrid deep learning framework for multiday user activity prediction, integrating sequential modeling, relational learning, latent feature extraction, and model interpretability.

The framework combines:

BiLSTM networks for temporal dependency modeling
Graph Neural Networks (GNNs) for relational behavioral structure learning
Activity Autoencoder for latent space feature compression
Ensemble learning for robustness and generalization
SHAP (Shapley Additive Explanations) for interpretability

The goal is to move beyond conventional activity classification and develop a robust, distribution-aware, and behaviorally meaningful forecasting system capable of predicting future user activities across multiple days.

**Research Motivation**

Human activity patterns are inherently:

Sequential (time-dependent)
Relational (context and structural dependencies)
Noisy and high-dimensional
Behaviorally structured
Traditional models capture only partial aspects of this complexity. This project investigates whether combining sequential and relational deep learning paradigms within an interpretable ensemble framework improves:

Predictive performance
Stability and robustness
Generalization across heterogeneous patterns
Behavioral plausibility of predictions

**Framework Architecture**

The framework consists of four main modules:
1. Data Preparation & Preprocessing
Activity sequence extraction
Data cleaning and normalization
Temporal segmentation
Train/validation/test splitting
Structured sequence formatting

2. Activity Autoencoder (Latent Feature Learning)

Encoder (Dense + LSTM layers)
Bottleneck latent representation
Decoder reconstruction loss
Frozen encoder for downstream prediction
The autoencoder compresses high-dimensional activity sequences into compact behavioral embeddings.

3. Hybrid Prediction Model

BiLSTM branch (temporal modeling)
GNN branch (relational modeling)
Ensemble integration layer
Dense output layer for multiday forecasting

4. Model Interpretability (SHAP)

Feature contribution analysis
Latent representation inspection
Stability and attribution consistency analysis
Behavioral plausibility verification
