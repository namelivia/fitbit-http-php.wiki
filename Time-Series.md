## Get Activity Time Series
[Get Activity Time Series reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/activity/#get-activity-time-series).

These two functions will get a list of resources for a defined period of time.

### getByPeriod
This function will receive a [Resource](https://github.com/namelivia/fitbit-http-php/wiki/Time-Series#resource), a [Carbon](https://carbon.nesbot.com/) date, and a [Period](https://github.com/namelivia/fitbit-http-php/wiki/Time-Series#period) and will return a JSON encoded list with the data for the requested resource during the provided period from the provided date.
Example calls:
```php
$yesterday = Carbon\Carbon::yesterday();
$resource = new \Namelivia\Fitbit\Activity\Resource\TrackerResource(\Namelivia\Fitbit\Activity\Resource\TrackerResource::CALORIES);
$period = new \Namelivia\Fitbit\Activity\Period(\Namelivia\Fitbit\Activity\Period::ONE_DAY);
$series = $fitbit->activities()->timeSeries()->getByPeriod($resource, $yesterday, $period);
```
Example formatted JSON outputs:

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
            "level":0,
            "mets":12,
            "time":"00:01:00",
            "value":1.3138799667358398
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

### getByDateRange
This function will receive a [Resource](https://github.com/namelivia/fitbit-http-php/wiki/Time-Series#resource), and two [Carbon](https://carbon.nesbot.com/) dates and will return a JSON encoded list with the data for the requested resource from the first provided date to the second provided day.
Example calls:
```php
$yesterday = Carbon\Carbon::yesterday();
$oneMonth = Carbon\Carbon::today()->subMonths(1);
$range = $fitbit->activities()->timeSeries()->getByDateRange($resource, $oneMonth, $yesterday);
```
Example formatted JSON outputs:
```json
{
   "activities-tracker-calories":[
      {
         "dateTime":"2019-06-22",
         "value":"3241"
      },
      {
         "dateTime":"2019-06-23",
         "value":"2549"
      },
      {
         "dateTime":"2019-06-24",
         "value":"4796"
      },
      {
         "dateTime":"2019-06-25",
         "value":"3281"
      },
      {
         "dateTime":"2019-06-26",
         "value":"3484"
      },
      {
         "dateTime":"2019-06-27",
         "value":"3333"
      },
      {
         "dateTime":"2019-06-28",
         "value":"3406"
      },
      {
         "dateTime":"2019-06-29",
         "value":"3578"
      },
      {
         "dateTime":"2019-06-30",
         "value":"2481"
      },
      {
         "dateTime":"2019-07-01",
         "value":"1690"
      },
      {
         "dateTime":"2019-07-02",
         "value":"1586"
      },
      {
         "dateTime":"2019-07-03",
         "value":"1584"
      },
      {
         "dateTime":"2019-07-04",
         "value":"1631"
      },
      {
         "dateTime":"2019-07-05",
         "value":"3851"
      },
      {
         "dateTime":"2019-07-06",
         "value":"3358"
      },
      {
         "dateTime":"2019-07-07",
         "value":"3138"
      },
      {
         "dateTime":"2019-07-08",
         "value":"2770"
      },
      {
         "dateTime":"2019-07-09",
         "value":"1620"
      },
      {
         "dateTime":"2019-07-10",
         "value":"3385"
      },
      {
         "dateTime":"2019-07-11",
         "value":"2501"
      },
      {
         "dateTime":"2019-07-12",
         "value":"3109"
      },
      {
         "dateTime":"2019-07-13",
         "value":"3326"
      },
      {
         "dateTime":"2019-07-14",
         "value":"3842"
      },
      {
         "dateTime":"2019-07-15",
         "value":"3010"
      },
      {
         "dateTime":"2019-07-16",
         "value":"2707"
      },
      {
         "dateTime":"2019-07-17",
         "value":"2154"
      },
      {
         "dateTime":"2019-07-18",
         "value":"2763"
      },
      {
         "dateTime":"2019-07-19",
         "value":"1870"
      },
      {
         "dateTime":"2019-07-20",
         "value":"2620"
      },
      {
         "dateTime":"2019-07-21",
         "value":"3097"
      }
   ]
}
```
## Period
A `Period` represents a valid period of time for querying series data. Possible values are:
```php
\Namelivia\Fitbit\Activity\Period::ONE_DAY
\Namelivia\Fitbit\Activity\Period::SEVEN_DAYS
\Namelivia\Fitbit\Activity\Period::THIRTY_DAYS
\Namelivia\Fitbit\Activity\Period::ONE_WEEK
\Namelivia\Fitbit\Activity\Period::ONE_MONTH
\Namelivia\Fitbit\Activity\Period::THREE_MONTHS
\Namelivia\Fitbit\Activity\Period::SIX_MONTHS
\Namelivia\Fitbit\Activity\Period::ONE_YEAR
```
## Resource
A `Resource` represents a valid resource to qyery series data for. There are two kinds of resources, standard and tracker resources defined by its namespace whether it is `\Namelivia\Fitbit\Activity\Resource` for the standard or `\Namelivia\Fitbit\Activity\TrackerResource` for tracker resources. Possible values are:
```php
\Namelivia\Fitbit\Activity\Resource::CALORIES
\Namelivia\Fitbit\Activity\Resource::CALORIES_BMR
\Namelivia\Fitbit\Activity\Resource::STEPS
\Namelivia\Fitbit\Activity\Resource::DISTANCE
\Namelivia\Fitbit\Activity\Resource::FLOORS
\Namelivia\Fitbit\Activity\Resource::ELEVATION
\Namelivia\Fitbit\Activity\Resource::MINUTES_SEDENTARY
\Namelivia\Fitbit\Activity\Resource::MINUTES_LIGHTLY_ACTIVE
\Namelivia\Fitbit\Activity\Resource::MINUTES_FAIRLY_ACTIVE
\Namelivia\Fitbit\Activity\Resource::MINUTES_VERY_ACTIVE
\Namelivia\Fitbit\Activity\Resource::ACTIVITY_CALORIES
```