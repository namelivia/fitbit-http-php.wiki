## Get Food Goals
[Get Food Goals reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/food-logging/#get-food-goals).

This function returns a user's current daily calorie consumption goal and/or food Plan in the format requested.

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
## Update Food Goal
[Update Food Goal reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/food-logging/#update-food-goal).

This function gets an implementation of FoodGoal that can be either an [IntensityGoal](https://github.com/namelivia/fitbit-http-php/wiki/Food-Goals#intensity-goal) or a [CaloriesGoal](https://github.com/namelivia/fitbit-http-php/wiki/Food-Goals#calories-goal) and updates or creates a user's daily calorie consumption goal or food plan and returns a response in the format requested.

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
## Intensity Goal
An `IntensityGoal` represents a food plan intensity goal, `intensity` and `personalized` values are required. `intensity` is an instance of [Intensity](https://github.com/namelivia/fitbit-http-php/wiki/Food-Goals#intensity)

Example:

```php
new \Namelivia\Fitbit\Food\Foods\IntensityGoal(
  new \Namelivia\Fitbit\Food\Foods\Intensity(\Namelivia\Fitbit\Food\Foods\Intensity::KINDAHARD),
  true
);
```
## Calories Goal
An `CaloriesGoal` represents a food plan calories goal, `calories` and `personalized` values are required.

Example:

```php
new \Namelivia\Fitbit\Food\Foods\CaloriesGoal(2500, true);
```

## Intensity
An `Intensity` represents a valid intensity level to be set for the food plan goal.
Possible values are:
```php
\Namelivia\Fitbit\Food\Foods\Intensity::MAINTENANCE
\Namelivia\Fitbit\Food\Foods\Intensity::EASIER
\Namelivia\Fitbit\Food\Foods\Intensity::MEDIUM
\Namelivia\Fitbit\Food\Foods\Intensity::KINDAHARD
\Namelivia\Fitbit\Food\Foods\Intensity::HARDER
```