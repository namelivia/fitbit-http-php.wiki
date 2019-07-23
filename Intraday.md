## Intraday
[Intraday reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/activity/#get-activity-intraday-time-series).

These set of functions are used to query the Intraday Time Series data, there are several particularities for these set of data so reading the official reference for the endpoint on the link above is encouraged.

### getForOneDay
This function will receive a [Resource](https://github.com/namelivia/fitbit-http-php/wiki/Time-Series#resource), a [Carbon](https://carbon.nesbot.com/) date, and a [Period](https://github.com/namelivia/fitbit-http-php/wiki/Time-Series#period) and will return a JSON encoded list with the data for the requested resource during the provided period from the provided date.
Example call:
```php
$resource = new \Namelivia\Fitbit\Activity\Resource\Resource(\Namelivia\Fitbit\Activity\Resource\Resource::CALORIES);
$detailLevel = new \Namelivia\Fitbit\Activity\DetailLevel(\Namelivia\Fitbit\Activity\DetailLevel::ONE_MINUTE);
$yesterday = Carbon\Carbon::yesterday();

$intraday = $fitbit->activities()->intraday()->getForOneDay(
  $yesterday,
  $resource,
  $detailLevel
);
```
Example formatted JSON output:
```json
```

### getForOneDayAndTimeRange
This function will receive a [Resource](https://github.com/namelivia/fitbit-http-php/wiki/Time-Series#resource), a [Carbon](https://carbon.nesbot.com/) date, and a [Period](https://github.com/namelivia/fitbit-http-php/wiki/Time-Series#period) and will return a JSON encoded list with the data for the requested resource during the provided period from the provided date.
Example call:
```php
$resource = new \Namelivia\Fitbit\Activity\Resource\Resource(\Namelivia\Fitbit\Activity\Resource\Resource::CALORIES);
$detailLevel = new \Namelivia\Fitbit\Activity\DetailLevel(\Namelivia\Fitbit\Activity\DetailLevel::ONE_MINUTE);
$yesterday = Carbon\Carbon::yesterday();
$oneHourAgo = Carbon\Carbon::now()->subHours(1);
$twoHoursAgo = Carbon\Carbon::now()->subHours(2);

$intraday = $fitbit->activities()->intraday()->getForOneDayAndTimeRange(
  $yesterday,
  $twoHoursAgo,
  $oneHourAgo,
  $resource,
  $detailLevel
);
```
Example formatted JSON output:
```json
```

### getForADateRange
This function will receive a [Resource](https://github.com/namelivia/fitbit-http-php/wiki/Time-Series#resource), a [Carbon](https://carbon.nesbot.com/) date, and a [Period](https://github.com/namelivia/fitbit-http-php/wiki/Time-Series#period) and will return a JSON encoded list with the data for the requested resource during the provided period from the provided date.
Example call:
```php
$resource = new \Namelivia\Fitbit\Activity\Resource\Resource(\Namelivia\Fitbit\Activity\Resource\Resource::CALORIES);
$detailLevel = new \Namelivia\Fitbit\Activity\DetailLevel(\Namelivia\Fitbit\Activity\DetailLevel::ONE_MINUTE);
$yesterday = Carbon\Carbon::yesterday();

$intraday = $fitbit->activities()->intraday()->getForADateRange(
  Carbon\Carbon::today()->subMonths(1),
  $yesterday,
  $resource,
  $detailLevel
);
```
Example formatted JSON output:
```json
```


### getForADateTimeRange
This function will receive a [Resource](https://github.com/namelivia/fitbit-http-php/wiki/Time-Series#resource), a [Carbon](https://carbon.nesbot.com/) date, and a [Period](https://github.com/namelivia/fitbit-http-php/wiki/Time-Series#period) and will return a JSON encoded list with the data for the requested resource during the provided period from the provided date.
Example call:
```php
$resource = new \Namelivia\Fitbit\Activity\Resource\Resource(\Namelivia\Fitbit\Activity\Resource\Resource::CALORIES);
$detailLevel = new \Namelivia\Fitbit\Activity\DetailLevel(\Namelivia\Fitbit\Activity\DetailLevel::ONE_MINUTE);

$intraday = $fitbit->activities()->intraday()->getForADateTimeRange(
  Carbon\Carbon::today()->addHours(2),
  Carbon\Carbon::now(),
  $resource,
  $detailLevel
);

```
Example formatted JSON output:
```json
```