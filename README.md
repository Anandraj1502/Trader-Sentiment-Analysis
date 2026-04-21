# 📊 Trader Performance vs Market Sentiment Analysis

## 📌 Objective
The objective of this project is to analyze how market sentiment (Fear vs Greed) influences trader behavior and performance. The goal is to identify patterns that can help in building more effective and risk-aware trading strategies.

---

## 📂 Dataset
This project uses two datasets:

1. **Bitcoin Market Sentiment Dataset**
   - Contains daily sentiment classification (Fear / Greed)

2. **Historical Trader Data**
   - Includes trade-level data such as:
     - Account
     - Trade Size (USD)
     - Side (Buy/Sell)
     - Closed PnL (Profit & Loss)
     - Timestamp

---

## ⚙️ Methodology

1. Data Cleaning
   - Converted timestamps into date format
   - Standardized column names
   - Handled inconsistencies

2. Data Merging
   - Combined trader data with sentiment data using date

3. Feature Engineering
   - Created win/loss indicator using Closed PnL

4. Analysis
   - Compared trader performance across sentiment phases
   - Analyzed trade behavior (size, frequency, direction)

5. Visualization
   - Used boxplots and bar charts to identify patterns

---

## 📊 Key Insights

- Trader performance varies significantly across sentiment phases, indicating the influence of emotional market conditions.
- Increased activity during Greed phases suggests overconfidence and potential overtrading.
- Large negative PnL values highlight poor risk management during volatile market conditions.
- Trade size patterns indicate higher risk exposure during certain sentiment periods.

---

## 💡 Strategy Recommendations

- Reduce position size during Fear phases to control downside risk.
- Avoid overtrading during Greed phases driven by overconfidence.
- Use market sentiment as an additional signal to adjust trading strategies.
- Focus on disciplined and consistent trading behavior.

---

## 🏁 Conclusion

Market sentiment plays a crucial role in shaping trader behavior and performance. Incorporating sentiment analysis into trading strategies can improve decision-making, reduce risk, and enhance overall performance.

---

## 🚀 How to Run

1. Open the project in VS Code or Jupyter Notebook  
2. Install required libraries:
pip install pandas matplotlib seaborn
3. Run the notebook:
analysis.ipynb

---

## 📁 Project Structure
final_project_with_data/
│── analysis.ipynb
│── historical_data.csv
│── fear_greed_index.csv
│── README.md


---

## 👨‍💻 Author
Anand Raj