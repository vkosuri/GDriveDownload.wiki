## Table of Contents
1. [About Drive API](#abou-drive-api)
2. [OAuth 2.0](#oauth-2.0)
3. [Enable Drive API](#enable-drive-api)
4. [Miscellaneous](#miscellaneous)

## About Drive API
The Drive API working block diagram

![drive-intro](https://developers.google.com/drive/images/drive-intro.png)

See more information about Drive API here https://developers.google.com/drive/api/v3/about-sdk

## OAuth 2.0
The fundamental building blocks to access Google drive is setup [OAuth 2](https://oauth.net/2/) API that will available in Google API Console

### OAuth Grant Types
By getting OAuth Client key you could able to get access to different google docs.

1. [Authorization Code](https://oauth.net/2/grant-types/authorization-code/)
1. [PKCE](https://oauth.net/2/pkce/)
1. [Client Credentials](https://oauth.net/2/grant-types/client-credentials/)
1. [Device Code](https://oauth.net/2/grant-types/device-code/)
1. [Refresh Token](https://oauth.net/2/grant-types/refresh-token/)

## Basic checklist to get OAUTH Client Keys
1. Obtain OAuth 2.0 credentials from the Google API Console. 
1. Obtain an access token from the Google Authorization Server.
1. Examine scopes of access granted by the user.
1. Send the access token to an API.
1. Refresh the access token, if necessary 

**Don't share or place your secrets in any repository.**

## Enable Drive API
To start working the API we should enable Drive API. To enable the Drive API, complete these steps:
* Go to the [Google API Console](https://console.developers.google.com/)
* Select a project.
* In the sidebar on the left, expand APIs & auth and select APIs.
* In the displayed list of available APIs, click the Drive API link and click Enable API.

### Credentials
Google support three types of credentials
1. **API keys** - authenticate for APIs that do not access personal data.
2. **OAuth 2.0 Client IDs** - authenticates with your Google Account. To access google drive choose this method
3. **Service Accounts** - authenticates your application when you do not want to use the login data of your own account (or any real persons account)

Currently, we are handling only two operations through google drive
* [Downloads](https://developers.google.com/drive/api/v3/manage-downloads) and 
* [Serach files](https://developers.google.com/drive/api/v3/search-files)


## References
### OAUTH Playground
To experiment https://developers.google.com/oauthplayground

### google-auth API
Supported API https://google-auth.readthedocs.io/en/latest/index.html

### Drive Service
This service allows scripts to create, find, and modify files and folders in Google Drive. You will get more information from here https://developers.google.com/apps-script/reference/drive

