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
> `activities-heart` array abbreviated, just including the first and last elements.
> `heartRateZones` array abbreviated, just including the first and last elements.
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