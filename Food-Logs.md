## Get Food Logs
[Get Food Logs reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/food-logging/#get-food-logs).

This function gets a [Carbon](https://carbon.nesbot.com/) date and retrieves a summary and list of a user's food log entries for a given day in the format requested.

Example call:
```php
$yesterday = Carbon\Carbon::yesterday();
$fitbit->food()->foodLogs()->get($yesterday);
```
Example formatted JSON output:
```json
{
   "foods":[

   ],
   "summary":{
      "calories":0,
      "carbs":0,
      "fat":0,
      "fiber":0,
      "protein":0,
      "sodium":0,
      "water":0
   }
}
```

## Log Food
[Log Food reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/food-logging/#approaches-to-logging-food).

This function gets a [Log](https://github.com/namelivia/fitbit-http-php/wiki/Food-Logs#log) instance and creates a food log entry on the users food log records.

Example call:
```php
$newLog = new Namelivia\Fitbit\Food\Log(
  Carbon\Carbon::now(),
  12
);
$fitbit->food()->logs()->add($newLog);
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

## Update Food Log
[Update Food Log reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/food-logging/#update-food-log).

This function gets a string representing the log id and an [UpdatedLog](https://github.com/namelivia/fitbit-http-php/wiki/Food-Logs#updated-log) instance and updates the corresponding a food log entry with the updated log information.

Example call:
```php
$updatedLog = new Namelivia\Fitbit\Food\Log\UpdatedLog(
  36
);
$fitbit->food()->logs()->update('6613588966', $updatedLog);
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

## Delete Food Log
[Delete Food Log reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/food-logging/#delete-food-log).

This function gets the food log id and deletes the log entry from the users food log records.

Example call:
```php
$fitbit->food()->logs()->remove('6613588938');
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
A `Unit` represents a valid for the water to be measured. There are three available units.

Possible values are:
```php
\Namelivia\Fitbit\Food\Water\Unit::MILIMETER
\Namelivia\Fitbit\Food\Water\Unit::FUILD_OUNCE
\Namelivia\Fitbit\Food\Water\Unit::CUP
```