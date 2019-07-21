## Get Activity Goals
[Get Activity Goals reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/activity/#get-activity-goals).

This function will receive a [Period](https://github.com/namelivia/fitbit-http-php/wiki/Activity-Goals#period) instance and will return a JSON string containing a user's current daily or weekly activity goals.
Only the current goals are returned.
Floors goal only returned for users who currently or have previously paired a Fitbit device with an altimeter.
Calories out goal represents either dynamic daily target from the Premium trainer plan or manual calorie burn goal.
The default daily goal values are 10 floors, 30 active minutes and calories out is user specific, which accounts for BMR.

Example call:
```php
$period = new \Namelivia\Fitbit\Activity\Goals\Period(\Namelivia\Fitbit\Activity\Goals\Period::DAILY);
$goals = $fitbit->activities()->goals()->get($period);
```
Example formatted JSON output:
```json
{
   "goals":{
      "activeMinutes":30,
      "caloriesOut":2000,
      "distance":5,
      "floors":3,
      "steps":2000
   }
}
```
## Update Activity Goals
[Update Activity Goals reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/activity/#update-activity-goals).

This function will receive a [Goal](https://github.com/namelivia/fitbit-http-php/wiki/Activity-Goals#goal) and a [Period](https://github.com/namelivia/fitbit-http-php/wiki/Activity-Goals#period) instance and creates or updates a user's daily activity goals for that period, then it will return the goals a JSON string. If the Goal contains `null` values these will not be set.

Example call:
```php
$period = new \Namelivia\Fitbit\Activity\Goals\Period(\Namelivia\Fitbit\Activity\Goals\Period::DAILY);
$newGoal = new \Namelivia\Fitbit\Activity\Goals\Goal(30 2704, 805, 10, 8000);
$updated = $fitbit->activities()->goals()->update($period, $newGoal);
```
Example formatted JSON output:
```json
{
   "goals":{
      "activeMinutes":30,
      "caloriesOut":2704,
      "distance":8.05,
      "floors":10,
      "steps":8000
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