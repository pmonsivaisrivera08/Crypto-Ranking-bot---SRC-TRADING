🚀 Crypto Ranking Bot (Technical Analysis)
A powerful technical analysis bot designed to scan and classify the main cryptocurrencies (USDT pairs) showing the most bullish technical signals in the market. It uses an advanced scoring methodology based on more than 15 technical indicators to offer a clear and concise ranking of the best opportunities.
The original source code (SRC) uses CCXT and Pandas for indicator calculation. This web version simulates the presentation of those advanced analysis results.
📋 Table of Contents
* ✨ Application Features
* ⚙️ Technologies Used
* 📊 Scoring Methodology
* 🚀 Program Execution Flow
* 🛠️ Getting Started (Local Execution)
* 👤 Author
* 📜 License
<a id="application-features"></a>
✨ Application Features
1. Dynamic Ranking: Displays the Top N cryptocurrencies classified by an advanced scoring system.
2. Detailed Scoring: Allows viewing the breakdown of points obtained by each asset (e.g., MACD Bullish Cross, ADX Strong Uptrend).
3. Responsive Design: Clear and usable interface on both desktop and mobile devices, thanks to Tailwind CSS.
4. Data Simulation: Uses simulated data that replicates the results of your technical analysis in Python/Jupyter Notebook.
5. Liquidity Filters: The original bot automatically filters out pairs with insufficient daily volume (configurable) to avoid assets with low liquidity.
<a id="technologies-used"></a>
⚙️ Technologies Used
* Frontend (Visualization): React (JSX)
* Styling: Tailwind CSS
* Analysis Logic (Original SRC): Python, CCXT (for exchange connection), Pandas (for data manipulation), and Plotly (for charting).
<a id="scoring-methodology"></a>
📊 Scoring Methodology
The ranking is based on a complex weighting system that evaluates more than 15 technical indicators. Each confirmed bullish signal (for example, MACD crossing up, RSI in the oversold zone, SuperTrend in BUY mode) adds points to the asset's final score.
Example of Bullish Criterion
	Score
	Signal Description
	MACD Bullish Cross
	15 pts
	The MACD line crosses the signal line upwards.
	ADX Strong Uptrend (> 25)
	15 pts
	The ADX is above 25 and the +DI line is above the -DI line.
	SuperTrend BUY
	10 pts
	The price is above the SuperTrend indicator.
	CMF > 0 (Accumulation)
	10 pts
	The Chaikin Money Flow is positive, indicating accumulation.
	RSI Oversold (< 30)
	5 pts
	The Relative Strength Index is below 30 (potential for a bounce).
	<a id="program-execution-flow"></a>
🚀 Program Execution Flow
The classification process runs in the following steps (based on the original Python code):
1. Connection and Download: The bot connects to the exchange (e.g., Binance) using CCXT and downloads the list of the top MARKET_LIMIT USDT pairs with the highest volume.
2. Filtering: Pairs that do not meet the MIN_DAILY_VOLUME_USDT threshold are removed to ensure liquidity.
3. OHLCV Retrieval: Historical data (candlesticks) for each pair at the specified TIMEFRAME is downloaded.
4. Indicator Calculation: Pandas and NumPy functions are applied to calculate all technical indicators (RSI, MACD, ADX, etc.).
5. Scoring: The latest indicator values are iterated over. The scoring logic is applied, summing the points from confirmed bullish signals to obtain the total SCORE.
6. Normalization and Ranking: The total scores are normalized to a scale of 0 to 100. The final result is ordered, and the TOP_N_RANKING assets are displayed.
<a id="getting-started-local-execution"></a>
🛠️ Getting Started (Local Execution)
Although this React version is designed for visualization in the Canvas environment, if you wish to run a real version with the complete logic, you will need the Python/Jupyter Notebook environment.
Python Prerequisites
Ensure you have Python 3.8+ installed.
# Install the necessary libraries
pip install ccxt pandas numpy plotly

Configurable Parameters
You can adjust the following constants in the global configuration section of the Python notebook to customize the search:
* TIMEFRAME: (e.g., '1d', '4h')
* MARKET_LIMIT: (e.g., 150)
* MIN_DAILY_VOLUME_USDT: (e.g., 150000)
* SCORING_WEIGHTS: You can modify the weights of each indicator to prioritize certain signals.
<a id="author"></a>
👤 Author
* GitHub: pmonsivaisrivera08
<a id="license"></a>
📜 License


SRC Trading
All rights reserved to the author pmonsivaisrivera08.