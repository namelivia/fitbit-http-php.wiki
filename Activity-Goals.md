## Get Activity Goals
[Get Activity Goals reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/activity/#get-activity-goals).

This function will receive a either a weekly or a daily input constant and will return a JSON string containing a user's current daily or weekly activity goals.
Only the current goals are returned.
Floors goal only returned for users who currently or have previously paired a Fitbit device with an altimeter.
Calories out goal represents either dynamic daily target from the Premium trainer plan or manual calorie burn goal.
The possible inputs are:
```
new \Namelivia\Fitbit\Activity\Goals\Period(\Namelivia\Fitbit\Activity\Goals\Period::DAILY)
new \Namelivia\Fitbit\Activity\Goals\Period(\Namelivia\Fitbit\Activity\Goals\Period::WEEKLY)
```
The default daily goal values are:

10 floors.
30 active minutes.
Calories out is user specific, which accounts for BMR.

Example call:
```php
$period = new \Namelivia\Fitbit\Activity\Goals\Period(\Namelivia\Fitbit\Activity\Goals\Period::DAILY);
$goals = $goals->get($period);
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
## Update Activity Goals
[Update Activity Goals reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/activity/#update-activity-goals).

This function will receive a either a weekly or a daily input constant and will return a JSON string containing a user's current daily or weekly activity goals.
Only the current goals are returned.
Floors goal only returned for users who currently or have previously paired a Fitbit device with an altimeter.
Calories out goal represents either dynamic daily target from the Premium trainer plan or manual calorie burn goal.
The possible inputs are:
```
new \Namelivia\Fitbit\Activity\Goals\Period(\Namelivia\Fitbit\Activity\Goals\Period::DAILY)
new \Namelivia\Fitbit\Activity\Goals\Period(\Namelivia\Fitbit\Activity\Goals\Period::WEEKLY)
```
The default daily goal values are:

10 floors.
30 active minutes.
Calories out is user specific, which accounts for BMR.

Example call:
```php
$period = new \Namelivia\Fitbit\Activity\Goals\Period(\Namelivia\Fitbit\Activity\Goals\Period::DAILY);
$goals = $goals->get($period);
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