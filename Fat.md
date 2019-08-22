## Get Body Fat Logs
[Get Body Fat Logs reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/body/#get-body-fat-logs).

These two functions will get a list of body fat logs for a defined period of time.

### getByPeriod
This function will receive a [Carbon](https://carbon.nesbot.com/) date, and a [Period](https://github.com/namelivia/fitbit-http-php/wiki/Fat#period) and will return a JSON encoded list with the data for body fat logs during the provided period from the provided date.

Example call:
```php
$period = new \Namelivia\Fitbit\Body\Period(\Namelivia\Fitbit\Body\Period::ONE_WEEK);
$series = $fitbit->body()->fat()->getByPeriod($yesterday, $period);
```
Example formatted JSON output:
```json
{
   "fat":[
      {
         "date":"2019-08-18",
         "fat":12.4,
         "logId":1566172799000,
         "source":"API",
         "time":"23:59:59"
      }
   ]
}
```
### getByDateRange
This function will receive two [Carbon](https://carbon.nesbot.com/) dates and will return a JSON encoded list with the data for body fat logs from the first provided date to the second provided day.
Example calls:
```php
$yesterday = Carbon\Carbon::yesterday();
$oneMonth = Carbon\Carbon::today()->subMonths(1);
$range = $fitbit->body()->fat()->getByDateRange($oneMonth, $yesterday);
```
Example formatted JSON output:
```json
{
   "fat":[
      {
         "date":"2019-07-24",
         "fat":12.9,
         "logId":1564012799000,
         "source":"API",
         "time":"23:59:59"
      },
      {
         "date":"2019-07-29",
         "fat":12.7,
         "logId":1564444799000,
         "source":"API",
         "time":"23:59:59"
      },
      {
         "date":"2019-08-01",
         "fat":12.1,
         "logId":1564703999000,
         "source":"API",
         "time":"23:59:59"
      },
      {
         "date":"2019-08-05",
         "fat":13,
         "logId":1565049599000,
         "source":"API",
         "time":"23:59:59"
      },
      {
         "date":"2019-08-08",
         "fat":12.4,
         "logId":1565308799000,
         "source":"API",
         "time":"23:59:59"
      },
      {
         "date":"2019-08-18",
         "fat":12.4,
         "logId":1566172799000,
         "source":"API",
         "time":"23:59:59"
      }
   ]
}
```
## Log Body Fat
[Log Body Fat reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/body/#log-body-fat).

This function will receive a [Log](https://github.com/namelivia/fitbit-http-php/wiki/Fat#log) instance and will create a log entry on the user's body fat logs.

Example call:
```php
$newLog = new \Namelivia\Fitbit\Body\Fat\Log(1250, Carbon\Carbon::now());
$addedLog = $fitbit->body()->fat()->add($newLog);
```
Example formatted JSON output:
```json
{
   "fatLog":{
      "date":"2019-08-22",
      "fat":12.5,
      "logId":1566462457000,
      "source":"api",
      "time":"08:27:37"
   }
}
```
## Delete Body Fat Log
[Delete Body Fat Log reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/body/#delete-body-fat-log).

This function takes an log id string and will remove the log with the given ID from a user's list of body fat logs. This function will always return an empty string.

Example call:
```php
$fitbit->body()->fat()->remove("23225308363");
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
Represents a body fat measurement to be logged on the user's body fat log, the values passed to the constructor are `fat` and `dateTime`.
Example:

```php
$newLog = new \Namelivia\Fitbit\Body\Fat\Log(1250, Carbon\Carbon::now());
```