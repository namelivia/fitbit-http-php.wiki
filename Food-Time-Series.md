## Get Food or Water Time Series
[Get Food or Water Time Series reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/food-logging/#get-food-or-water-time-series).

These two functions will get a list of food or water time series data for a defined period of time.

### getByPeriod
This function will receive a [Resource](https://github.com/namelivia/fitbit-http-php/wiki/Food-Time-Series#resource), a [Carbon](https://carbon.nesbot.com/) date, and a [Period](https://github.com/namelivia/fitbit-http-php/wiki/Food-Time-Series#period) and will return a JSON encoded list with the data for the requested resource during the provided period from the provided date.
Example calls:
```php
$yesterday = Carbon\Carbon::yesterday();
$resource = new \Namelivia\Fitbit\Food\Resource(\Namelivia\Fitbit\Food\Resource::CALORIES_IN);
$period = new \Namelivia\Fitbit\Food\Period(\Namelivia\Fitbit\Food\Period::ONE_DAY);
$series = $fitbit->food()->timeSeries()->getByPeriod($resource, $yesterday, $period);
```
Example formatted JSON output:
```json
{
   "foods-log-caloriesIn":[
      {
         "dateTime":"2019-09-17",
         "value":"0"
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
$range = $fitbit->food()->timeSeries()->getByDateRange($resource, $oneMonth, $yesterday);
```
Example formatted JSON output:

```json
{
   "foods-log-caloriesIn":[
      {
         "dateTime":"2019-08-18",
         "value":"0"
      },
      {
         "dateTime":"2019-08-19",
         "value":"0"
      },
      {
         "dateTime":"2019-08-20",
         "value":"0"
      },
      {
         "dateTime":"2019-08-21",
         "value":"0"
      },
      {
         "dateTime":"2019-08-22",
         "value":"0"
      },
      {
         "dateTime":"2019-08-23",
         "value":"0"
      },
      {
         "dateTime":"2019-08-24",
         "value":"0"
      },
      {
         "dateTime":"2019-08-25",
         "value":"0"
      },
      {
         "dateTime":"2019-08-26",
         "value":"0"
      },
      {
         "dateTime":"2019-08-27",
         "value":"0"
      },
      {
         "dateTime":"2019-08-28",
         "value":"0"
      },
      {
         "dateTime":"2019-08-29",
         "value":"0"
      },
      {
         "dateTime":"2019-08-30",
         "value":"0"
      },
      {
         "dateTime":"2019-08-31",
         "value":"0"
      },
      {
         "dateTime":"2019-09-01",
         "value":"0"
      },
      {
         "dateTime":"2019-09-02",
         "value":"0"
      },
      {
         "dateTime":"2019-09-03",
         "value":"0"
      },
      {
         "dateTime":"2019-09-04",
         "value":"0"
      },
      {
         "dateTime":"2019-09-05",
         "value":"0"
      },
      {
         "dateTime":"2019-09-06",
         "value":"30496"
      },
      {
         "dateTime":"2019-09-07",
         "value":"0"
      },
      {
         "dateTime":"2019-09-08",
         "value":"0"
      },
      {
         "dateTime":"2019-09-09",
         "value":"0"
      },
      {
         "dateTime":"2019-09-10",
         "value":"0"
      },
      {
         "dateTime":"2019-09-11",
         "value":"0"
      },
      {
         "dateTime":"2019-09-12",
         "value":"6156"
      },
      {
         "dateTime":"2019-09-13",
         "value":"0"
      },
      {
         "dateTime":"2019-09-14",
         "value":"0"
      },
      {
         "dateTime":"2019-09-15",
         "value":"0"
      },
      {
         "dateTime":"2019-09-16",
         "value":"0"
      },
      {
         "dateTime":"2019-09-17",
         "value":"0"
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