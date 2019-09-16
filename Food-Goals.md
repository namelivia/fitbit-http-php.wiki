## Get Food Goals
[Get Food Goals reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/food-logging/#get-food-goals).

Description.

Example call:
```php
$fitbit->food()->goals()->get();
```
Example formatted JSON output:
```json
{
   "foodPlan":{
      "estimatedDate":"2018-05-13",
      "intensity":"KINDAHARD",
      "personalized":true
   },
   "goals":{
      "calories":1000
   }
}
```
## Update Food Goals
[Update Food Goals reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/food-logging/#update-food-goal).

Description.

Example call:
```php
$newGoal = new \Namelivia\Fitbit\Food\Foods\IntensityGoal(
  new \Namelivia\Fitbit\Food\Foods\Intensity(\Namelivia\Fitbit\Food\Foods\Intensity::KINDAHARD),
  true
);
$fitbit->food()->goals()->update($newGoal);
```
Example formatted JSON output:
```json
{
   "foodPlan":{
      "estimatedDate":"2019-09-27",
      "intensity":"KINDAHARD",
      "personalized":true
   },
   "goals":{
      "calories":1171
   }
}
```