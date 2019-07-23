## Intraday
[Intraday reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/activity/#get-activity-intraday-time-series).

These set of functions are used to query the Intraday Time Series data, there are several particularities for these set of data so reading the official reference for the endpoint on the link above is encouraged.

### getForOneDay
This function will receive a [Resource](https://github.com/namelivia/fitbit-http-php/wiki/Time-Series#resource), a [Carbon](https://carbon.nesbot.com/) date, and a [Period](https://github.com/namelivia/fitbit-http-php/wiki/Time-Series#period) and will return a JSON encoded list with the data for the requested resource during the provided period from the provided date.
Example call:
```php
$resource = new \Namelivia\Fitbit\Activity\Resource\Resource(\Namelivia\Fitbit\Activity\Resource\Resource::CALORIES);
$detailLevel = new \Namelivia\Fitbit\Activity\DetailLevel(\Namelivia\Fitbit\Activity\DetailLevel::ONE_MINUTE);
$yesterday = Carbon\Carbon::yesterday();

$intraday = $fitbit->activities()->intraday()->getForOneDay(
  $yesterday,
  $resource,
  $detailLevel
);
```
Example formatted JSON output:

> `dataset` array abbreviated, just including first and last element.
```json
{
   "activities-calories":[
      {
         "dateTime":"2019-07-22",
         "value":"2985"
      }
   ],
   "activities-calories-intraday":{
      "dataset":[
         {
            "level":1,
            "mets":28,
            "time":"00:00:00",
            "value":3.0657200813293457
         },
         {
            "level":1,
            "mets":24,
            "time":"23:59:00",
            "value":2.6277599334716797
         }
      ],
      "datasetInterval":1,
      "datasetType":"minute"
   }
}
```

### getForOneDayAndTimeRange
This function will receive a [Resource](https://github.com/namelivia/fitbit-http-php/wiki/Time-Series#resource), a [Carbon](https://carbon.nesbot.com/) date, and a [Period](https://github.com/namelivia/fitbit-http-php/wiki/Time-Series#period) and will return a JSON encoded list with the data for the requested resource during the provided period from the provided date.
Example call:
```php
$resource = new \Namelivia\Fitbit\Activity\Resource\Resource(\Namelivia\Fitbit\Activity\Resource\Resource::CALORIES);
$detailLevel = new \Namelivia\Fitbit\Activity\DetailLevel(\Namelivia\Fitbit\Activity\DetailLevel::ONE_MINUTE);
$yesterday = Carbon\Carbon::yesterday();
$oneHourAgo = Carbon\Carbon::now()->subHours(1);
$twoHoursAgo = Carbon\Carbon::now()->subHours(2);

$intraday = $fitbit->activities()->intraday()->getForOneDayAndTimeRange(
  $yesterday,
  $twoHoursAgo,
  $oneHourAgo,
  $resource,
  $detailLevel
);
```
Example formatted JSON output:
```json
{
   "activities-calories":[
      {
         "dateTime":"2019-07-22",
         "value":"99.2"
      }
   ],
   "activities-calories-intraday":{
      "dataset":[
         {
            "level":0,
            "mets":10,
            "time":"15:07:00",
            "value":1.0949000120162964
         },
         {
            "level":1,
            "mets":24,
            "time":"15:08:00",
            "value":2.6277599334716797
         },
         {
            "level":1,
            "mets":30,
            "time":"15:09:00",
            "value":3.2846999168395996
         },
         {
            "level":0,
            "mets":11,
            "time":"15:10:00",
            "value":1.204390048980713
         },
         {
            "level":0,
            "mets":10,
            "time":"15:11:00",
            "value":1.0949000120162964
         },
         {
            "level":0,
            "mets":11,
            "time":"15:12:00",
            "value":1.204390048980713
         },
         {
            "level":0,
            "mets":10,
            "time":"15:13:00",
            "value":1.0949000120162964
         },
         {
            "level":0,
            "mets":11,
            "time":"15:14:00",
            "value":1.204390048980713
         },
         {
            "level":0,
            "mets":11,
            "time":"15:15:00",
            "value":1.204390048980713
         },
         {
            "level":0,
            "mets":11,
            "time":"15:16:00",
            "value":1.204390048980713
         },
         {
            "level":1,
            "mets":28,
            "time":"15:17:00",
            "value":3.0657200813293457
         },
         {
            "level":1,
            "mets":22,
            "time":"15:18:00",
            "value":2.408780097961426
         },
         {
            "level":1,
            "mets":36,
            "time":"15:19:00",
            "value":3.9416399002075195
         },
         {
            "level":1,
            "mets":26,
            "time":"15:20:00",
            "value":2.8467400074005127
         },
         {
            "level":0,
            "mets":10,
            "time":"15:21:00",
            "value":1.0949000120162964
         },
         {
            "level":0,
            "mets":10,
            "time":"15:22:00",
            "value":1.0949000120162964
         },
         {
            "level":0,
            "mets":13,
            "time":"15:23:00",
            "value":1.4233700037002563
         },
         {
            "level":0,
            "mets":11,
            "time":"15:24:00",
            "value":1.204390048980713
         },
         {
            "level":0,
            "mets":10,
            "time":"15:25:00",
            "value":1.0949000120162964
         },
         {
            "level":0,
            "mets":11,
            "time":"15:26:00",
            "value":1.204390048980713
         },
         {
            "level":0,
            "mets":13,
            "time":"15:27:00",
            "value":1.4233700037002563
         },
         {
            "level":0,
            "mets":11,
            "time":"15:28:00",
            "value":1.204390048980713
         },
         {
            "level":0,
            "mets":13,
            "time":"15:29:00",
            "value":1.4233700037002563
         },
         {
            "level":1,
            "mets":26,
            "time":"15:30:00",
            "value":2.8467400074005127
         },
         {
            "level":0,
            "mets":10,
            "time":"15:31:00",
            "value":1.0949000120162964
         },
         {
            "level":0,
            "mets":11,
            "time":"15:32:00",
            "value":1.204390048980713
         },
         {
            "level":1,
            "mets":26,
            "time":"15:33:00",
            "value":2.8467400074005127
         },
         {
            "level":1,
            "mets":28,
            "time":"15:34:00",
            "value":3.0657200813293457
         },
         {
            "level":1,
            "mets":26,
            "time":"15:35:00",
            "value":2.8467400074005127
         },
         {
            "level":1,
            "mets":26,
            "time":"15:36:00",
            "value":2.8467400074005127
         },
         {
            "level":1,
            "mets":28,
            "time":"15:37:00",
            "value":3.0657200813293457
         },
         {
            "level":0,
            "mets":13,
            "time":"15:38:00",
            "value":1.4233700037002563
         },
         {
            "level":0,
            "mets":10,
            "time":"15:39:00",
            "value":1.0949000120162964
         },
         {
            "level":0,
            "mets":10,
            "time":"15:40:00",
            "value":1.0949000120162964
         },
         {
            "level":1,
            "mets":26,
            "time":"15:41:00",
            "value":2.8467400074005127
         },
         {
            "level":1,
            "mets":34,
            "time":"15:42:00",
            "value":3.7226600646972656
         },
         {
            "level":1,
            "mets":32,
            "time":"15:43:00",
            "value":3.5036799907684326
         },
         {
            "level":0,
            "mets":11,
            "time":"15:44:00",
            "value":1.204390048980713
         },
         {
            "level":0,
            "mets":10,
            "time":"15:45:00",
            "value":1.0949000120162964
         },
         {
            "level":0,
            "mets":10,
            "time":"15:46:00",
            "value":1.0949000120162964
         },
         {
            "level":0,
            "mets":10,
            "time":"15:47:00",
            "value":1.0949000120162964
         },
         {
            "level":0,
            "mets":11,
            "time":"15:48:00",
            "value":1.204390048980713
         },
         {
            "level":0,
            "mets":10,
            "time":"15:49:00",
            "value":1.0949000120162964
         },
         {
            "level":0,
            "mets":10,
            "time":"15:50:00",
            "value":1.0949000120162964
         },
         {
            "level":0,
            "mets":10,
            "time":"15:51:00",
            "value":1.0949000120162964
         },
         {
            "level":0,
            "mets":11,
            "time":"15:52:00",
            "value":1.204390048980713
         },
         {
            "level":0,
            "mets":10,
            "time":"15:53:00",
            "value":1.0949000120162964
         },
         {
            "level":0,
            "mets":11,
            "time":"15:54:00",
            "value":1.204390048980713
         },
         {
            "level":0,
            "mets":10,
            "time":"15:55:00",
            "value":1.0949000120162964
         },
         {
            "level":0,
            "mets":10,
            "time":"15:56:00",
            "value":1.0949000120162964
         },
         {
            "level":0,
            "mets":10,
            "time":"15:57:00",
            "value":1.0949000120162964
         },
         {
            "level":0,
            "mets":10,
            "time":"15:58:00",
            "value":1.0949000120162964
         },
         {
            "level":0,
            "mets":10,
            "time":"15:59:00",
            "value":1.0949000120162964
         },
         {
            "level":0,
            "mets":10,
            "time":"16:00:00",
            "value":1.0949000120162964
         },
         {
            "level":0,
            "mets":10,
            "time":"16:01:00",
            "value":1.0949000120162964
         },
         {
            "level":0,
            "mets":10,
            "time":"16:02:00",
            "value":1.0949000120162964
         },
         {
            "level":0,
            "mets":11,
            "time":"16:03:00",
            "value":1.204390048980713
         },
         {
            "level":0,
            "mets":10,
            "time":"16:04:00",
            "value":1.0949000120162964
         },
         {
            "level":0,
            "mets":10,
            "time":"16:05:00",
            "value":1.0949000120162964
         },
         {
            "level":0,
            "mets":11,
            "time":"16:06:00",
            "value":1.204390048980713
         },
         {
            "level":0,
            "mets":11,
            "time":"16:07:00",
            "value":1.204390048980713
         }
      ],
      "datasetInterval":1,
      "datasetType":"minute"
   }
}
```

### getForADateRange
This function will receive a [Resource](https://github.com/namelivia/fitbit-http-php/wiki/Time-Series#resource), a [Carbon](https://carbon.nesbot.com/) date, and a [Period](https://github.com/namelivia/fitbit-http-php/wiki/Time-Series#period) and will return a JSON encoded list with the data for the requested resource during the provided period from the provided date.
Example call:
```php
$resource = new \Namelivia\Fitbit\Activity\Resource\Resource(\Namelivia\Fitbit\Activity\Resource\Resource::CALORIES);
$detailLevel = new \Namelivia\Fitbit\Activity\DetailLevel(\Namelivia\Fitbit\Activity\DetailLevel::ONE_MINUTE);
$yesterday = Carbon\Carbon::yesterday();

$intraday = $fitbit->activities()->intraday()->getForADateRange(
  Carbon\Carbon::today()->subMonths(1),
  $yesterday,
  $resource,
  $detailLevel
);
```
Example formatted JSON output:
```json
```


### getForADateTimeRange
This function will receive a [Resource](https://github.com/namelivia/fitbit-http-php/wiki/Time-Series#resource), a [Carbon](https://carbon.nesbot.com/) date, and a [Period](https://github.com/namelivia/fitbit-http-php/wiki/Time-Series#period) and will return a JSON encoded list with the data for the requested resource during the provided period from the provided date.
Example call:
```php
$resource = new \Namelivia\Fitbit\Activity\Resource\Resource(\Namelivia\Fitbit\Activity\Resource\Resource::CALORIES);
$detailLevel = new \Namelivia\Fitbit\Activity\DetailLevel(\Namelivia\Fitbit\Activity\DetailLevel::ONE_MINUTE);

$intraday = $fitbit->activities()->intraday()->getForADateTimeRange(
  Carbon\Carbon::today()->addHours(2),
  Carbon\Carbon::now(),
  $resource,
  $detailLevel
);

```
Example formatted JSON output:
```json
```