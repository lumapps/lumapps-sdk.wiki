# Authentication and connection


Follow [LumApps Api documentation](https://api.lumapps.com/docs/start) for clientID authorisation on LumApps

All actions on lumapps are made by a


NB: you can refere to [google-auth](https://google-auth.readthedocs.io/en/latest/) documentation for extend auth capabilities.

# WebAuth

You need a refresh token in order to use this method.


```python
from googleapiclient.discovery import build
from google.oauth2 import service_account
from google.oauth2.credentials import Credentials


CLIENT_ID = 'XXX.apps.googleusercontent.com'
CLIENT_SECRET = 'YYY'
REFRESH_TOKEN = 'ZZZ'

def BuildLumAppService():
    credentials = Credentials(None, {client_id:CLIENT_ID,
                                     client_secret:CLIENT_SECRET,
                                     refresh_token:REFRESH_TOKEN,
                                     access_token:None,
                                     token_uri:'https://accounts.google.com/o/oauth2/token',
                                     })

    service = build('lumsites', 'v1',
                    credentials=credentials,
                    discoveryServiceUrl='https://lumsites.appspot.com/_ah/api/discovery/v1/apis/lumsites/v1/rest')

    return service

```

# Service account with delegation

Service account must have domain wild delegation to use this method.


This example use  google-oauth lib for authentication

```python
from google.oauth2 import service_account
from google.oauth2.credentials import Credentials

scopes = ['https://www.googleapis.com/auth/userinfo.email']

def BuildLumAppService():
    credentials = service_account.Credentials.from_service_account_info(json.load(open('service-account.json')))
    credentials = credentials.with_scopes(self._api_scopes)
    credentials = credentials.with_subject(email)  # create delegation

    service = build('lumsites', 'v1',
                    credentials=credentials,
                    discoveryServiceUrl='https://lumsites.appspot.com/_ah/api/discovery/v1/apis/lumsites/v1/rest')
    return service

```


# Service account without delegation

Ask LumApps Lab to register you service account client id on your customer. This allow the client id to retrieve acces token for any user on your platform.


```python
from httplib2 import Http
from googleapiclient.discovery import build
from oauth2client.service_account import ServiceAccountCredentials


scopes = ['https://www.googleapis.com/auth/userinfo.email']

def BuildLumAppService():
    credentials = service_account.Credentials.from_service_account_info(json.load(open('service-account.json')))
    credentials = credentials.with_scopes(self._api_scopes)
    credentials = credentials.with_subject(email)  # create delegation

    service = build('lumsites', 'v1',
                    credentials=credentials,
                    discoveryServiceUrl='https://lumsites.appspot.com/_ah/api/discovery/v1/apis/lumsites/v1/rest')
    resp = service.user().getToken(customerId=CUSTOMER_ID, email"user@email.com")


    # use the token
    user_credentials = Credentials(resp['accessToken'])

    user_service = build('lumsites', 'v1',
                    credentials=user_credentials,
                    discoveryServiceUrl='https://lumsites.appspot.com/_ah/api/discovery/v1/apis/lumsites/v1/rest')
    return user_service

```

