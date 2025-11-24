# Deep Reinforcement Learning for Stock Trading

A TensorFlow/Keras Policy Gradient Project

## 📌 Overview

This project implements a **Deep Reinforcement Learning (DRL)** trading
agent using **Policy Gradient methods (REINFORCE/A2C)** built entirely
with **TensorFlow/Keras**. The agent learns to trade a portfolio of
highly correlated stocks using 5 years of OHLCV data, technical
indicators, a custom reward function, and a backtesting pipeline.

The goal is to maximize **risk‑adjusted cumulative returns** compared to
a **Buy‑and‑Hold baseline strategy**.

------------------------------------------------------------------------

## 📁 Project Structure

    ├── data/                     # Raw & processed OHLCV datasets  
    ├── env/  
    │   └── trading_env.py        # Custom Gym-like trading environment  
    ├── models/  
    │   └── policy_network.py     # TensorFlow/Keras policy model  
    ├── train.py                  # Training loop for REINFORCE/A2C  
    ├── backtest.py               # Backtesting engine  
    ├── utils/                    # Indicators, normalization, helpers  
    └── README.md                 # Project documentation  

------------------------------------------------------------------------

## 🧠 Features Implemented

### ✔ Data Processing

-   Loads 5 years of daily OHLCV data for 10--15 correlated stocks\
-   Calculates technical indicators (RSI, MACD, SMA, ATR, Bollinger
    Bands, etc.)\
-   Normalization & transformation into DRL‑friendly state vectors

### ✔ Custom Trading Environment

-   Gym-style interface (`reset`, `step`)\
-   State space includes prices, indicators, and position status\
-   Transaction costs\
-   Multi-asset portfolio handling\
-   Slippage & volatility penalties

### ✔ DRL Algorithm (TensorFlow/Keras)

Implemented:\
- **Policy Gradient REINFORCE**\
- Optional extension: **Advantage Actor--Critic (A2C)**

The policy network outputs action probabilities for:\
- Buy\
- Sell\
- Hold

### ✔ Reward Design

Reward includes:\
- Profit/Loss\
- Transaction Costs\
- Volatility Penalty\
- Risk-adjusted performance (Sharpe-like)

### ✔ Training Pipeline

-   Multiple epochs\
-   Hyperparameter tuning\
-   Logging & model checkpointing\
-   GPU support (TensorFlow)

### ✔ Backtesting

-   Uses a held-out final year of data\
-   Generates portfolio metrics:
    -   Cumulative Return\
    -   Sharpe Ratio\
    -   Maximum Drawdown (MDD)\
    -   Win Rate\
-   Compares DRL vs Buy-and-Hold

------------------------------------------------------------------------

## 📊 Results (Expected Deliverables)

1.  **Complete Python source code** for:
    -   Data loading\
    -   Environment\
    -   Neural network policy\
    -   DRL training loop\
    -   Backtesting
2.  **Text-based report** containing:
    -   State representation\
    -   Policy Gradient structure (REINFORCE or A2C)\
    -   Reward function details\
    -   Hyperparameter choices
3.  **Comparative Analysis:**
    -   DRL agent performance vs Buy-and-Hold\
    -   Tables & graphs\
    -   Interpretation of KPIs

------------------------------------------------------------------------

## ⚙ Installation & Setup

### 1️⃣ Install Dependencies

    pip install numpy pandas matplotlib tensorflow ta yfinance

### 2️⃣ Run Training

    python train.py

### 3️⃣ Run Backtest

    python backtest.py

------------------------------------------------------------------------

## 🚀 Future Improvements

-   Add PPO or DDPG\
-   Add LSTM-based policy network\
-   Include risk-parity or mean‑variance portfolio constraints\
-   Real‑time live trading integration via a broker API

------------------------------------------------------------------------

## 👤 Author

Project built for the **Cultus Job Readiness: DRL Finance Project**.

------------------------------------------------------------------------

## 📄 License

MIT License
