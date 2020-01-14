# Getting the credentials


Follow step 1 in [LumApps Api documentation](https://api.lumapps.com/docs/start) for clientID authorization on LumApps


# Authentication using the Lumapps API Client with a refresh token


```python
from lumapps import client

auth_info = {
"CLIENT_ID": 'XXX.apps.googleusercontent.com',
"CLIENT_SECRET": 'YYY',
"REFRESH_TOKEN": 'ZZZ'
}
# or
auth_info = "a service_account.json content"

api = client.ApiClient(auth_info=auth_info)
```
You may need to set the base url depending on which environment you are :

```python
api_info = {"base_url": "https://sites-ms.lumapps.com"}) 

api = client(
    auth_info=auth_info, 
    api_info=api_info)
```

# Authentication using Low level Google Service Disovery

Find more in [Authentication with service discovery](./Authentication-With-Service-Discovery)