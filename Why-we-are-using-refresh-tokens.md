## OAuth 2.0 
The Google OAuth 2.0 endpoint supports web server applications that use languages and frameworks such as PHP, Java, Python, Ruby, and ASP.NET.

![oauth](https://developers.google.com/accounts/images/webflow.png)

## Exchanging the authorization code for a refresh token
The above method user has to go **user login & consent** through browser and login page by supplying his google account credentials and get authorization code and paste code into the console. 

To download files smoothly and execute automation tests, the reason we choose **Exchanging the authorization code for a refresh token**, The block diagram described below. The flow bit different from than above process, in this user supplies the _authorization code, client_id and client_scret_ in [OAuth playground](https://developers.google.com/oauthplayground/) to get refresh token.

![refresh_token](https://developers.google.com/identity/protocols/images/oauth2/device/flow.png)

> However this method recommended to use on limited-input devices such as game consoles, video cameras, and printers.