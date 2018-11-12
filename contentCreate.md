# Content Create

```python

contents = api.get_call(content, list, body={lang:en}) # service.content().list()


# get content
content = service.content().get()(uid=5386179638984704).execute()

new_content = {type: page,
               template: content[template], # from existing content or template
               customContentType: content["customContentType"],
               customer: content["customer"],
               instance: content["instance"],
               feedKeys: content["feedKeys"], # vivible by, get , use feed().list
               publicationDate: content[publicationDate],
               title: {en: "created content from api"},
               slug: {en: "create-content-from-api"}, # WARNING : unique
               metadata: [], # if any
           }

new_content_saved = api.content().save(body=new_content).execute()
```
