## Browse Activity Types
[Browse Activity Types endpoint reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/activity/#browse-activity-types).

This function will return a JSON string containing a tree of all valid Fitbit public activities from the activities catalog as well as private custom activities the user created in the format requested. If the activity has levels, also get a list of activity level details.

Typically, an applications retrieve the complete list of activities once at startup to cache and show in the UI later.

Example call:
```php
$activityTypes = $fitbit->activities()->activityTypes()->browse();
```
Example formatted JSON output:

> `categories` array abbreviated, just including the first and last elements.

> `activities` array abbreviated, just including the first and last elements.
```json
{
   "categories":[
      {
         "activities":[
          
            {
               "accessLevel":"PUBLIC",
               "hasSpeed":false,
               "id":3015,
               "mets":6.5,
               "name":"Aerobic, general"
            }
            {
               "accessLevel":"PUBLIC",
               "hasSpeed":false,
               "id":56001,
               "mets":5.5,
               "name":"Zumba"
            }
         ],
         "id":0,
         "name":"Dancing"
      },
      {
         "activities":[
            {
               "accessLevel":"PUBLIC",
               "hasSpeed":false,
               "id":52001,
               "mets":4.300000190734863,
               "name":"Yoga"
            },
            {
               "accessLevel":"PUBLIC",
               "hasSpeed":false,
               "id":52005,
               "mets":7.300000190734863,
               "name":"Yoga, Vinyasa"
            }
         ],
         "id":31,
         "name":"Yoga"
      },
      {
         "activities":[
            {
               "accessLevel":"PRIVATE",
               "hasSpeed":false,
               "id":43261556,
               "mets":-1,
               "name":"TestActivity"
            }
         ],
         "id":34,
         "name":"Custom"
      }
   ]
}
```
## Get Activity Type
[Get Activity Type endpoint reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/activity/#get-activity-type).

This function takes an activity id integer and will return the details of that specific activity in the Fitbit activities database as a JSON string. If activity has levels, also returns a list of activity level details.

Example call:
```php
$activityType = $fitbit->activities()->activityTypes()->get(19010);
```
Example formatted JSON output:
```json
{
   "activity":{
      "accessLevel":"PUBLIC",
      "hasSpeed":false,
      "id":19010,
      "mets":6,
      "name":"Moving ice house (set up/drill holes, etc.)"
   }
}
```
## Get Frequent Activities
[Get Frequent Activities endpoint reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/activity/#get-frequent-activities).

This function will return a JSON string contaning a list of a user's frequent activities. A frequent activity record contains the distance and duration values recorded the last time the activity was logged. The record retrieved can be used to log the activity via the Log Activity endpoint with the same or adjusted values for distance and duration.

Example call:
```php
$frequent = $fitbit->activities()->activityTypes()->frequent();
```
Example formatted JSON output:
```json
[
   {
      "activityId":90013,
      "calories":0,
      "description":"Walking less than 2 mph, strolling very slowly",
      "distance":0,
      "duration":2776000,
      "name":"Walk"
   },
   {
      "activityId":15000,
      "calories":0,
      "description":"",
      "distance":0,
      "duration":9120000,
      "name":"Sport"
   },
   {
      "activityId":43261556,
      "calories":200,
      "description":"",
      "distance":0,
      "duration":0,
      "name":"TestActivity"
   },
   {
      "activityId":1071,
      "calories":0,
      "description":"",
      "distance":0,
      "duration":1629000,
      "name":"Outdoor Bike"
   },
   {
      "activityId":3001,
      "calories":0,
      "description":"",
      "distance":0,
      "duration":1046000,
      "name":"Aerobic Workout"
   }
]
```
## Get Recent Activity Types
[Get Recent Activity Types reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/activity/#get-recent-activity-types).

This function will return a JSON string contaning a list of a user's recent activities types logged with some details of the last activity log of that type. The record retrieved can be used to log the activity via the Log Activity endpoint with the same or adjusted values for distance and duration.

Example call:
```php
$recent = $fitbit->activities()->activityTypes()->recent();
```
Example formatted JSON output:
```json
[
   {
      "activityId":90013,
      "calories":0,
      "description":"Walking less than 2 mph, strolling very slowly",
      "distance":0,
      "duration":2776000,
      "name":"Walk"
   },
   {
      "activityId":43261556,
      "calories":200,
      "description":"",
      "distance":0,
      "duration":0,
      "name":"TestActivity"
   },
   {
      "activityId":15000,
      "calories":0,
      "description":"",
      "distance":0,
      "duration":9120000,
      "name":"Sport"
   },
   {
      "activityId":3001,
      "calories":0,
      "description":"",
      "distance":0,
      "duration":1046000,
      "name":"Aerobic Workout"
   },
   {
      "activityId":1071,
      "calories":0,
      "description":"",
      "distance":0,
      "duration":1629000,
      "name":"Outdoor Bike"
   }
]
```