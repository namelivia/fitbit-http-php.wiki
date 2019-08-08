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
   "activities-heart":[
      {
         "dateTime":"2019-07-22",
         "value":{
            "customHeartRateZones":[

            ],
            "heartRateZones":[
               {
                  "caloriesOut":2040.86878,
                  "max":94,
                  "min":30,
                  "minutes":1297,
                  "name":"Out of Range"
               },
               {
                  "caloriesOut":0,
                  "max":220,
                  "min":160,
                  "minutes":0,
                  "name":"Peak"
               }
            ],
            "restingHeartRate":49
         }
      },
      {
         "dateTime":"2019-07-28",
         "value":{
            "customHeartRateZones":[

            ],
            "heartRateZones":[
               {
                  "caloriesOut":2279.51402,
                  "max":94,
                  "min":30,
                  "minutes":1197,
                  "name":"Out of Range"
               },
               {
                  "caloriesOut":0,
                  "max":220,
                  "min":160,
                  "minutes":0,
                  "name":"Peak"
               }
            ],
            "restingHeartRate":48
         }
      }
   ]
}
```