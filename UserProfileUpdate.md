# User profile update


```python
import httplib2
import requests
import json
from googleapiclient.discovery import build
from oauth2client.client import OAuth2Credentials

CLIENT_ID = 'XXX.apps.googleusercontent.com'
CLIENT_SECRET = 'YYY'
REFRESH_TOKEN = 'ZZZ'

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

# If you want to get your customer ID, open the javascript console in your web browser and type "CUSTOMER.id"
CUSTOMER_ID = 'XXX'
# If you want to get your instance ID, open the javascript console in your web browser and type "INSTANCE.id"
INSTANCE_ID = 'YYY'

# User directory ID. This ID is available also in the javascript console. You can type: "USER_DIRECTORIES".
# It isn't an object, it's an array of objects. You can compare the objects to retrieve your user directory.
USER_DIRECTORY_ID = 'ZZZ'
USER_TO_UPDATE_EMAIL = 'florian@lumapps.com'

# Get the user we want to update
userToUpdate = service.user().directory().get(email=USER_TO_UPDATE_EMAIL, contentId=USER_DIRECTORY_ID).execute()
print 'User to update email: %s' % userToUpdate.get('email')

# To update custom user directory field, we have to update the values stored in the "customProfile" field.
# Check your user user_directory custom fields by looking into the user_directory object.
# The fields are stored in the user_directory.template.components. Components is an array of fields
# To modify them, get the "uid" you want and proceed like so.
customProfileFieldToEdit1 = '1a3227d9-fa9b-4019-abf0-3525334e655f'

userToUpdate['customProfile'][customProfileFieldToEdit1] = '1990-08-15'

# To save a user in a user directory, you must add the user_directory ID in the user params.
userToUpdate['contentId'] = USER_DIRECTORY_ID

# Then simply save the user
response = service.user().directory().save(body=userToUpdate).execute()

print response['customProfile']
```