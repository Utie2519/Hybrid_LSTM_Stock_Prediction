# Hybrid_LSTM_Stock_Prediction

**Hybrid LSTM-ARIMA Forecasting** is a Streamlit web app for financial time series forecasting.  
It combines **LSTM (deep learning)** and **ARIMA (statistical)** models to predict stock prices, visualize results, and optimize hybrid model weights for improved accuracy.

> **Repository Info:**  
> GitHub Username – [Utie2519](https://github.com/Utie2519)  
> Repository Name – **Hybrid_LSTM_Stock_Prediction**

---

## 🚀 Quick Clone

Clone this repository using one of the following methods:

**HTTPS**
```bash
git clone https://github.com/Utie2519/Hybrid_LSTM_Stock_Prediction.git
SSH
git clone git@github.com:Utie2519/Hybrid_LSTM_Stock_Prediction.git
Then navigate into the project directory:
cd Hybrid_LSTM_Stock_Prediction
📘 Project Overview
This Streamlit application performs financial time series forecasting using a hybrid approach that merges:
LSTM (Long Short-Term Memory) — captures non-linear and sequential dependencies.
ARIMA (AutoRegressive Integrated Moving Average) — captures linear and trend-based relationships.
The app downloads real-time stock data, trains both models, optimizes their combination based on RMSE, and visualizes performance and forecast results.
✨ Features
📊 Interactive Streamlit interface
💹 Fetch live financial data from Yahoo Finance
🔮 Forecast using LSTM, ARIMA, and Hybrid LSTM-ARIMA
📈 Visualize historical data, model predictions, and residual errors
⚙️ Optimize hybrid model weights for best RMSE
💾 Download forecast results as CSV
🧩 Getting Started
Prerequisites
Python 3.12 or higher
pip package manager
Installation
Clone this repository:
git clone https://github.com/Utie2519/Hybrid_LSTM_Stock_Prediction.git
cd Hybrid_LSTM_Stock_Prediction
(Recommended) Create and activate a virtual environment:
python3 -m venv venv
source venv/bin/activate       # macOS / Linux
# venv\Scripts\activate        # Windows (PowerShell/CMD)
Install all required dependencies:
pip install -r requirements.txt
Run the Streamlit web app:
streamlit run Hybrid.py
💻 Usage Instructions
Launch the app – it will automatically open in your browser (http://localhost:8501).
Enter the stock ticker (e.g., AAPL, SPY, TSLA).
Select the date range and model parameters (LSTM epochs, ARIMA p/d/q, forecast horizon, etc.).
Click Train Models and Forecast to begin.
View:
Model evaluation metrics (RMSE, MAPE, etc.)
Prediction and residual plots
Optimized hybrid forecast
Download forecast results as a CSV file.
📦 Dependencies
Core libraries used:
streamlit
pandas
numpy
yfinance
matplotlib
plotly
statsmodels
scikit-learn
tensorflow or keras
(See requirements.txt for the complete list of versions.)
🧾 .gitignore Recommendation
If not already present, create a .gitignore file in your project root with the following entries:
# Byte-compiled / cache files
__pycache__/
*.pyc
*.pyo
*.pyd

# Virtual environments
venv/
env/

# Build and distribution folders
build/
dist/
*.egg-info/

# Jupyter / Colab checkpoints
.ipynb_checkpoints/

# System files
.DS_Store

# Model weights / outputs
*.h5
*.pt
*.ckpt
models/
weights/
data/
outputs/

# Environment / config files
.env
secrets.json
⚙️ Git Commands for Updates
When you modify files (like this README), run the following to commit and push:
git add .
git commit -m "Updated README and configuration files"
git push origin main
If your remote isn’t set yet:
git remote add origin https://github.com/Utie2519/Hybrid_LSTM_Stock_Prediction.git
git branch -M main
git push -u origin main
📜 License
You may include any license you prefer.
For open collaboration, the MIT License is a great choice. Example:
MIT License

Copyright (c) 2025 Utie2519

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction...
🙏 Acknowledgements
Yahoo Finance – for providing stock data
Streamlit – for creating the web framework
Open-source contributors for Python libraries used in this project
🔄 Changelog (Updated)
✅ Updated clone URL to: https://github.com/Utie2519/Hybrid_LSTM_Stock_Prediction.git
✅ Updated repository name and paths
✅ Added clear setup, run, and usage steps
✅ Added .gitignore recommendations
✅ Added Git push commands and MIT license section
✅ Improved formatting and clarity throughout the README
Maintained and developed by Utie2519
Contributions and pull requests are always welcome 🚀
