Hi, it's Rose again. I come back with a new project utilizing Plotly - an open-source graphing library in Python to create interactive dashboards for the top 10 fast food companies.

The fast food industry represents one of the most dynamic sectors in the stock market, with companies ranging from global giants like McDonald's to innovative newcomers like Luckin Coffee. In this project, you'll create an interactive line chart to visualize historical stock prices for 10 major fast-food companies. Building interactive dashboards is a critical skill in modern business, as these tools help analysts, portfolio managers, and executives make informed, data-driven decisions.

## Dataset Summary

Your primary dataset, `companies.csv`, contains historical stock market data from Yahoo Finance. This dataset captures daily trading activity from major players across the fast food sector. It includes stock data from these industry leaders:

| Ticker | Company | Description |
|--------|---------|-------------|
| **BRK-A** | Berkshire Hathaway Inc. | Financial conglomerate with major fast food investments |
| **DNUT** | Krispy Kreme, Inc. | Specialty donut and coffee retailer |
| **DPZ** | Domino's Pizza, Inc. | Global pizza delivery leader |
| **LKNCY** | Luckin Coffee Inc. | Chinese coffee chain competitor |
| **MCD** | McDonald's Corporation | World's largest fast food restaurant chain |
| **PZZA** | Papa John's International | Pizza delivery and takeout specialist |
| **QSR** | Restaurant Brands International | Parent of Burger King, Tim Hortons, and Popeyes |
| **SBUX** | Starbucks Corporation | Global coffeehouse chain |
| **WEN** | The Wendy's Company | Premium burger restaurant chain |
| **YUM** | Yum! Brands, Inc. | Parent of KFC, Taco Bell, and Pizza Hut |

**Note:** A ticker is a unique stock symbol used to identify companies on exchanges (e.g., "MCD" for McDonald's, "SBUX" for Starbucks).

## Data Structure

`companies.csv`
| Column | Description |
|--------|-------------|
| `date` | Trading date |
| `open` | Opening price for the trading session |
| `high` | Highest price during the day |
| `low` | Lowest price during the day |
| `close` | Closing price at market close |
| `adj_close` | Price adjusted for dividends and stock splits |
| `volume` | Number of shares traded |
| `company_ticker` | Company stock symbol identifier |

## Tools Used
1. Python (pandas, numpy, plotly): Clean and analyze the dataset, create interactive dashboards.
2. Jupyter Notebooks: The tool I used to run my Python scripts which let me easily include my notes and analysis.
3. Visual Studio Code: My go-to for executing my Python scripts.
4. Git & GitHub: Essential for version control and sharing my Python code and analysis, ensuring collaboration and project tracking.

## Insights:

# 1. Interactive dashboard

<img width="607" height="450" alt="newplot" src="https://github.com/user-attachments/assets/057bb912-a701-43c0-b046-b4d33ecabbdd" />

# 2. Descriptive statistics

<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>count</th>
      <th>mean</th>
      <th>std</th>
      <th>min</th>
      <th>25%</th>
      <th>50%</th>
      <th>75%</th>
      <th>max</th>
    </tr>
    <tr>
      <th>company_ticker</th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>BRK-A</th>
      <td>1258.0</td>
      <td>399407.764706</td>
      <td>84419.712004</td>
      <td>240000.000000</td>
      <td>316328.250000</td>
      <td>416122.000000</td>
      <td>468625.000000</td>
      <td>563073.000000</td>
    </tr>
    <tr>
      <th>DNUT</th>
      <td>629.0</td>
      <td>14.149062</td>
      <td>1.513947</td>
      <td>10.320000</td>
      <td>13.100000</td>
      <td>14.260000</td>
      <td>15.020000</td>
      <td>21.000000</td>
    </tr>
    <tr>
      <th>DPZ</th>
      <td>1258.0</td>
      <td>364.143068</td>
      <td>74.104062</td>
      <td>222.449997</td>
      <td>305.420006</td>
      <td>371.529999</td>
      <td>398.257492</td>
      <td>564.330017</td>
    </tr>
    <tr>
      <th>LKNCY</th>
      <td>1164.0</td>
      <td>16.959461</td>
      <td>10.242933</td>
      <td>1.380000</td>
      <td>8.700000</td>
      <td>14.970000</td>
      <td>24.317501</td>
      <td>50.020000</td>
    </tr>
    <tr>
      <th>MCD</th>
      <td>1258.0</td>
      <td>233.196590</td>
      <td>34.159286</td>
      <td>137.100006</td>
      <td>208.092495</td>
      <td>233.880005</td>
      <td>260.655006</td>
      <td>298.410004</td>
    </tr>
    <tr>
      <th>PZZA</th>
      <td>1258.0</td>
      <td>80.967989</td>
      <td>23.322403</td>
      <td>35.549999</td>
      <td>64.947502</td>
      <td>80.720001</td>
      <td>94.022499</td>
      <td>140.009995</td>
    </tr>
    <tr>
      <th>QSR</th>
      <td>1258.0</td>
      <td>62.488466</td>
      <td>7.606728</td>
      <td>28.250000</td>
      <td>57.490002</td>
      <td>63.174999</td>
      <td>67.250000</td>
      <td>78.480003</td>
    </tr>
    <tr>
      <th>SBUX</th>
      <td>1258.0</td>
      <td>92.943657</td>
      <td>14.314046</td>
      <td>56.330002</td>
      <td>82.497503</td>
      <td>92.689999</td>
      <td>104.300003</td>
      <td>126.059998</td>
    </tr>
    <tr>
      <th>WEN</th>
      <td>1258.0</td>
      <td>20.881789</td>
      <td>2.051083</td>
      <td>7.470000</td>
      <td>19.625000</td>
      <td>21.330000</td>
      <td>22.299999</td>
      <td>28.870001</td>
    </tr>
    <tr>
      <th>YUM</th>
      <td>1258.0</td>
      <td>113.269491</td>
      <td>15.409837</td>
      <td>56.520000</td>
      <td>101.652500</td>
      <td>115.700001</td>
      <td>126.017500</td>
      <td>142.899994</td>
    </tr>
  </tbody>
</table>
</div>

- High-price, high-volatility stocks: BRK-A, DPZ → good for growth-focused investors, but higher risk per share.
- Moderate-price, stable stocks: MCD, QSR, SBUX → relatively safe with steady growth.
- Low-price, low-volatility stocks: DNUT, WEN → may suit small-cap or short-term traders.
- Price distribution can guide investment strategy: narrow interquartile ranges indicate stability; wide ranges indicate more uncertainty.

# 3. Volatility vs Total Growth

<img width="607" height="450" alt="newplot2" src="https://github.com/user-attachments/assets/4727b535-d8f5-4e52-9b74-1bbf9a12a711" />


- Companies like DPZ and YUM show moderate volatility with strong growth — relatively efficient performers.
- Highly volatile companies may offer higher potential returns but carry more risk.

# 4. Correlation between companies

Corr is a symmetric matrix where each cell shows the correlation between two companies.
Values range from -1 to 1:
* 1: perfectly positively correlated (move in the same direction)
* 0: no correlation
* -1: perfectly negatively correlated (move in opposite directions)
 
<img width="607" height="450" alt="newplot3" src="https://github.com/user-attachments/assets/3be5baad-f9f5-4e57-a328-cb3c4fb128c9" />

The heatmap above shows the correlation of daily returns between all companies in the dataset. Companies in the same sector, particularly fast-food chains like MCD, YUM, PZZA, and QSR, exhibit high positive correlations (around 0.6–0.8), meaning they generally move together in response to market trends. In contrast, stocks like BRK-A and smaller companies such as DNUT and LKNCY show lower or moderate correlations with others, reflecting differences in industry and trading behavior. These correlations have important implications for portfolio construction: holding highly correlated stocks offers limited diversification, while combining low-correlation stocks can reduce overall risk. Understanding these relationships helps investors balance growth and risk, make informed diversification decisions, and manage portfolio volatility more effectively.

## Challenges I Faced
- Handling different scales (volatility vs growth) in a single plot — solved using dual axes or scaling.
- Balancing interactivity and clarity in Plotly for multiple companies.
- Deciding which metrics best capture risk and return for comparative analysis.

## Conclusion
- Volatility and growth provide a clear framework to assess stock performance.
- Correlation analysis highlights how companies within the same sector often move together, informing diversification strategies.
- Interactive visualizations allow stakeholders to quickly identify efficient performers — those with high growth and moderate risk.

The project lays a foundation for forecasting future trends and enhancing portfolio analysis with additional features such as market indices or macroeconomic variables.
