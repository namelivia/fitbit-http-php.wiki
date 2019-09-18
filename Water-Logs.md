## Get Water Logs
[Get Water Logs reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/food-logging/#get-water-logs).

This function gets a [Carbon](https://carbon.nesbot.com/) date and retrieves a summary and list of a user's water log entries for a given day in the format requested.

Example call:
```php
$yesterday = Carbon\Carbon::yesterday();
$fitbit->food()->waterLogs()->get($yesterday);
```
Example formatted JSON output:
```json
{
   "summary":{
      "water":0
   },
   "water":[

   ]
}
```

## Log Water
[Log Water reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/food-logging/#log-water).

This function gets a [Log](https://github.com/namelivia/fitbit-http-php/wiki/Water-Logs#log) instance and creates a water log entry on the users water log records.

Example call:
```php
$newLog = new Namelivia\Fitbit\Food\Water\Log(
  Carbon\Carbon::now(),
  12
);
$fitbit->food()->waterLogs()->add($newLog);
```
Example formatted JSON output:
```json
{
   "waterLog":{
      "amount":1.2000000476837158,
      "logId":6614459529
   }
}
```

## Update Water Log
[Update Water Log reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/food-logging/#update-water-log).

This function gets a string representing the log id and an [UpdatedLog](https://github.com/namelivia/fitbit-http-php/wiki/Water-Logs#updated-log) instance and updates the corresponding a water log entry with the updated log information.

Example call:
```php
$updatedLog = new Namelivia\Fitbit\Food\Water\UpdatedLog(
  36
);
$fitbit->food()->waterLogs()->update('6613588966', $updatedLog);
```
Example formatted JSON output:
```json
{
   "waterLog":{
      "amount":3.5999999046325684,
      "logId":6613588966
   }
}
```

## Delete Water Log
[Delete Water Log reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/food-logging/#delete-water-log).

This function gets the water log id and deletes the log entry from the users water log records.

Example call:
```php
$fitbit->food()->waterLogs()->remove('6613588938');
```
Example formatted JSON output:
```json
""
```

## Log
A `Log` represents a water consumption log entry to logged on the user water log, the values passed to the constructor are `date` and `amount`, optionally a [Unit](https://github.com/namelivia/fitbit-http-php/wiki/Water-Logs#unit) value can be passed as well.

Example:

```php
$newLog = new Namelivia\Fitbit\Food\Water\Log(
  Carbon\Carbon::now(),
  12,
  new Namelivia\Fitbit\Food\Water\Unit(\Namelivia\Fitbit\Food\Water\Unit::CUP)
);
```

## Updated Log
An `UpdatedLog` represents a water consumption log data update for an entry on the water consumption log, the value passed to the constructor is `amount`, optionally a [Unit](https://github.com/namelivia/fitbit-http-php/wiki/Water-Logs#unit) value can be passed as well.

Example:

```php
$updatedLog = new Namelivia\Fitbit\Food\Water\UpdatedLog(
  12,
  new Namelivia\Fitbit\Food\Water\Unit(\Namelivia\Fitbit\Food\Water\Unit::MILIMETER)
);
```
## Unit
A `Unit` represents a valid unit for the water to be measured. There are three available units.

Possible values are:
```php
\Namelivia\Fitbit\Food\Water\Unit::MILIMETER
\Namelivia\Fitbit\Food\Water\Unit::FUILD_OUNCE
\Namelivia\Fitbit\Food\Water\Unit::CUP
```