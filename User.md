## Get Profile
[Get Profile reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/user/#get-profile).

### getByDateRange
This function will receive a [Resource](https://github.com/namelivia/fitbit-http-php/wiki/Time-Series#resource), and two [Carbon](https://carbon.nesbot.com/) dates and will return a JSON encoded list with the data for the requested resource from the first provided date to the second provided day.
Example calls:
```php
$yesterday = Carbon\Carbon::yesterday();
$oneMonth = Carbon\Carbon::today()->subMonths(1);
$range = $fitbit->activities()->timeSeries()->getByDateRange($resource, $oneMonth, $yesterday);
```
Example formatted JSON output:

> `activities-tracker-calories` array abbreviated, just including first and last element.
```json
{
   "activities-tracker-calories":[
      {
         "dateTime":"2019-06-22",
         "value":"3241"
      },
      {
         "dateTime":"2019-07-21",
         "value":"3097"
      }
   ]
}
```

## Get Badges
[Get Badges reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/user/#get-badges).

### getByDateRange
This function will receive a [Resource](https://github.com/namelivia/fitbit-http-php/wiki/Time-Series#resource), and two [Carbon](https://carbon.nesbot.com/) dates and will return a JSON encoded list with the data for the requested resource from the first provided date to the second provided day.
Example calls:
```php
$yesterday = Carbon\Carbon::yesterday();
$oneMonth = Carbon\Carbon::today()->subMonths(1);
$range = $fitbit->activities()->timeSeries()->getByDateRange($resource, $oneMonth, $yesterday);
```
Example formatted JSON output:

> `activities-tracker-calories` array abbreviated, just including first and last element.
```json
{
   "activities-tracker-calories":[
      {
         "dateTime":"2019-06-22",
         "value":"3241"
      },
      {
         "dateTime":"2019-07-21",
         "value":"3097"
      }
   ]
}
```
