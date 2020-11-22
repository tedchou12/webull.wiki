Many have asked me about using Webull for realtime stock prices/quotes. Actually, I don't use webull for realtime price/quote myself.

I recommend websites like: http://iexcloud.io/ to provide price/quote data. My recommendation is to pull off stock prices from iexcloud to analyze first and if your algorithm generates a buy/sell signal then call the webull order for buy/sell.

1. Webull's stock data is not THAT realtime. Webull's stock price is not as realtime as you think, is definitely not better than those services that specializes in offer realtime data. If you are looking for a free data, why not just use iexcloud since they allow you to get multiple stock prices per call as well. If you are looking for good quality data, you might be better off paying for the data. (We believe in the market theory right?)

2. Webull's APIs are not official, if you call it relatively often, may be dozen calls a seconds, your account might be disabled or worse, the API itself might be disabled. I think having automated trading on Webull is amazing and I cannot conceive a world without it.

In general, if you are just an average trader like me, having algorithms that have quick turnovers will either make you money very quickly or lose your money very quickly. Since we cannot compete with institutional trader and HFT, you should look to develop stable/long-term strategies. Although I am not a professional trader, I have read few dozens of books on various trading techniques. Lastly, please trade at your own risks, good luck!