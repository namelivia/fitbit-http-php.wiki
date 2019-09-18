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

This function gets an implementation of a FoodLog can can be either a [PublicFoodLog](https://github.com/namelivia/fitbit-http-php/wiki/Food-Logs#log) or a [PrivateFoodLog]() instance and creates a food log entry on the users food log records.

Example call:
```php
$publicLog = new \Namelivia\Fitbit\Food\Foods\PublicFoodLog(
  '536870130',
  new \Namelivia\Fitbit\Food\Foods\MealType(\Namelivia\Fitbit\Food\Foods\MealType::LUNCH),
  '16053',
  200,
  Carbon\Carbon::today(),
  false,
  2000
);
$fitbit->food()->logs()->add($publicLog);
```
Example formatted JSON output:
```json
{
   "foodDay":{
      "date":"2019-09-18",
      "summary":{
         "calories":44,
         "carbs":10.8,
         "fat":0,
         "fiber":0.2,
         "protein":0.4,
         "sodium":20,
         "water":2.4000000953674316
      }
   },
   "foodLog":{
      "isFavorite":false,
      "logDate":"2019-09-18",
      "logId":19248009524,
      "loggedFood":{
         "accessLevel":"PUBLIC",
         "amount":2,
         "brand":"Don simon",
         "calories":44,
         "foodId":536870130,
         "locale":"es_ES",
         "mealTypeId":3,
         "name":"Zumo de Mango y Manzana",
         "unit":{
            "id":16053,
            "name":"porción",
            "plural":"porción"
         },
         "units":[
            16053,
            209,
            189,
            128,
            364,
            349,
            91,
            256,
            279,
            401
         ]
      },
      "nutritionalValues":{
         "calories":44,
         "carbs":10.8,
         "fat":0,
         "fiber":0.2,
         "protein":0.4,
         "sodium":20
      }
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