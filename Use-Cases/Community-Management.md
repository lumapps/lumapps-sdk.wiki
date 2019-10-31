# Managing communities and posts

## Communities

### Community list

```python
body = {
    "instanceId": "YOUR_INSTANCE_ID", 
    "lang": "fr",
    }

communities = api.get_call(
    "community", "list", body=body
)
```

For more details see [api.lumapps.com](https://api.lumapps.com/docs/community/list)

### Community get

```python
community = api.get_call(
    "community", "get", uid="YOUR_COMMUNITY_ID"
)
community_id = community.get("uid")
```

For more details see [api.lumapps.com](https://api.lumapps.com/docs/community/get)

## Posts

### Post list

```python
body = {
    "contentId": community_id, 
    "lang": "",
    }

posts = api.get_call(
    "community", "post", "search", body=body
)
```

For more details see [api.lumapps.com](https://api.lumapps.com/docs/community/post/search)


### Post get

```python
post = api.get_call(
    "community", "post", "get", uid="YOUR_POST_ID"
)
```

For more details see [api.lumapps.com](https://api.lumapps.com/docs/community/post/get)

### Post save

The variable `post` is a json object described [here](https://api.lumapps.com/docs/output/_schemas/post.html).
You can either construct a new one from scratch:
```python
post = {
    "customer": "YOUR_CUSTOMER_ID",
    "instance": "YOUR_INSTANCE_ID",
    "type": "post",
    "postType": "[DEFAULT|IDEA|QUESTION]",
    "externalKey": "YOUR_COMMUNITY_ID",
    "title": {"fr": "Some post title"},
    "content": {"fr": "Post content, you can use markdown"},
    "publicationDate": publication_date,
    "createdAt": publication_date,
    "startDate": publication_date,
    "version": 1,
}
```

or update properties from one you just got using the api.

```python
post = get_post(...)
post.title = {"fr": "New title"}
```


```python
post = api.get_call(
    "community", "post", "save", body=post
)
```

For more details see [api.lumapps.com](https://api.lumapps.com/docs/community/post/save)

## Comments

### Comment list


```python
with_answers = True #False

comments = api.get_call(
    "comment", "list", content="YOUR_POST_ID", withAnswers=with_answers
)
```

For more details see [api.lumapps.com](https://api.lumapps.com/docs/comment/list)

### Comment get

```python
comment = api.get_call(
    "comment", "get", uid="YOUR_COMMENT_ID"
)
```

For more details see [api.lumapps.com](https://api.lumapps.com/docs/comment/get)

### Comment save

The variable `comment` is a json object described [here](https://api.lumapps.com/docs/output/_schemas/comment.html).
You can either construct a new one from scratch:

```python

comment = {
    "content": "YOUR_POST_ID",
    "customer": "YOUR_CUSTOMER_ID",
    "instance": "YOUR_INSTANCE_ID",
    "text": {
        {"fr": "Comment content, you can use markdown"},
    },
    "publicationDate": publication_date,
    "createdAt": publication_date,
    "startDate": publication_date,
}
```

or update properties from one you just got using the api.

```python
comment = get_comment(...)
comment.title = {"fr": "New title"}
```

comment = api.get_call(
    "comment", "save", body=comment
)

For more details see [api.lumapps.com](https://api.lumapps.com/docs/comment/save)
