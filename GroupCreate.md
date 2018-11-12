# Group creation


Group in LumApps are named `Feeds` in the api and object definition.
The SDK includes a helper to easily manipulate the groups 


## To list all the feeds of your Lumapps plateform

Obtain the api object using the authentification method explained in [Getting Started](./GettingStarted) or in [Authentication and connection](./AuthAndConnect)

```python

from lumapps_api_sdk import group

api = ... # previously obtained
groups = group.list(api)

for grp in groups:
    print(grp)

```


## To create a group synced to a google group email

save a feed with the following informations.

```python

from lumapps_api_sdk.group import Group

api = ... # previously obtained
group=Group.new(api, instance="%instance_id%", name="%group_name%", group="%google_group_email%",  type= "%feed_type_id%")
success, errors = group.save()
print(success)

```

