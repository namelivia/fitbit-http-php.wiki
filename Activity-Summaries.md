## Get Daily Activity Summary
[Get Daily Activity Summary endpoint reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/activity/#get-daily-activity-summary).

This function takes a [Carbon](https://carbon.nesbot.com/) date input parameter returns a JSON string containing a summary and list of a user's activities and activity log entries for a given day.

Example call:
```php
$daily = $fitbit->activities()->activity()->getDailySummary(Carbon::yesterday());
```
Example formatted JSON output:
```json
{
   "activities":[

   ],
   "goals":{
      "activeMinutes":30,
      "caloriesOut":2704,
      "distance":8.05,
      "floors":10,
      "steps":8000
   },
   "summary":{
      "activeScore":-1,
      "activityCalories":2098,
      "caloriesBMR":1604,
      "caloriesOut":3449,
      "distances":[
         {
            "activity":"total",
            "distance":13.12
         },
         {
            "activity":"tracker",
            "distance":13.12
         },
         {
            "activity":"loggedActivities",
            "distance":0
         },
         {
            "activity":"veryActive",
            "distance":10.09
         },
         {
            "activity":"moderatelyActive",
            "distance":1.04
         },
         {
            "activity":"lightlyActive",
            "distance":1.99
         },
         {
            "activity":"sedentaryActive",
            "distance":0
         }
      ],
      "elevation":164.59,
      "fairlyActiveMinutes":46,
      "floors":54,
      "heartRateZones":[
         {
            "caloriesOut":1833.35779,
            "max":94,
            "min":30,
            "minutes":1165,
            "name":"Fuera del intervalo"
         },
         {
            "caloriesOut":1503.07927,
            "max":132,
            "min":94,
            "minutes":208,
            "name":"Quema de grasas"
         },
         {
            "caloriesOut":39.22336,
            "max":160,
            "min":132,
            "minutes":4,
            "name":"Zona cardio"
         },
         {
            "caloriesOut":0,
            "max":220,
            "min":160,
            "minutes":0,
            "name":"Zona máxima"
         }
      ],
      "lightlyActiveMinutes":158,
      "marginalCalories":1410,
      "restingHeartRate":51,
      "sedentaryMinutes":686,
      "steps":18070,
      "veryActiveMinutes":154
   }
}
```
## Get Lifetime stats
[Get Lifetime Stats endpoint reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/activity/#get-lifetime-stats).

This function returns a JSON string containing the user's activity statistic. Activity statistics includes Lifetime and Best achievement values from the My Achievements tile on the website dashboard. Response contains both statistics from the tracker device and total numbers including tracker data and manual activity log entries as seen on the Fitbit website dashboard.

Example call:
```php
$lifeTimeStats = $fitbit->activities()->activity()->getLifetimeStats();
```
Example formatted JSON output:
```json
{
   "best":{
      "total":{
         "distance":{
            "date":"2019-03-30",
            "value":16.96703
         },
         "floors":{
            "date":"2019-03-24",
            "value":57.00000008664
         },
         "steps":{
            "date":"2019-03-30",
            "value":23115
         }
      },
      "tracker":{
         "distance":{
            "date":"2019-03-30",
            "value":16.96703
         },
         "floors":{
            "date":"2019-03-24",
            "value":57.00000008664
         },
         "steps":{
            "date":"2019-03-30",
            "value":23115
         }
      }
   },
   "lifetime":{
      "total":{
         "activeScore":-1,
         "caloriesOut":-1,
         "distance":2053.37,
         "floors":7063,
         "steps":2794876
      },
      "tracker":{
         "activeScore":-1,
         "caloriesOut":-1,
         "distance":2053.37,
         "floors":7063,
         "steps":2794876
      }
   }
}
```