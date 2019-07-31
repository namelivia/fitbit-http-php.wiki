## Log Sleep
[Log Sleep reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/sleep/#log-sleep).

This function will receive a [SleepLog](https://github.com/namelivia/fitbit-http-php/wiki/Sleep-Logging#sleepLog) and will create a log entry for a sleep event.

Example call:
```php
$newSleepLog = new \Namelivia\Fitbit\SleepLogs\Log(Carbon\Carbon::now(), 7200000);
$log = $fitbit->sleepLogs()->sleepLogs()->add($newSleepLog);
```
Example formatted JSON output:

> `minuteData` array abbreviated, just including first element.
```json
{
   "sleep":{
      "awakeCount":0,
      "awakeDuration":0,
      "awakeningsCount":0,
      "dateOfSleep":"2019-07-31",
      "duration":7200000,
      "efficiency":100,
      "endTime":"2019-07-31T19:20:00.000",
      "isMainSleep":false,
      "logId":23289193103,
      "minuteData":[
         {
            "dateTime":"17:20:00",
            "value":"1"
         }
      ],
      "minutesAfterWakeup":0,
      "minutesAsleep":120,
      "minutesAwake":0,
      "minutesToFallAsleep":0,
      "restlessCount":0,
      "restlessDuration":0,
      "startTime":"2019-07-31T17:20:00.000",
      "timeInBed":120
   }
}
```
## Delete Sleep Log
[Delete Sleep Log reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/sleep/#delete-sleep-log).

This function takes an log id string and will remove the log with the given ID from a user's list of sleep logs. This function will always return an empty string.

Example call:
```php
$fitbit->sleepLogs()->sleepLogs()->remove("23225308363");
```
Example formatted output:
```
""
```

## Get Sleep Logs List
[Get Sleep Logs List reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/sleep/#get-sleep-logs-list).

These two functions will retrieve a list of a user's sleep log entries before or after a given day.

### listAfter
This function will receive a [Carbon](https://carbon.nesbot.com/) date, a string containing `asc` or `desc` for the ordering direction and a number of results and will return a JSON string containing a list of sleep events after the given date.

Example call:
```php
$logsAfter = $fitbit->sleepLogs()->sleepLogs()->listAfter(
  Carbon::today()->subMonths(1),
  'asc',
  10  
);

```
Example formatted JSON output:

> `sleep` array abbreviated, just including first and last element.

> `data` array abbreviated, just including first and last element.
```json
{
   "pagination":{
      "afterDate":"2019-06-30",
      "limit":10,
      "next":"https://api.fitbit.com/1.2/user/-/sleep/list.json?offset=10&limit=10&sort=asc&afterDate=2019-06-30",
      "offset":0,
      "previous":"",
      "sort":"asc"
   },
   "sleep":[
      {
         "dateOfSleep":"2019-06-30",
         "duration":7500000,
         "efficiency":92,
         "endTime":"2019-06-30T06:07:30.000",
         "infoCode":0,
         "levels":{
            "data":[
               {
                  "dateTime":"2019-06-30T04:02:00.000",
                  "level":"restless",
                  "seconds":60
               },
               {
                  "dateTime":"2019-06-30T06:03:00.000",
                  "level":"asleep",
                  "seconds":240
               }
            ],
            "summary":{
               "asleep":{
                  "count":0,
                  "minutes":115
               },
               "awake":{
                  "count":2,
                  "minutes":2
               },
               "restless":{
                  "count":4,
                  "minutes":8
               }
            }
         },
         "logId":22968700764,
         "minutesAfterWakeup":0,
         "minutesAsleep":115,
         "minutesAwake":10,
         "minutesToFallAsleep":0,
         "startTime":"2019-06-30T04:02:00.000",
         "timeInBed":125,
         "type":"classic"
      },
      {
         "dateOfSleep":"2019-07-13",
         "duration":39900000,
         "efficiency":95,
         "endTime":"2019-07-13T11:07:30.000",
         "infoCode":0,
         "levels":{
            "data":[
               {
                  "dateTime":"2019-07-13T00:02:00.000",
                  "level":"asleep",
                  "seconds":5160
               },
               {
                  "dateTime":"2019-07-13T11:06:00.000",
                  "level":"restless",
                  "seconds":60
               }
            ],
            "summary":{
               "asleep":{
                  "count":0,
                  "minutes":632
               },
               "awake":{
                  "count":1,
                  "minutes":10
               },
               "restless":{
                  "count":18,
                  "minutes":23
               }
            }
         },
         "logId":23076125078,
         "minutesAfterWakeup":1,
         "minutesAsleep":632,
         "minutesAwake":32,
         "minutesToFallAsleep":0,
         "startTime":"2019-07-13T00:02:00.000",
         "timeInBed":665,
         "type":"classic"
      }
   ]
}
```

### listBefore
This function will receive a [Carbon](https://carbon.nesbot.com/) date, a string contaning `asc` or `desc` for the ordering direction and a number of results and will return a JSON string containing a list of sleep events before the given date.

Example call:
```php
$logsAfter = $fitbit->sleepLogs()->sleepLogs()->listBefore(
  Carbon::today(),
  'asc',
  10  
);

```
Example formatted JSON output:

> `sleep` array abbreviated, just including first and last element.

> `data` array abbreviated, just including first and last element.
```json
{
   "pagination":{
      "beforeDate":"2019-07-30",
      "limit":10,
      "next":"https://api.fitbit.com/1.2/user/-/sleep/list.json?offset=10&limit=10&sort=desc&beforeDate=2019-07-30",
      "offset":0,
      "previous":"",
      "sort":"desc"
   },
   "sleep":[
      {
         "dateOfSleep":"2019-07-29",
         "duration":9360000,
         "efficiency":96,
         "endTime":"2019-07-29T18:00:30.000",
         "infoCode":0,
         "levels":{
            "data":[
               {
                  "dateTime":"2019-07-29T15:24:00.000",
                  "level":"awake",
                  "seconds":60
               },
               {
                  "dateTime":"2019-07-29T16:56:00.000",
                  "level":"asleep",
                  "seconds":3840
               }
            ],
            "summary":{
               "asleep":{
                  "count":0,
                  "minutes":150
               },
               "awake":{
                  "count":1,
                  "minutes":1
               },
               "restless":{
                  "count":3,
                  "minutes":5
               }
            }
         },
         "logId":23272781211,
         "minutesAfterWakeup":0,
         "minutesAsleep":150,
         "minutesAwake":6,
         "minutesToFallAsleep":0,
         "startTime":"2019-07-29T15:24:00.000",
         "timeInBed":156,
         "type":"classic"
      },
      {
         "dateOfSleep":"2019-07-22",
         "duration":4860000,
         "efficiency":93,
         "endTime":"2019-07-22T17:27:00.000",
         "infoCode":0,
         "levels":{
            "data":[
               {
                  "dateTime":"2019-07-22T16:06:00.000",
                  "level":"restless",
                  "seconds":120
               },
               {
                  "dateTime":"2019-07-22T17:16:00.000",
                  "level":"asleep",
                  "seconds":660
               }
            ],
            "summary":{
               "asleep":{
                  "count":0,
                  "minutes":75
               },
               "awake":{
                  "count":2,
                  "minutes":4
               },
               "restless":{
                  "count":1,
                  "minutes":2
               }
            }
         },
         "logId":23186210256,
         "minutesAfterWakeup":0,
         "minutesAsleep":75,
         "minutesAwake":6,
         "minutesToFallAsleep":0,
         "startTime":"2019-07-22T16:06:00.000",
         "timeInBed":81,
         "type":"classic"
      }
   ]
}
```
## SleepLog
A `SleepLog` represents sleep event to be logged on the user sleep log, the values passed to the constructor are  `startDateTime` and `durationMillis`.

Example:

```php
$newLog = new \Namelivia\Fitbit\SleepLogs\Log(Carbon\Carbon::now(), 70000);
```