## OAuth 2.0 
The Google OAuth 2.0 endpoint supports web server applications that use languages and frameworks such as PHP, Java, Python, Ruby, and ASP.NET.

![oauth](https://developers.google.com/accounts/images/webflow.png)

## Exchanging the authorization code for a refresh token
The above method user has to supply information manually by going **user login & consent** phase through browser login page and get authorization code and paste code into the console. 

To download files smoothly and execute automation tests, the reason we choose **Exchanging the authorization code for a refresh token**, The block diagram described below. The flow bit different from than above process, in this user supplies the _authorization code, client_id and client_scret_ in [OAuth playground](https://developers.google.com/oauthplayground/) to get refresh token.

for example
``` Python
client_id = r'your_client_id'
client_secret = r'your_client_secret'
redirect_uri = 'https://your.callback/uri'

# Note that these are Google specific scopes
scope = ['https://www.googleapis.com/auth/userinfo.email',
             'https://www.googleapis.com/auth/userinfo.profile']
oauth = OAuth2Session(client_id, redirect_uri=redirect_uri,
                          scope=scope)
authorization_url, state = oauth.authorization_url(
    'https://accounts.google.com/o/oauth2/auth',
     # access_type and prompt are Google specific extra
     # parameters.
     access_type="offline", prompt="select_account")

print 'Please go to %s and authorize access.' % authorization_url
authorization_response = raw_input('Enter the full callback URL')
```
![refresh_token](https://developers.google.com/identity/protocols/images/oauth2/device/flow.png)

With this method, the authorization like this 

``` Python
def login(access_token=None, refresh_token=None, token_uri='https://www.googleapis.com/oauth2/v4/token', client_id=None, client_secret=None):
    """
    Login into Google drive
    A nice video about how to get refresh token https://www.youtube.com/watch?v=hfWe1gPCnzc
    args:
        access_token: (str) must get it from https://developers.google.com/oauthplayground
        refresh_token: (str) refresh token get it from oauth play ground
        token_uri: (str) oauth token uri
        clien_id: get if from google api console
        client_scrent: get it from google api console
    returns:
        oauth credentials dictionary
    """
    try:
        credentials = google.oauth2.credentials.Credentials(
            access_token,
            refresh_token=refresh_token,
            token_uri=token_uri,
            client_id=client_id,
            client_secret=client_secret)
    except GoogleAuthError as err:
        print("GoogleAuthError: {0}".format(err))
        logger.error(str(err))
    except:
        print("Unexpected error: {0}".format(sys.exc_info()[0]))
        logger.error("Unexpected error: {0}".format(sys.exc_info()[0]))
        raise
    else:
        logger.debug("The login credentials are valid: {0}".format(credentials.valid))
        logger.debug("The credentials are details are: {0}".format(str(credentials.to_json())))
        return credentials
```

> However this method recommended to use on limited-input devices such as game consoles, video cameras, and printers.