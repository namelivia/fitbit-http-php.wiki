## Get Body Weight Logs
[Get Body Weight Logs reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/body/#get-body-weight-logs).

These two functions will get a list of body weight logs for a defined period of time.

### getByPeriod
This function will receive a [Carbon](https://carbon.nesbot.com/) date, and a [Period](https://github.com/namelivia/fitbit-http-php/wiki/Weight#period) and will return a JSON encoded list with the data for body weight logs during the provided period from the provided date.

Example call:
```php
$period = new \Namelivia\Fitbit\Body\Period(\Namelivia\Fitbit\Body\Period::ONE_WEEK);
$series = $fitbit->body()->weight()->getByPeriod($yesterday, $period);
```
Example formatted JSON output:
```json
{
   "weight":[
      {
         "bmi":20.8,
         "date":"2019-08-18",
         "fat":12.399999618530273,
         "logId":1566172799000,
         "source":"API",
         "time":"23:59:59",
         "weight":63.7
      }
   ]
}
```
### getByDateRange
This function will receive two [Carbon](https://carbon.nesbot.com/) dates and will return a JSON encoded list with the data for body weight logs from the first provided date to the second provided day.
Example calls:
```php
$yesterday = Carbon\Carbon::yesterday();
$oneMonth = Carbon\Carbon::today()->subMonths(1);
$range = $fitbit->body()->weight()->getByDateRange($oneMonth, $yesterday);
```
Example formatted JSON output:
```json
{
   "weight":[
      {
         "bmi":21.06,
         "date":"2019-07-24",
         "fat":12.899999618530273,
         "logId":1564012799000,
         "source":"API",
         "time":"23:59:59",
         "weight":64.5
      },
      {
         "bmi":20.9,
         "date":"2019-07-29",
         "fat":12.699999809265137,
         "logId":1564444799000,
         "source":"API",
         "time":"23:59:59",
         "weight":64
      },
      {
         "bmi":20.64,
         "date":"2019-08-01",
         "fat":12.100000381469727,
         "logId":1564703999000,
         "source":"API",
         "time":"23:59:59",
         "weight":63.2
      },
      {
         "bmi":21.06,
         "date":"2019-08-05",
         "fat":13,
         "logId":1565049599000,
         "source":"API",
         "time":"23:59:59",
         "weight":64.5
      },
      {
         "bmi":20.83,
         "date":"2019-08-08",
         "fat":12.399999618530273,
         "logId":1565308799000,
         "source":"API",
         "time":"23:59:59",
         "weight":63.8
      },
      {
         "bmi":20.8,
         "date":"2019-08-18",
         "fat":12.399999618530273,
         "logId":1566172799000,
         "source":"API",
         "time":"23:59:59",
         "weight":63.7
      }
   ]
}
```
## Log Weight
[Log Weight reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/body/#log-weight).

This function will receive a [Log](https://github.com/namelivia/fitbit-http-php/wiki/Weight#log) instance and will create a log entry on the user's body weight logs.

Example call:
```php
$newLog = new \Namelivia\Fitbit\Body\Weight\Log(6250, Carbon\Carbon::now());
$addedLog = $fitbit->body()->weight()->add($newLog);
```
Example formatted JSON output:
```json
{
   "weightLog":{
      "bmi":20.41,
      "date":"2019-08-22",
      "logId":1566462457000,
      "source":"api",
      "time":"08:27:37",
      "weight":62.5
   }
}
```
## Delete Body Weight Log
[Delete Body Weight Log reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/body/#delete-body-weight-log).

This function takes an log id string and will remove the log with the given ID from a user's list of body weight logs. This function will always return an empty string.

Example call:
```php
$fitbit->body()->weight()->remove("23225308363");
```
Example formatted output:
```
""
```

## Period
A `Period` represents a valid period of time for querying series data.

Possible values are:
```php
\Namelivia\Fitbit\Body\Period::ONE_DAY
\Namelivia\Fitbit\Body\Period::SEVEN_DAYS
\Namelivia\Fitbit\Body\Period::THIRTY_DAYS
\Namelivia\Fitbit\Body\Period::ONE_WEEK
\Namelivia\Fitbit\Body\Period::ONE_MONTH
\Namelivia\Fitbit\Body\Period::THREE_MONTHS
\Namelivia\Fitbit\Body\Period::SIX_MONTHS
\Namelivia\Fitbit\Body\Period::ONE_YEAR
\Namelivia\Fitbit\Body\Period::MAX_PERIOD
```

## Log
Represents a body weight measurement to be logged on the user's body weight log, the values passed to the constructor are `weight` and `dateTime`.
Example:

```php
$newLog = new \Namelivia\Fitbit\Body\Weight\Log(6250, Carbon\Carbon::now());
```