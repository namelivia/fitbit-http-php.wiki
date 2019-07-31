## Log Activity
[Log Activity reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/activity/#log-activity).

This function will receive an implementation of `Log` that can be an [ActivityLog](https://github.com/namelivia/fitbit-http-php/wiki/Activity-Logging#activitylog) or a [CustomActivityLog](https://github.com/namelivia/fitbit-http-php/wiki/Activity-Logging#customactivitylog) instance and will create a log entry for an activity or user's private custom activity.

Example calls:
```php
$newLog = new \Namelivia\Fitbit\Activity\Logs\ActivityLog(19010, Carbon\Carbon::now(), 200, null, '100', 'mile');
$addedLog = $fitbit->activities()->logs()->add($newLog);
```
```php
$newCustomLog = new \Namelivia\Fitbit\Activity\Logs\CustomActivityLog('customActivity', Carbon\Carbon::now(), 200, 200);
$addedLog = $fitbit->activities()->logs()->add($newCustomLog);
```
Example formatted JSON outputs:
```json
{
   "activityLog":{
      "activityId":19010,
      "activityParentId":19010,
      "activityParentName":"Moving ice house (set up/drill holes, etc.)",
      "calories":0,
      "description":"",
      "duration":0,
      "hasStartTime":true,
      "isFavorite":false,
      "lastModified":"2019-07-05T14:26:55.408Z",
      "logId":23373821698,
      "name":"Moving ice house (set up/drill holes, etc.)",
      "startDate":"2019-07-05",
      "startTime":"14:26",
      "steps":0
   }
}
```
```json
{
   "activityLog":{
      "activityId":43522011,
      "activityParentId":43522011,
      "activityParentName":"CustomActivity",
      "calories":200,
      "description":"",
      "distance":0,
      "duration":0,
      "hasStartTime":true,
      "isFavorite":false,
      "lastModified":"2019-07-05T14:26:54.594Z",
      "logId":23374460560,
      "name":"CustomActivity",
      "startDate":"2019-07-05",
      "startTime":"14:26",
      "steps":0
   }
}
```
## Delete Activity Log
[Delete Activity Log reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/activity/#delete-activity-log).

This function takes an log id string and will remove the log with the given ID from a user's list of activity logs. This function will always return an empty string.

Example call:
```php
$fitbit->activities()->logs()->remove("23225308363");
```
Example formatted output:
```
""
```

## Get Activity Logs List
[Get Activity Logs List reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/activity/#get-activity-logs-list).

These two functions will retrieve a list of a user's activity log entries before or after a given day.

### listAfter
This function will receive a [Carbon](https://carbon.nesbot.com/) date, a string containing `asc` or `desc` for the ordering direction and a number of results and will return a JSON string containing a list of activities after the given date.

Example call:
```php
$logsAfter = $fitbit->activities()->logs()->listAfter(
  Carbon::today()->subMonths(1),
  'asc',
  10  
);

```
Example formatted JSON output:

> `activities` array abbreviated, just including first element.
```json
{
   "activities":[
      {
         "activeDuration":1835000,
         "activityLevel":[
            {
               "minutes":0,
               "name":"sedentary"
            },
            {
               "minutes":0,
               "name":"lightly"
            },
            {
               "minutes":0,
               "name":"fairly"
            },
            {
               "minutes":30,
               "name":"very"
            }
         ],
         "activityName":"Walk",
         "activityTypeId":90013,
         "averageHeartRate":114,
         "calories":244,
         "duration":1835000,
         "elevationGain":18.288,
         "heartRateLink":"https://api.fitbit.com/1/user/-/activities/heart/date/2019-05-30/2019-05-30/1sec/time/17:49:32/18:20:07.json",
         "heartRateZones":[
            {
               "max":94,
               "min":30,
               "minutes":1,
               "name":"Out of Range"
            },
            {
               "max":132,
               "min":94,
               "minutes":30,
               "name":"Fat Burn"
            },
            {
               "max":160,
               "min":132,
               "minutes":0,
               "name":"Cardio"
            },
            {
               "max":220,
               "min":160,
               "minutes":0,
               "name":"Peak"
            }
         ],
         "lastModified":"2019-05-30T16:46:27.000Z",
         "logId":22459151012,
         "logType":"auto_detected",
         "manualValuesSpecified":{
            "calories":false,
            "distance":false,
            "steps":false
         },
         "originalDuration":1835000,
         "originalStartTime":"2019-05-30T17:49:32.000+02:00",
         "startTime":"2019-05-30T17:49:32.000+02:00",
         "steps":3215,
         "tcxLink":"https://api.fitbit.com/1/user/-/activities/22459151012.tcx"
      }
   ],
   "pagination":{
      "afterDate":"2019-05-29",
      "limit":10,
      "next":"https://api.fitbit.com/1/user/-/activities/list.json?offset=10&limit=10&sort=asc&afterDate=2019-05-29",
      "offset":0,
      "previous":"",
      "sort":"asc"
   }
}
```

### listBefore
This function will receive a [Carbon](https://carbon.nesbot.com/) date, a string contaning `asc` or `desc` for the ordering direction and a number of results and will return a JSON string containing a list of activities before the given date.

Example call:
```php
$logsAfter = $fitbit->activities()->logs()->listBefore(
  Carbon::today(),
  'asc',
  10  
);

```
Example formatted JSON output:

> `activities` array abbreviated, just including first element.
```json
{
   "activities":[
      {
         "activeDuration":2776000,
         "activityLevel":[
            {
               "minutes":0,
               "name":"sedentary"
            },
            {
               "minutes":0,
               "name":"lightly"
            },
            {
               "minutes":3,
               "name":"fairly"
            },
            {
               "minutes":43,
               "name":"very"
            }
         ],
         "activityName":"Walk",
         "activityTypeId":90013,
         "averageHeartRate":115,
         "calories":364,
         "duration":2776000,
         "elevationGain":39.624,
         "heartRateLink":"https://api.fitbit.com/1/user/-/activities/heart/date/2019-06-28/2019-06-28/1sec/time/18:33:10/19:19:26.json",
         "heartRateZones":[
            {
               "max":94,
               "min":30,
               "minutes":0,
               "name":"Out of Range"
            },
            {
               "max":132,
               "min":94,
               "minutes":46,
               "name":"Fat Burn"
            },
            {
               "max":160,
               "min":132,
               "minutes":0,
               "name":"Cardio"
            },
            {
               "max":220,
               "min":160,
               "minutes":0,
               "name":"Peak"
            }
         ],
         "lastModified":"2019-06-29T08:01:17.000Z",
         "logId":23227784795,
         "logType":"auto_detected",
         "manualValuesSpecified":{
            "calories":false,
            "distance":false,
            "steps":false
         },
         "originalDuration":2776000,
         "originalStartTime":"2019-06-28T18:33:10.000+02:00",
         "startTime":"2019-06-28T18:33:10.000+02:00",
         "steps":4270,
         "tcxLink":"https://api.fitbit.com/1/user/-/activities/23227784795.tcx"
      }
   ],
   "pagination":{
      "beforeDate":"2019-06-29",
      "limit":10,
      "next":"https://api.fitbit.com/1/user/-/activities/list.json?offset=10&limit=10&sort=desc&beforeDate=2019-06-29",
      "offset":0,
      "previous":"",
      "sort":"desc"
   }
}
```
## Get Activity TCX
[Get Activity TCX reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/activity/#get-activity-tcx).

Given a string for a log id entry this function will return an XML string with the content of the TCX file for the log entry, the TCX file contains the details of a user's location and heart rate data during a logged exercise activity.

Example call:
```php
$tcx = $fitbit->activities()->logs()->getTCX("22459151012");
```
Example output:
```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<TrainingCenterDatabase xmlns="http://www.garmin.com/xmlschemas/TrainingCenterDatabase/v2">
    <Activities>
        <Activity Sport="Other">
            <Id>2019-05-30T17:49:32.000+02:00</Id>
            <Creator xsi:type="Device_t" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
                <UnitId>0</UnitId>
                <ProductID>0</ProductID>
            </Creator>
        </Activity>
    </Activities>
</TrainingCenterDatabase>
```
## ActivityLog
An `ActivityLog` represents a listed activity from [Fitbit's activity tree](https://github.com/namelivia/fitbit-http-php/wiki/Activity-Types#browse-activity-types) to be logged on the user activity log, the values passed to the constructor are `activityId`, `startDateTime`, `durationMillis`, `manualCallores`, `distance`, `distanceUnit` and `steps`. `manualCallores`, `distance`, `distanceUnit` and `steps` are optional so their values can be `null`.

Example:

```php
$newLog = new \Namelivia\Fitbit\Activity\Logs\ActivityLog(19010, Carbon\Carbon::now(), 200, null, '100', 'mile');
```

## CustomActivityLog
A `CustomActivityLog` represents an unlisted activity on the Fitbit's activity tree but defined by the user to be logged on the user activity log, the values passed to the constructor are `activityName`, `startDateTime`, `durationMillis`, `manualCallores`, `distance` and `distanceUnit`. `distance`, `distanceUnit` are optional so their values can be `null`.

Example:

```php
$newCustomLog = new \Namelivia\Fitbit\Activity\Logs\CustomActivityLog('customActivity', Carbon\Carbon::now(), 200, 200);
```