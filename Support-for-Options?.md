Webull just announced that they released Options yesterday.

```
option_chain = wb.get_options(stock='AAPL')
option_quote = wb.get_option_quote(stock='AAPL', optionId='1017921255')
result = wb.place_order_option(optionId='1017921255', lmtPrice='1', action='BUY', orderType='LMT', enforce='GTC', quant=1)
print(result)
```

Option Notice

```
Dear user,



Thank you for being part of Webull. The beta version of our Options Trading is here! To begin, please follow the instructions listed below:



>Update your app to version to 5.9.0 or above. 
>Go to the Home tab.
>Tap on the "More" button.
>Tap on the "Options Trading" button.
>Apply for options trading.
>Wait a couple minutes for approval.



Once approved, you will be able to start Options Trading. As a thank you, we will be giving you one-month complimentary OPRA* real-time quotes. 



Continue to receive OPRA quotes by trading options at least ONCE every 30-day.



*OPRA provides national consolidated options last sale and quotation information.



Please be aware that cash accounts approved for only level 1 option trading strategies will not have the capabilities to trade options as covered call, cash-secured puts, and buy-writes are not fully operational yet.  For margin accounts with level 1 approval, cash covered calls and cash secured puts are available at the moment. Margin accounts and cash accounts approved for level 2 can purchase long calls and long puts.  



Feel free to contact us via the help center if you have any questions.



Sincerely,
The Webull Team
```