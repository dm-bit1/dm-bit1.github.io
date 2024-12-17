---
title: "Time Series Forecasting"
excerpt: "This project used machine learning to predict stock prices for the Netflix stock and created visualizations of the results. It also shows visualiations of the historical stock price data for the Netflix stock in 2023. The historical price data was collected from the Yahoo Fiance API using Python and the data was wrangled using Pandas. The first screenshot shows a Yahoo style candlestick chart of the Netflix stock price for the year 2023. The second screenshot shows a chart with the predicted stock prices that from complex machine learning in Python's PyTorch with an LSTM model. The model was trained with 80% of the stock's open prices. This was intentional to prevent overfitting as it was the actual prices represented by the blue line in the plotthat the model tried to predict. I.e. Close prices. The model was tested with the later 20% of the prices. You can see the green line that shows the test prices which were produced by the model and the blue line that shows the actual prices to get a sense of the model's accuracy.
<br/><img src='/images/stock_price.PNG'> <br/><img src='/images/NFLX.PNG'>"
collection: portfolio
---

This source code is in the link provided "https://github.com/dm-bit1/Time_Series_Forecasting".

[<i class="fab fa-github" style="color: #00008B;"></i> GitHub](https://github.com/dm-bit1/Time_Series_Forecasting)

This project takes a deep look into applied machine learning. The programming part involved using an LSTM regression model in PyTorch for machine learning predictions. This project also includes a few different things as it relates to stock price data. First, the code included custom visualizations of stock prices for the Netflix stock in 2023. This was accomplished by getting the stock price data from the Yahoo Fiance API and wrangling the data using Pandas. Then, I used Python's MPL Finance to create visualizations as it had a lot of really nice candlestick charts that can be easily viewed in the Jupyer Notebook file. Second, the code used machine learning techniques to predict stock prices. This is known as a regression task. And, the results were plotted against the actual price data to check for accuracy. This was accomplished by creating visualizations using Python's Matplotlib.
