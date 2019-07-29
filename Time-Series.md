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
                  "caloriesOut":852.36414,
                  "max":132,
                  "min":94,
                  "minutes":112,
                  "name":"Fat Burn"
               },
               {
                  "caloriesOut":64.58306,
                  "max":160,
                  "min":132,
                  "minutes":7,
                  "name":"Cardio"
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
         "dateTime":"2019-07-23",
         "value":{
            "customHeartRateZones":[

            ],
            "heartRateZones":[
               {
                  "caloriesOut":1930.98338,
                  "max":94,
                  "min":30,
                  "minutes":1090,
                  "name":"Out of Range"
               },
               {
                  "caloriesOut":192.29344,
                  "max":132,
                  "min":94,
                  "minutes":25,
                  "name":"Fat Burn"
               },
               {
                  "caloriesOut":0,
                  "max":160,
                  "min":132,
                  "minutes":0,
                  "name":"Cardio"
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
         "dateTime":"2019-07-24",
         "value":{
            "customHeartRateZones":[

            ],
            "heartRateZones":[
               {
                  "caloriesOut":2189.53812,
                  "max":94,
                  "min":30,
                  "minutes":1318,
                  "name":"Out of Range"
               },
               {
                  "caloriesOut":712.13562,
                  "max":132,
                  "min":94,
                  "minutes":95,
                  "name":"Fat Burn"
               },
               {
                  "caloriesOut":9.27864,
                  "max":160,
                  "min":132,
                  "minutes":1,
                  "name":"Cardio"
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
      },
      {
         "dateTime":"2019-07-25",
         "value":{
            "customHeartRateZones":[

            ],
            "heartRateZones":[
               {
                  "caloriesOut":1944.12612,
                  "max":94,
                  "min":30,
                  "minutes":1308,
                  "name":"Out of Range"
               },
               {
                  "caloriesOut":974.21352,
                  "max":132,
                  "min":94,
                  "minutes":127,
                  "name":"Fat Burn"
               },
               {
                  "caloriesOut":0,
                  "max":160,
                  "min":132,
                  "minutes":0,
                  "name":"Cardio"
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
      },
      {
         "dateTime":"2019-07-26",
         "value":{
            "customHeartRateZones":[

            ],
            "heartRateZones":[
               {
                  "caloriesOut":2412.82447,
                  "max":94,
                  "min":30,
                  "minutes":1357,
                  "name":"Out of Range"
               },
               {
                  "caloriesOut":367.72728,
                  "max":132,
                  "min":94,
                  "minutes":52,
                  "name":"Fat Burn"
               },
               {
                  "caloriesOut":86.86124,
                  "max":160,
                  "min":132,
                  "minutes":9,
                  "name":"Cardio"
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
      },
      {
         "dateTime":"2019-07-27",
         "value":{
            "customHeartRateZones":[

            ],
            "heartRateZones":[
               {
                  "caloriesOut":605.1082,
                  "max":94,
                  "min":30,
                  "minutes":450,
                  "name":"Out of Range"
               },
               {
                  "caloriesOut":0,
                  "max":132,
                  "min":94,
                  "minutes":0,
                  "name":"Fat Burn"
               },
               {
                  "caloriesOut":0,
                  "max":160,
                  "min":132,
                  "minutes":0,
                  "name":"Cardio"
               },
               {
                  "caloriesOut":0,
                  "max":220,
                  "min":160,
                  "minutes":0,
                  "name":"Peak"
               }
            ]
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
                  "caloriesOut":786.35466,
                  "max":132,
                  "min":94,
                  "minutes":107,
                  "name":"Fat Burn"
               },
               {
                  "caloriesOut":40.10552,
                  "max":160,
                  "min":132,
                  "minutes":4,
                  "name":"Cardio"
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

### getByDateRange
This function will receive a [Resource](https://github.com/namelivia/fitbit-http-php/wiki/Time-Series#resource), and two [Carbon](https://carbon.nesbot.com/) dates and will return a JSON encoded list with the data for the requested resource from the first provided date to the second provided day.
Example calls:
```php
$yesterday = Carbon\Carbon::yesterday();
$oneMonth = Carbon\Carbon::today()->subMonths(1);
$range = $fitbit->activities()->timeSeries()->getByDateRange($resource, $oneMonth, $yesterday);
```
Example formatted JSON output:

> `activities-tracker-calories` array abbreviated, just including the first and last elements.
```json
{
   "activities-tracker-calories":[
      {
         "dateTime":"2019-06-22",
         "value":"3241"
      },
      {
         "dateTime":"2019-07-21",
         "value":"3097"
      }
   ]
}
```
## Period
A `Period` represents a valid period of time for querying series data.

Possible values are:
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
A `Resource` represents a valid resource to query series data for. There are two kinds of resources, standard and tracker resources defined by its namespace whether it is `\Namelivia\Fitbit\Activity\Resource` for the standard or `\Namelivia\Fitbit\Activity\TrackerResource` for tracker resources.

Possible values are:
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