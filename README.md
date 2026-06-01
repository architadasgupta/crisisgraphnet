# CrisisGraphNet

CrisisGraphNet is a multi-modal financial crisis prediction framework that combines market data, macroeconomic indicators, sentiment signals, and financial text within a heterogeneous graph neural network architecture.

## Features

* Four-phase crisis prediction:

  * Normal Market
  * Pre-Crisis Warning
  * Active Crisis
  * Post-Crisis Recovery
* Heterogeneous Graph Neural Network (GATv2 + GraphSAGE)
* Financial NLP using FinBERT and Zero-Shot NLI
* Historical Analog Retrieval using KNN
* Specialist classifiers for rare crisis phases
* PPO Reinforcement Learning decision agent
* Class imbalance handling with Focal Loss and GraphSMOTE

## Architecture

Market Data + Macroeconomic Data + Sentiment + Financial Text

→ Heterogeneous Graph Construction

→ GNN Embedding Generation

→ NLP Analysis (FinBERT, NLI, Emotion)

→ Signal Fusion

→ Historical Analog Retrieval

→ PPO Reinforcement Learning Agent

→ Crisis Phase Prediction

## Dataset

* Yahoo Finance (Market Data)
* FRED Economic Indicators
* Financial News and Policy Statements
* Sentiment Indices and Market-Derived Sentiment Signals

## Tech Stack

* PyTorch
* PyTorch Geometric
* Transformers (FinBERT)
* Stable-Baselines3 (PPO)
* Scikit-Learn
* Pandas & NumPy

## Objective

The goal of CrisisGraphNet is to provide early warning signals for financial crises by learning interactions between market behavior, macroeconomic conditions, investor sentiment, and financial narratives.

## Future Work

* Temporal Graph Neural Networks (TGNNs)
* Dynamic Graph Construction
* Explainable AI Integration
* Cross-Market Crisis Contagion Modeling
* Real-Time Deployment Pipeline
