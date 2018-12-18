Group in LumApps are named `Feeds` in the api and object definition.
The SDK includes a helper to easily manipulate the groups 


## To list all the feeds of your Lumapps plateform

Obtain the api object using the authentification method explained in [Getting Started](./Getting%20Started) or in [Authentication and connection](./Authentification%20And%20Connect)

```python

from lumapps_api_sdk import group

api = ... # previously obtained
groups = group.list(api)

for grp in groups:
    print(grp)

```

You can also filter by instance 

```python
groups = group.list(api, instance="my_instance")
```

## To create a group synced to a google group email

save a feed by providing %instance_id%, %group_name%, %google_group_email%, %feed_type_id%

```python

from lumapps_api_sdk.group import Group

api = ... # previously obtained
group = Group(
    api,
    instance="%instance_id%",
    name="%group_name%",
    group="%google_group_email%",
    feed_type="%feed_type_id%",
)
success, errors = group.save()
print(success)

```