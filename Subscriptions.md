## Getting a list of Subscriptions
[Getting a list of Subscriptions on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/subscriptions/#getting-a-list-of-subscriptions).

These two functions will get a list of a user's subscriptions for your application.

### getAll

This functions gets subscriptions for all collections.

Example call:
```php
$fitbit->subscriptions()->subscriptions()->getAll()
```
Example formatted JSON output:
```json
{
    "collectionType": "activities",
    "ownerId": "22PT4L",
    "ownerType": "user",
    "subscriberId": "3",
    "subscriptionId": "123"
}
```

### getCollection

This function recieves a [CollectionPath](https://github.com/namelivia/fitbit-http-php/wiki/Subscriptions#collectionpath) and gets subscriptions for that collection.

Example call:
```php
$fitbit->subscriptions()->subscriptions()->getCollection(
    new \Namelivia\Fitbit\Subscriptions\CollectionPath(\Namelivia\Fitbit\Subscriptions\CollectionPath::ACTIVITIES)
)
```
Example formatted JSON output:
```json
{
    "collectionType": "activities",
    "ownerId": "22PT4L",
    "ownerType": "user",
    "subscriberId": "3",
    "subscriptionId": "123"
}
```

## Add a subscription
[Add a subscription reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/subscriptions/#adding-a-subscription).

These two function will add a subscription to all collections.

### addAll

This function gets a subscriptionId and will add a subscription to all collections.

Example call:
```php
$fitbit->subscriptions()->subscriptions()->addAll('320');
```
Example formatted JSON output:
```json
{
    "collectionType": "activities",
    "ownerId": "22PT4L",
    "ownerType": "user",
    "subscriberId": "3",
    "subscriptionId": "123"
}
```

### addCollection

This function gets a subscriptionId and a valid [CollectionPath](https://github.com/namelivia/fitbit-http-php/wiki/Subscriptions#collectionpath) and will add a subscription to the specified collection.

Example call:
```php
$fitbit->subscriptions()->subscriptions()->addCollection(
    '320',
    new \Namelivia\Fitbit\Subscriptions\CollectionPath(\Namelivia\Fitbit\Subscriptions\CollectionPath::ACTIVITIES)
)
```
Example formatted JSON output:
```json
{
    "collectionType": "activities",
    "ownerId": "22PT4L",
    "ownerType": "user",
    "subscriberId": "3",
    "subscriptionId": "123"
}
```

## Delete a Subscription
[Delete a subscription reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/subscriptions/#deleting-a-subscription).

These two function gets will remove a subscription from collections.

### removeAll

This function gets a subscriptionId and will remove a subscription from all collections.

Example call:
```php
$fitbit->subscriptions()->subscriptions()->removeAll('320');
```
Example output:
```json
""
```
### RemoveCollection

This function gets a subscriptionId and a valid [CollectionPath](https://github.com/namelivia/fitbit-http-php/wiki/Subscriptions#collectionpath) and will remove a subscription from the specified collection.

Example call:
```php
$fitbit->subscriptions()->subscriptions()->removeCollection(
    '320',
    new \Namelivia\Fitbit\Subscriptions\CollectionPath(\Namelivia\Fitbit\Subscriptions\CollectionPath::ACTIVITIES)
)
```
Example output:
```json
""
```
## CollectionPath
A `CollectionPath` represents a valid collection for the subscribers to subscrube. There are four available collections.

Possible values are:
```php
\Namelivia\Fitbit\Subscriptions\CollectionPath::ACTIVITIES
\Namelivia\Fitbit\Subscriptions\CollectionPath::BODY
\Namelivia\Fitbit\Subscriptions\CollectionPath::FOODS
\Namelivia\Fitbit\Subscriptions\CollectionPath::SLEEP
```