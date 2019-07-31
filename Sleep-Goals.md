## Get Sleep Goals
[Get Sleep Goals reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/sleep/#get-sleep-goal).

This function will return a JSON string containing a user's current sleep goals.

Example call:
```php
$goals = $fitbit->sleepLogs()->goals()->get();
```
Example formatted JSON output:
```json
{
   "consistency":{
      "awakeRestlessPercentage":0.07212970642119872,
      "flowId":3,
      "recommendedSleepGoal":510,
      "typicalDuration":487,
      "typicalWakeupTime":"08:07"
   },
   "goal":{
      "minDuration":480,
      "updatedOn":"2019-07-31T17:19:44.616Z"
   }
}
```
## Update Sleep Goals
[Update Sleep Goals reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/activity/#update-activity-goals).

This function will receive a the number of minutes sleeping to be set as goal and creates or updates a user's sleep goal, then it will return the goals a JSON string.

Example call:
```php
$updated = $fitbit->sleepLogs()->goals()->update(480);
```
Example formatted JSON output:
```json
{
   "goal":{
      "minDuration":480,
      "updatedOn":"2019-07-31T17:20:32.568Z"
   }
}
```