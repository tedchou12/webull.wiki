This is the updated version for the image verification workaround. 

**WHEN USING THIS METHOD, IGNORE METHOD 1**

1. Visit https://app.webull.com/.
2. Click on the "trade" tab in the top menu. It should open up a new page.
3. Login from this new page. You should see an image verification and may need to verify with a phone number.
4. Open "Inspector", go to "Network". You should refresh the page once you are done logging in.
5. You can find your Access Token and Refresh Token in any of the network packages. Just click on one and look for this:

![image](https://user-images.githubusercontent.com/55333717/210158585-88932ab4-45f6-4bbe-af57-aeec91dd008e.png)

To manually set the did every time, you can do this:

```
wb = webull()

wb._did = "whatever the did is should be tons of random letters an numbers but should be in hex"

wb.login(email, pw)

wb.get_trade_token(code)
```

After this, you should be able to access your account via this API. If you would like to manually set your did, you can run this:

```
wb = webull()

wb._set_did("whatever the did is should be tons of random letters an numbers but should be in hex")
```
This will generate a did file and save it in your project.


You do not need to use the "access token" things. I repeat, COMPLETELY IGNORE METHOD 1!!!