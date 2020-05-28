If you are getting the error below:

```{'success': False, 'msg': 'deviceId=null'}```

That might be because Webull has made MFA mandatory after 2020/05/27.

In order to accomplish the MFA challenge, you will need to obtain the mfa first:
```
wb.get_mfa(webull_email) #mobile number should be okay as well.
```
You will then obtain the MFA code (6 digits) through Email or SMS.

Now use that code to login:
```
data = wb.login(webull_email, webull_pass, 'Any Name You Like', '123456') # 6 digit here.
```
`Any Name You Like` can be anything, it will show up under listed devices in your Webull Two Factor Auth in the app.

Once you have completed the MFA login, you should be able to login without MFA codes after that.
But it is strongly recommended that you use the `refreshToken` to update your `accessToken` by calling the `wb.refresh_login()` function when you are about to run the script and record the `refreshToken` and the `accessToken` again so you won't have to face the challenge every time.


