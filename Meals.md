## Get Meals
[Get Meals reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/food-logging/#get-meals).

This function returns a list of meals created by user in his or her food log in the format requested. Meals in the list provide a quick way to log several foods at a time.

Example call:
```php
$fitbit->food()->meals()->all();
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