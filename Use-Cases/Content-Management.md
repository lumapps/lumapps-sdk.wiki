Obtain the api object using the authentification method explained in [Getting Started](./Getting%20Started) or in [Authentication and connection](./Authentification%20And%20Connect)


# Content Listing

```python
contents = api.get_call("content", "list", body={"lang":"en"})
```

# Content details

```python
content = api.get_call("content", "get",uid=5386179638984704)
```

# Content creation

```python
new_content = {"type": "page",
               "template": content[template], # from existing content or template
               "customContentType": content["customContentType"],
               "customer": content["customer"],
               "instance": content["instance"],
               "feedKeys": content["feedKeys"], 
               "publicationDate": content[publicationDate],
               "title": {"en": "created content from api"},
               "slug": {"en": "create-content-from-api"}, # WARNING : unique
               "metadata": [], # if any
           }

new_content_saved = api.get_call("content","save",body=new_content)
```
