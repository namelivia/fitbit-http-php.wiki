## Get Food or Water Time Series
[Get Food or Water Time Series reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/food-logging/#get-food-or-water-time-series).

These two functions will get a list of food or water time series data for a defined period of time.

### getByPeriod
This function will receive a [Resource](https://github.com/namelivia/fitbit-http-php/wiki/Food-Time-Series#resource), a [Carbon](https://carbon.nesbot.com/) date, and a [Period](https://github.com/namelivia/fitbit-http-php/wiki/Food-Time-Series#period) and will return a JSON encoded list with the data for the requested resource during the provided period from the provided date.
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
   "activities-tracker-calories":[
      {
         "dateTime":"2019-07-21",
         "value":"3097"
      }
   ]
}
```

### getByDateRange
This function will receive a [Resource](https://github.com/namelivia/fitbit-http-php/wiki/Food-Time-Series#resource), and two [Carbon](https://carbon.nesbot.com/) dates and will return a JSON encoded list with the data for the requested resource from the first provided date to the second provided day.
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
\Namelivia\Fitbit\Food\Period::ONE_DAY
\Namelivia\Fitbit\Food\Period::SEVEN_DAYS
\Namelivia\Fitbit\Food\Period::THIRTY_DAYS
\Namelivia\Fitbit\Food\Period::ONE_WEEK
\Namelivia\Fitbit\Food\Period::ONE_MONTH
\Namelivia\Fitbit\Food\Period::THREE_MONTHS
\Namelivia\Fitbit\Food\Period::SIX_MONTHS
\Namelivia\Fitbit\Food\Period::ONE_YEAR
```
## Resource
A `Resource` represents a valid resource to query series data for. There are two available resources, one for water and another for food.

Possible values are:
```php
\Namelivia\Fitbit\Food\Resource::CALORIES_IN
\Namelivia\Fitbit\Food\Resource::WATER
```