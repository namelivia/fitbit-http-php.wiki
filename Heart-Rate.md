## Get Activity Time Series
[Get Activity Time Series reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/activity/#get-activity-time-series).

These two functions will get a list of heart rate measurements for a defined period of time.

### getByPeriod
This function will receive a [Carbon](https://carbon.nesbot.com/) date, and a [Period](https://github.com/namelivia/fitbit-http-php/wiki/Heart-Rate#period) and will return a JSON encoded list with the data for heart rate activity during the provided period from the provided date.

Example call:
```php
$period = new \Namelivia\Fitbit\HeartRate\Period(\Namelivia\Fitbit\HeartRate\Period::ONE_WEEK);
$series = $fitbit->heartRate()->heartRate()->getByPeriod($yesterday, $period);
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
This function will receive two [Carbon](https://carbon.nesbot.com/) dates and will return a JSON encoded list with the data for heart rate activity from the first provided date to the second provided day.
Example calls:
```php
$yesterday = Carbon\Carbon::yesterday();
$oneMonth = Carbon\Carbon::today()->subMonths(1);
$range = $fitbit->heartRate()->heartRate()->getByDateRange($oneMonth, $yesterday);
```
Example formatted JSON output:
> `activities-heart` array abbreviated, just including the first and last elements.
> `heartRateZones` array abbreviated, just including the first and last elements.
```json
{
   "activities-heart":[
      {
         "dateTime":"2019-06-29",
         "value":{
            "customHeartRateZones":[

            ],
            "heartRateZones":[
               {
                  "caloriesOut":1835.68728,
                  "max":94,
                  "min":30,
                  "minutes":1193,
                  "name":"Out of Range"
               },
               {
                  "caloriesOut":12.32448,
                  "max":220,
                  "min":160,
                  "minutes":1,
                  "name":"Peak"
               }
            ],
            "restingHeartRate":51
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
## Period
A `Period` represents a valid period of time for querying series data.

Possible values are:
```php
\Namelivia\Fitbit\HeartRate\Period::ONE_DAY
\Namelivia\Fitbit\HeartRate\Period::SEVEN_DAYS
\Namelivia\Fitbit\HeartRate\Period::THIRTY_DAYS
\Namelivia\Fitbit\HeartRate\Period::ONE_WEEK
\Namelivia\Fitbit\HeartRate\Period::ONE_MONTH
```