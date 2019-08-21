## Get Body Weight Logs
[Get Body Weight Logs reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/body/#get-body-weight-logs).

These two functions will get a list of body weight logs for a defined period of time.

### getByPeriod
This function will receive a [Carbon](https://carbon.nesbot.com/) date, and a [Period](https://github.com/namelivia/fitbit-http-php/wiki/Weight#period) and will return a JSON encoded list with the data for body weight logs during the provided period from the provided date.

Example call:
```php
$period = new \Namelivia\Fitbit\Body\Period(\Namelivia\Fitbit\Body\Period::ONE_WEEK);
$series = $fitbit->body()->weight()->getByPeriod($yesterday, $period);
```
Example formatted JSON output:
```json
```
### getByDateRange
This function will receive two [Carbon](https://carbon.nesbot.com/) dates and will return a JSON encoded list with the data for body weight logs from the first provided date to the second provided day.
Example calls:
```php
$yesterday = Carbon\Carbon::yesterday();
$oneMonth = Carbon\Carbon::today()->subMonths(1);
$range = $fitbit->body()->weight()->getByDateRange($oneMonth, $yesterday);
```
Example formatted JSON output:
```json
```
## Period
A `Period` represents a valid period of time for querying series data.

Possible values are:
```php
\Namelivia\Fitbit\Body\Period::ONE_DAY
\Namelivia\Fitbit\Body\Period::SEVEN_DAYS
\Namelivia\Fitbit\Body\Period::THIRTY_DAYS
\Namelivia\Fitbit\Body\Period::ONE_WEEK
\Namelivia\Fitbit\Body\Period::ONE_MONTH
\Namelivia\Fitbit\Body\Period::THREE_MONTHS
\Namelivia\Fitbit\Body\Period::SIX_MONTHS
\Namelivia\Fitbit\Body\Period::ONE_YEAR
\Namelivia\Fitbit\Body\Period::MAX_PERIOD
```