# Getting the credentials


Follow step 1 in [LumApps Api documentation](https://api.lumapps.com/docs/start) for clientID authorisation on LumApps


# Authentication using the Lumapps API Client with a refresh token


```python
from lumapps_api_client.lib import ApiClient

auth_info = {
"CLIENT_ID" = 'XXX.apps.googleusercontent.com',
"CLIENT_SECRET" = 'YYY',
"REFRESH_TOKEN" = 'ZZZ'
} 
# or
auth_info = "service_account.json content"

api = ApiClient(auth_info=auth_info)

```

# Authentification using Low level Google Service Disovery

Find more in [Authentification with service discovery](./Authentification-With-Service-Discovery)