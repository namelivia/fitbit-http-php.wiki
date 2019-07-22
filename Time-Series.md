## Get Activity Time Series
[Get Activity Time Series reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/activity/#get-activity-time-series).

These two functions will get a list of activities for a defined period of time.

### getByPeriod
This function will receive a [Resource](https://carbon.nesbot.com/), a [Carbon](https://carbon.nesbot.com/) date, and a [Carbon](https://carbon.nesbot.com/) and will return a JSON encoded list with the data for the requested resource during the provided period from the provided date.
Example calls:
```php
$resource = new \Namelivia\Fitbit\Activity\Resource\TrackerResource(\Namelivia\Fitbit\Activity\Resource\TrackerResource::CALORIES);
$period = new \Namelivia\Fitbit\Activity\Period(\Namelivia\Fitbit\Activity\Period::ONE_DAY);
$series = $fitbit->activities()->timeSeries()->getByPeriod($resource, $yesterday, $period);
```
Example formatted JSON outputs:
```json
{"activities-tracker-calories":[{"dateTime":"2019-07-21","value":"3097"}]}
```