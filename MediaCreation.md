# Media creation

```python
import httplib2
import requests
import json
from googleapiclient.discovery import build
from oauth2client.client import OAuth2Credentials

CLIENT_ID = ''
CLIENT_SECRET = ''
REFRESH_TOKEN = ''

credentials = OAuth2Credentials(client_id=CLIENT_ID,
                                client_secret=CLIENT_SECRET,
                                refresh_token=REFRESH_TOKEN,
                                access_token=None,
                                token_expiry=None,
                                token_uri='https://accounts.google.com/o/oauth2/token',
                                user_agent=None)

http = httplib2.Http()
http = credentials.authorize(http)
accessTokenInfo = credentials.get_access_token(http)

service = build('lumsites', 'v1', http=http,
                discoveryServiceUrl='https://lumsites.appspot.com/_ah/api/discovery/v1/apis/lumsites/v1/rest')

# Get the current user
currentUser = service.user().get().execute()
print 'Current user email: %s' % currentUser.get('email')

# Get a valid upload URL to upload our file
uploadUrl = service.file().uploadUrl().execute()

# Then, upload the file thanks to the new upload url
uploadUrl = uploadUrl.get('uploadUrl')
# Chosse the file to upload. Mimetype is mandatory
uploadFile = {'file': ('My image.png', open('lumapps.png', 'rb'), 'image/png')}
# Get the access token to authenticate the post request
accessToken = http.request.credentials.access_token
# Update the post request headers to authenticate the call
headers = {'Authorization': 'Bearer %s' % accessToken}

print 'Headers ready, upload url ready, file ready.. let\'s start the upload!'
uploadedFile = requests.post(uploadUrl, data={}, files=uploadFile, headers=headers)
uploadedFile = uploadedFile.json()

print 'File is now uploaded!'

# If you want to get your customer ID, open the javascript console in your web browser and type "CUSTOMER.id"
CUSTOMER_ID = '5769928858664960'
# If you want to get your instance ID, open the javascript console in your web browser and type "INSTANCE.id"
INSTANCE_ID = '6325588397129728'

# We have now all the informations to save the media!
# Just have to respect the model and create the media as an object
mediaObject = {
    'instance': INSTANCE_ID,
    'customer': CUSTOMER_ID,
    'name': { 'en': 'My incredible image' },
    'content': [{
        'lang': 'en',
        'name': 'My Media Name',
        'ext': uploadedFile.get('ext'),
        'height': uploadedFile.get('height'),
        'width': uploadedFile.get('width'),
        'mimeType': uploadedFile.get('mimeType'),
        'size': uploadedFile.get('fileSize'),
        'type': uploadedFile.get('type'),
        'url': uploadedFile.get('url'),
        'value': uploadedFile.get('blobKey'),
    }]
}

# Create the Media using the API
response = service.media().save(body=mediaObject).execute()

print response
```