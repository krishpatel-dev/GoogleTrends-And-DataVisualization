# 🐍 Time Series Data Visualization - Day 75

[![Python Version](https://img.shields.io/badge/python-3.8%2B-blue.svg)](https://www.python.org/downloads/)
[![Pandas](https://img.shields.io/badge/pandas-1.3%2B-brightgreen)](https://pandas.pydata.org/)
[![Matplotlib](https://img.shields.io/badge/Matplotlib-3.4%2B-orange)](https://matplotlib.org/)
[![Jupyter Notebook](https://img.shields.io/badge/Jupyter-Notebook-orange)](https://jupyter.org/)

This project focuses on time series data visualization and analysis using Python's Pandas and Matplotlib, working with Bitcoin price data, search trends, and Tesla stock analysis.

## 📋 Table of Contents
- [Project Overview](#-project-overview)
- [Getting Started](#-getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
- [Project Structure](#-project-structure)
- [Key Learning Points](#-key-learning-points)
- [Usage](#-usage)
- [Data Exploration](#-data-exploration)
- [Contributing](#-contributing)

## 🚀 Project Overview

This project demonstrates time series data visualization techniques using Python's data analysis stack. The analysis includes working with Bitcoin price data, search trends, and Tesla stock data to uncover insights through effective visualization.

## 🛠 Getting Started

### Prerequisites
- Python 3.8 or higher
- Jupyter Notebook
- Required Python packages: pandas, numpy, matplotlib

### Installation

1. **Clone the repository**
   ```bash
   git clone <your-repository-url>
   cd Day-75
   ```

2. **Set up a virtual environment (recommended)**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install required packages**
   ```bash
   pip install -r requirements.txt
   ```

## 📁 Project Structure

```
Day 75/
├── Google_Trends_and_Data_Visualisation.ipynb  # Jupyter notebook with the analysis
├── Bitcoin Search Trend.csv                    # Bitcoin search trend data
├── Daily Bitcoin Price.csv                     # Daily Bitcoin price data
├── TESLA Search Trend vs Price.csv             # Tesla search trend and price data
├── UE Benefits Search vs UE Rate 2004-19.csv   # Unemployment benefits data
├── UE Benefits Search vs UE Rate 2004-20.csv   # Updated unemployment benefits data
└── requirements.txt                            # Project dependencies
```

## 🎯 Key Learning Points

### Data Analysis & Visualization
- Using `.describe()` to quickly view descriptive statistics
- Resampling time-series data with `.resample()` for better period comparison
- Styling timelines with `matplotlib.dates` Locators
- Identifying missing data with `.isna().values.sum()`
- Adjusting chart resolution using figure DPI
- Creating various line styles (solid, dashed '--', dotted '-.')
- Using different markers ('o', '^', etc.) in charts
- Fine-tuning chart styling with:
  - Axis limits and labels
  - Line widths and colors (named colors and HEX codes)
  - Grid lines for better readability
  - Figure size and layout adjustments

### Time Series Analysis
- Visualizing seasonality with `.grid()`
- Comparing multiple time series
- Analyzing trends and patterns over time
- Working with datetime indices
- Handling and visualizing financial time series data

## 💻 Usage

1. Open the Jupyter Notebook:
   ```bash
   jupyter notebook Google_Trends_and_Data_Visualisation.ipynb
   ```

2. Run the cells sequentially to see the analysis:
   - Data loading and initial exploration
   - Time series visualization
   - Search trend analysis
   - Comparative analysis

## 🔍 Data Exploration Highlights

The analysis covers:
- Bitcoin price trends over time
- Search volume analysis for Bitcoin and Tesla
- Unemployment benefits search trends vs. actual unemployment rates
- Time series resampling and comparison
- Advanced Matplotlib visualization techniques

## 🤝 Contributing

Contributions are welcome! Here's how you can contribute:

1. Fork the repository
2. Create a new branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

<div align="center">
  Made with ❤️ and ☕ by <b>Krish</b>
</div>