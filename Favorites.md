## Get Favorite Activities
[Get Favorite Activities reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/activity/#get-favorite-activities).

This function will return the list of a user's favorite activities as a JSON string.

Example call:
```php
$favorite = $favorites->get();
```
Example formatted JSON output:
```json
[
   {
      "activityId":19010,
      "description":"",
      "mets":6,
      "name":"Moving ice house (set up/drill holes, etc.)"
   }
]
```
## Add Favorite Activity
[Add Favorite Activity reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/activity/#add-favorite-activity).

This function will return the list of a user's favorite activities as a JSON string.

Example call:
```php
$favorite = $favorites->get();
```
Example formatted JSON output:
```json
[
   {
      "activityId":19010,
      "description":"",
      "mets":6,
      "name":"Moving ice house (set up/drill holes, etc.)"
   }
]
```