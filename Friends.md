## Get Friends
[Get Friends reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/friends/#get-friends).

This function will return a JSON encoded list with the users friends.

Example call:
```php
$friends = $fitbit->friends()->friends()->get();
```
Example formatted JSON output:
```json


{
 "data": [
   {
     "type": "person",
     "id": "1236K9",
     "attributes": {
       "avatar": "https://static0.fitbit.com/images/profile/defaultProfile_150.png",
       "child": false,
       "friend": true,
       "name": "Nick"
     }
   },
  {
     "type": "person",
     "id": "GGNJL9",
     "attributes": {
       "avatar": "https://static0.fitbit.com/images/profile/defaultProfile_150.png",
       "child": false,
       "friend": true,
       "name": "Alan"
     }
   }
 ]
}
```