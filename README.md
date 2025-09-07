# 📈 LSTM Stock Price Prediction

A comprehensive machine learning project that uses Long Short-Term Memory (LSTM) neural networks to predict Google (GOOGL) stock prices using historical market data.

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://python.org)
[![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange.svg)](https://tensorflow.org)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

## 🎯 Overview

This project demonstrates the application of deep learning techniques for financial time series forecasting. Using a multivariate LSTM model, we predict Google's stock prices based on historical OHLCV (Open, High, Low, Close, Volume) data from Yahoo Finance.

### Key Features
- **Multivariate Analysis**: Uses multiple features (OHLCV) for prediction
- **Deep LSTM Architecture**: 4-layer LSTM network with dropout regularization
- **Comprehensive Pipeline**: Data exploration, preprocessing, and model training
- **Visualization**: Interactive plots showing prediction accuracy
- **Scalable Design**: Easy to adapt for other stocks or time periods

## 📊 Dataset

**Source**: [Yahoo Finance - Google (GOOGL)](https://finance.yahoo.com/quote/GOOGL/history)

**Features**:
- Opening Price
- Highest Price  
- Lowest Price
- Closing Price
- Adjusted Closing Price
- Trading Volume

**Time Periods**:
- **Training**: January 2019 - June 2023
- **Validation**: July 2023 - December 2023  
- **Testing**: January 2024 - February 2024

## 🏗️ Project Structure

```
lstm-stock-price-prediction/
├── data/
│   ├── raw/                    # Original dataset
│   ├── interim/               # Filtered data
│   └── processed/             # Train/validation/test splits
├── models/                    # Trained models and scalers
├── notebooks/                 # Jupyter notebooks
│   ├── 1-data-explanatory-analysis.ipynb
│   ├── 2-data-preprocessing.ipynb
│   └── 3-model-training.ipynb
└── reports/
    └── figures/               # Prediction visualizations
```

## 🚀 Quick Start

### Prerequisites
```bash
pip install tensorflow pandas numpy matplotlib seaborn scikit-learn yfinance jupyter
```

### Running the Project
1. **Data Analysis**: Open `notebooks/1-data-explanatory-analysis.ipynb`
2. **Preprocessing**: Run `notebooks/2-data-preprocessing.ipynb`  
3. **Model Training**: Execute `notebooks/3-model-training.ipynb`

## 🔬 Methodology

### Phase 1: Exploratory Data Analysis
- Data loading and initial exploration
- Statistical analysis and data quality assessment
- Time series visualization and trend analysis
- Data filtering and period selection

### Phase 2: Data Preprocessing  
- Feature selection and engineering
- Train/validation/test split (70/15/15)
- MinMax scaling to [0,1] range
- Sequence creation for LSTM input

### Phase 3: Model Training & Evaluation
- **Architecture**: 4-layer LSTM with dropout (0.2)
- **Optimizer**: Adam
- **Loss Function**: Mean Squared Error
- **Training**: 200 epochs, batch size 64
- **Evaluation**: RMSE, MAE, and visual analysis

## 📈 Results

### Model Performance
- **Training Loss**: Converged after ~150 epochs
- **Validation Loss**: Stable with minimal overfitting
- **Prediction Accuracy**: Captures both short-term fluctuations and long-term trends

### Visualizations
- **Full Period Predictions**: Shows model performance across all time periods
- **Recent 50 Days**: Focuses on the most recent predictions for detailed analysis

## 🛠️ Technical Details

### LSTM Architecture
```python
Model: "sequential"
┌─────────────────┬──────────────┬─────────────────┐
│ Layer (type)    │ Output Shape │ Param #         │
├─────────────────┼──────────────┼─────────────────┤
│ lstm            │ (None, 100)  │ 40,800          │
│ dropout         │ (None, 100)  │ 0               │
│ lstm_1          │ (None, 100)  │ 80,400          │
│ dropout_1       │ (None, 100)  │ 0               │
│ lstm_2          │ (None, 100)  │ 80,400          │
│ dropout_2       │ (None, 100)  │ 0               │
│ lstm_3          │ (None, 100)  │ 80,400          │
│ dropout_3       │ (None, 100)  │ 0               │
│ dense           │ (None, 1)    │ 101             │
└─────────────────┴──────────────┴─────────────────┘
```

### Key Parameters
- **Sequence Length**: 60 days
- **Features**: 5 (OHLCV)
- **LSTM Units**: 100 per layer
- **Dropout Rate**: 0.2
- **Learning Rate**: 0.001 (Adam default)

## 📋 Requirements

- Python 3.8+
- TensorFlow 2.x
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- yfinance

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## ⚠️ Disclaimer

This project is for educational and research purposes only. Stock market predictions are inherently uncertain and should not be used as the sole basis for investment decisions. Always consult with financial professionals before making investment choices.

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👨‍💻 Author

**Aryan** - [@aryan10201](https://github.com/aryan10201)

## 🙏 Acknowledgments

- Yahoo Finance for providing historical stock data
- TensorFlow team for the excellent deep learning framework
- The open-source community for various Python libraries used in this project

