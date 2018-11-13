The SDK includes a helper to easily manipulate the users 


## To list all the users of your Lumapps plateform

Obtain the api object using the authentification method explained in [Getting Started](./Getting%20Started) or in [Authentication and connection](./Authentification%20And%20Connect)

```python

from lumapps_api_sdk import user

api = ... # previously obtained
users = user.list(api)

for usr_dict, usr_obj in users:
    print(usr_obj.uid)

```

## To create a user

save a user by providing %email%, %first_name%, %last_name%

```python

from lumapps_api_sdk.user import User

api = ... # previously obtained
usr = User(
    api,
    email="%email%",
    representation ={"firstName":"%first_name%","lastName":"%lastName%"},
)
success, errors = usr.save()
print(success)

```