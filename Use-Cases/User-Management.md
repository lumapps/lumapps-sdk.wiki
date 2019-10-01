The SDK includes a helper to easily manipulate the users 


## To list all the users of your Lumapps plateform

Obtain the api object using the Authentication method explained in [Getting Started](./Getting%20Started) or in [Authentication and connection](./Authentication%20And%20Connect)

```python

from lumapps_api_sdk import user

api = ... # previously obtained
users = api.get_call("user", "list")

for user in users:
    print(user.get("uid))

```

## To create a user

Save a user by providing %email%, %first_name%, %last_name%

```python

api = ... # previously obtained
user ={
    "email": %email%,
    "firstName": %first_name%,
    "lastName": %last_name%,
    "accountType": "<external|google|microsoft>"
}
saved_user = api.get_call("user", "save", body=user)
saved_user_id, saved_user_name = saved_user.get("id"), saved_user.get("fullName")
print("User {} [{}] saved".format(saved_user_name, saved_user_id))

```