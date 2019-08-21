## Get Body Goals
[Get Body Goals reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/body/#get-body-goals).

This function will receive a [Goal Type](https://github.com/namelivia/fitbit-http-php/wiki/Body-Goals#Goal-Type) instance and will return a JSON string containing a user's current goal for the type requested.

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

This function creates or updates the user's fat percentage goal receives an integer representing the percentage multiplied by 100, a value of 800 will set the percentage to 8%, a value of 1254 will set it to 12.55%, it will return the updated goa.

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

## Period
A period represents the period for the goals to be set, it can be *daily* or *weekly*.
To create a period instance either the `Period::DAILY` or `Period::WEEKLY` constants must be passed to the constructor.
Examples:
```php
$dailyPeriod = new \Namelivia\Fitbit\Activity\Goals\Period(\Namelivia\Fitbit\Activity\Goals\Period::DAILY);
$weeklyPeriod = new \Namelivia\Fitbit\Activity\Goals\Period(\Namelivia\Fitbit\Activity\Goals\Period::WEEKLY);
```

## Goal
A goal represents a set of values to be set as goals for the user activity, the values are passed to the constructor are `Active Minutes`, `CaloriesOut`, `Distance`, `Floors`, `Steps` and are optional so their values can be `null`.

Examples:

```php
$goal = new \Namelivia\Fitbit\Activity\Goals\Goal(30, 2704, 805, 10, 8000);
$goal = new \Namelivia\Fitbit\Activity\Goals\Goal(30, null, 805, null, null);
```