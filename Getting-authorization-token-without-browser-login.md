The authorization process utilizes two authorization server endpoints https://tools.ietf.org/html/rfc6749#section-3

* Authorization endpoint - used by the client to obtain authorization from the resource owner via user-agent redirection.

* Token endpoint - used by the client to exchange an authorization grant for an access token, typically with client authentication.

As well as one client endpoint:

* Redirection endpoint - used by the authorization server to return responses containing authorization credentials to the client via the resource owner user-agent.

Not every authorization grant type utilizes both endpoints. Extension grant types MAY define additional endpoints as needed.

## Authorization endpoint

Used by the client to obtain authorization from the resource owner via user-agent redirection.

![oauth](https://developers.google.com/accounts/images/webflow.png)

Through API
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
## Token endpoint
https://tools.ietf.org/html/rfc6749#section-3.2

Used by the client to exchange an authorization grant for an access token, typically with client authentication.

We are using [OAuth playground](https://developers.google.com/oauthplayground/) and supply the  client_id and client_scret_ in [OAuth playground](https://developers.google.com/oauthplayground/) after getting authorization token click on **Exchange authorization code for token** which returns **access token and refresh token**

A nice video about this topic https://www.youtube.com/watch?v=hfWe1gPCnzc

With this method, The login process will change we have to supply mandatory parameters _access_token, refresh_token, client_serect, client_id and token_uri_ to refresh token.

``` Python
import google.oauth2.credentials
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

## Refresh Token

The access token will expire **every hour**, instead every hour use have to go through 5 steps process instead we generate refresh token, by using refresh token user can generate **access token**. The below diagram explains the process https://tools.ietf.org/html/rfc6749#section-1.5

``` 
  +--------+                                           +---------------+
  |        |--(A)------- Authorization Grant --------->|               |
  |        |                                           |               |
  |        |<-(B)----------- Access Token -------------|               |
  |        |               & Refresh Token             |               |
  |        |                                           |               |
  |        |                            +----------+   |               |
  |        |--(C)---- Access Token ---->|          |   |               |
  |        |                            |          |   |               |
  |        |<-(D)- Protected Resource --| Resource |   | Authorization |
  | Client |                            |  Server  |   |     Server    |
  |        |--(E)---- Access Token ---->|          |   |               |
  |        |                            |          |   |               |
  |        |<-(F)- Invalid Token Error -|          |   |               |
  |        |                            +----------+   |               |
  |        |                                           |               |
  |        |--(G)----------- Refresh Token ----------->|               |
  |        |                                           |               |
  |        |<-(H)----------- Access Token -------------|               |
  +--------+           & Optional Refresh Token        +---------------
```