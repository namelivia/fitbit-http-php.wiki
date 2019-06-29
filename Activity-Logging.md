## Log Activity
[Log Activity reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/activity/#log-activity).

This function will receive a [Log](https://github.com/namelivia/fitbit-http-php/wiki/Activity-Logging#log) instance and will create a log entry for an activity or user's private custom activity.

Example call:
```php
$newLog = new \Namelivia\Fitbit\Activity\Log(Carbon::now(), 200, null, 'testActivity', 200);
$addedLog = $logged = $logs->add($newLog);
```
Example formatted JSON output:
```json
{
   "activityLog":{
      "activityId":43261556,
      "activityParentId":43261556,
      "activityParentName":"TestActivity",
      "calories":200,
      "description":"",
      "distance":0,
      "duration":0,
      "hasStartTime":true,
      "isFavorite":false,
      "lastModified":"2019-06-29T15:09:59.111Z",
      "logId":23225308363,
      "name":"TestActivity",
      "startDate":"2019-06-29",
      "startTime":"15:09",
      "steps":0
   }
}
```
## Delete Activity Log
[Delete Activity Log reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/activity/#delete-activity-log).

This function takes an log id string and will remove the log with the given ID from a user's list of activity logs. This function will always return an empty string.

Example call:
```php
$logs->remove("23225308363");
```
Example formatted output:
```
""
```