## Get Water Goal
[Get Water Goal reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/food-logging/#get-water-goal).

This function returns a user's current water consumption goal in the format requested.

Example call:
```php
$fitbit->food()->waterGoals()->get();
```
Example formatted JSON output:
```json
{
   "goal":{
      "goal":10,
      "startDate":"2019-09-17"
   }
}
```
## Update Water Goal
[Update Water Goal reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/food-logging/#update-water-goal).

This function gets an implementation of [WaterGoal](https://dev.fitbit.com/build/reference/web-api/food-logging/#update-water-goal), updates or creates a user's water consumption goal, and returns a response in the format requested.

Example call:
```php
$newGoal = new \Namelivia\Fitbit\Food\Water\WaterGoal(55);
$fitbit->food()->waterGoals()->update($newGoal);
```
Example formatted JSON output:
```json
{
   "goal":{
      "goal":5,
      "startDate":"2019-09-17"
   }
}
```
## Water Goal
An `WaterGoal` represents a water consumtion goal, `target` value is required.

Example:

```php
new \Namelivia\Fitbit\Food\Water\WaterGoal(55);
```