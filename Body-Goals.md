## Get Body Goals
[Get Body Goals reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/body/#get-body-goals).

This function will receive a [Goal Type](https://github.com/namelivia/fitbit-http-php/wiki/Body-Goals#goal-type) instance and will return a JSON string containing a user's current goal for the type requested.

Example call:
```php
$goalType = new \Namelivia\Fitbit\Activity\Goals\Period(\Namelivia\Fitbit\Activity\Goals\Period::DAILY);
$goals = $fitbit->body()->goals()->get($goalType);
```
Example formatted JSON output:
```json
{
    "goal":{
        "startDate": "2015-01-15",
        "startWeight": "150",
        "weight": "140"
    }
}
```
## Update Body Fat Goal
[Update Body Fat Goal reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/body/#update-body-fat-goal).

This function receives an integer representing the percentage multiplied by 100, a value of 800 will set the percentage to 8%, a value of 1254 will set it to 12.55%, and will create or update the user's fat percentage goal, it will return the updated goal. 

Example call:
```php
$updatedFatGoal = $fitbit->body()->goals()->updateFat(1200);
```
Example formatted JSON output:
```json
{
  "goal":{
    "fat":12
  }
}
```

## Update Weight Goal
This function receives a [Weight Goal](https://github.com/namelivia/fitbit-http-php/wiki/Body-Goals#weight-goal) instance and will create or update the user's weight goal, it will return the updated goal.

Example call:
```php
$goal = new \Namelivia\Fitbit\Body\Goals\WeightGoal(Carbon::now(), 6370, 6300);
$updatedWeight = $fitbit->body()->goals()->updateWeight($goal);
```
Example formatted JSON output:
```json
{
   "goal":{
      "goalType":"LOSE",
      "startDate":"2019-08-21",
      "startWeight":63.7,
      "weight":63,
      "weightThreshold":0.05
   }
}
```

## Goal Type
A goal type represents the type for the goals to be set, it can be *weight* or *fat*.
To create a period instance either the `GoalType::WEIGHT` or `GoalType::FAT` constants must be passed to the constructor.
Examples:
```php
$fatGoal = new \Namelivia\Fitbit\Body\Goals\GoalType(\Namelivia\Fitbit\Body\Goals\GoalType::FAT);
$weightGoal = new \Namelivia\Fitbit\Body\Goals\GoalType(\Namelivia\Fitbit\Body\Goals\GoalType::WEIGHT);
```

## Weight Goal
An `WeightGoal` represents a goal for the user's weight to be achieved, it is composed by the following values that are passed to the constructor `startDate`, `startWeight`, `weight`.  Weight values are integer representing the weight multiplied by 100, a value of 6000 will set the weight to 60, a value of 6012 will set it to 60.12.

Example:

```php
$goal = new \Namelivia\Fitbit\Body\Goals\WeightGoal(Carbon\Carbon::now(), 6370, 6300);
```