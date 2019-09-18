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