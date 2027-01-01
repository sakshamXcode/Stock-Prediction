<img src=".github/banner.webp" alt="Stock forecast app" width="100%">

# 📈 Stock Forecast App

This Streamlit app predicts stock prices for selected companies using historical data from Yahoo Finance and the Facebook Prophet forecasting model. It provides a user-friendly interface for visualizing stock trends and making future predictions.

---

## 🚀 Features

- Select stocks from a predefined list (`GOOG`, `AAPL`, `MSFT`, `GME`).
- View raw stock data from Yahoo Finance.
- Interactive time-series plots with rangeslider functionality.
- Predict future stock prices for up to 4 years using the Prophet model.
- Visualize forecast trends and components (trend, weekly, yearly).

---

## See it at work

<picture><source media="(max-width: 600px) and (prefers-reduced-motion: reduce)" srcset=".github/film-phone-still.webp"><source media="(prefers-reduced-motion: reduce)" srcset=".github/film-still.webp"><source media="(max-width: 600px)" srcset=".github/film-phone.webp"><img src=".github/film.webp" width="100%" alt="Stock forecast. What: Pick a stock. The app loads every price since 2015 and draws a forecast of up to four years. Why: In a price chart it is hard to tell a rhythm from luck. A model can at least say how unsure it is. How: 1. Pick a stock and how far ahead. Google, Apple, Microsoft or GameStop. One to four years. 2. See what happened so far. Every trading day since 2015, from Yahoo Finance. You can zoom into the chart. 3. See where it could go. Black dots are real prices, the blue line is the forecast. The band says how unsure it is. 4. Look inside the rhythm. The long trend, the days of the week, the seasons. Each has its own line."></picture>

## Who it is for

<picture><source media="(max-width: 600px)" srcset=".github/use-phone.svg"><img src=".github/use.svg" width="100%" alt="Who it is for. Somebody new to time series who wants to see trend, week and year pulled apart. A curious investor who wants to see how wide “unsure” really is. A Python beginner who wants a real app in one file."></picture>

## How it works

One stock in, a forecast of up to four years out.

<picture><source media="(max-width: 600px)" srcset=".github/flow-phone.svg"><img src=".github/flow.svg" width="100%" alt="How Stock forecast works: Pick a stock, then Load the prices, then Show the past, then Learn the rhythm, then Draw the future. One example, Google, one year ahead: 1. You pick GOOG and one year. 2. Every trading day since January 2015 comes from Yahoo Finance. 3. The past is drawn first, so you can look for yourself. 4. Prophet splits it into trend, week and year. 5. The line goes on for 365 days. The band around it gets wider."></picture>

<details><summary>The same steps in words, with the files that do them</summary>

1. **Pick a stock.** And how many years ahead, 1 to 4. <sub>you</sub> [`app.py`](app.py)
2. **Load the prices.** Yahoo Finance since 2015, kept in a cache. <sub>data</sub> [`app.py`](app.py)
3. **Show the past.** A chart you can zoom, Plotly. <sub>screen</sub> [`app.py`](app.py)
4. **Learn the rhythm.** Prophet: trend, week and year. <sub>Model</sub> [`app.py`](app.py)
5. **Draw the future.** With the range it could fall in. <sub>screen</sub> [`app.py`](app.py) → step 1 (other stock, other years)

</details>

## 🛠️ Installation

1. **Clone the Repository**
   ```bash
   git clone https://github.com/sakshamXcode/Stock-Prediction.git
   cd Stock-Prediction
   ```

2. **Set Up Python Environment**
   - It's recommended to use a virtual environment:
     ```bash
     python -m venv env
     source env/bin/activate  # On Windows: .\env\Scripts\activate
     ```

3. **Install Dependencies**
   ```bash
   pip install streamlit prophet yfinance plotly
   ```

4. **Run the App**
   ```bash
   streamlit run app.py
   ```

---

## 📋 Usage

1. Launch the app using the command above.
2. Select a stock from the dropdown menu (e.g., `GOOG`, `AAPL`).
3. Choose the number of years for prediction (1 to 4).
4. View raw historical stock data in a table format.
5. Explore interactive plots for stock opening/closing prices.
6. Analyze forecasted trends and seasonal components.

---

## 📂 Project Structure

```
stock-forecast-app/
├── app.py             # Main Streamlit app code
├── README.md          # Project documentation
└── requirements.txt   # List of required Python libraries
```

---

## 📊 Example Output

The film above shows all three in the running app.

### Raw Data Table
View the latest historical data for the selected stock.

### Time Series Plot
Interactive plot with opening and closing stock prices.

### Forecast Plot
Future stock price predictions using Prophet.

---

## 🛑 Troubleshooting

### Common Issues

1. **`ModuleNotFoundError: No module named 'prophet'`**
   - Ensure you installed the `prophet` package instead of `fbprophet`:
     ```bash
     pip install prophet
     ```

2. **Missing or Incomplete Data**
   - The app handles missing data by dropping null values. If you encounter unexpected issues, verify the fetched data manually.

3. **Graph Rendering Problems**
   - Ensure you installed all dependencies for `plotly` and `streamlit` correctly.

---

## 🧑‍💻 Credits

This project is inspired by tutorials learned from YouTube. A special thanks to the creators who made learning easy and engaging!

---

## 📄 License

This project is licensed under the MIT License. Feel free to use and modify the code as needed.

---

## 💡 Acknowledgments

- [Streamlit](https://streamlit.io/)
- [Yahoo Finance API](https://pypi.org/project/yfinance/)
- [Prophet](https://facebook.github.io/prophet/)
