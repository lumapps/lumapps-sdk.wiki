# Group creation


Group in LumApps are named `Feeds` in the api and object definition.

## To create a group synced to a google group email

save a feed with the following informations.

```json
{
    "group": "%group_email%",
    "name": "%group_name%",
    "instance": "%instance_id%",
    "customer": "%customer_id%",
    "type": "%feed_type_id%"
}
```

