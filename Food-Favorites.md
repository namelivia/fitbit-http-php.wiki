## Get Favorite Foods
[Get Favorite Foods reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/food-logging/#get-favorite-foods).

This function will return  list of a user's favorite foods in the format requested as a JSON string.

Example call:
```php
 $fitbit->food()->favorites()->get();
```
Example formatted JSON output:
```json
[
   {
      "accessLevel":"PRIVATE",
      "amount":1,
      "brand":"",
      "calories":59,
      "foodId":25868,
      "mealTypeId":7,
      "name":"Papaya, Raw",
      "unit":{
         "id":319,
         "name":"small",
         "plural":"smalls"
      },
      "units":[
         319,
         204,
         179,
         91,
         256,
         279,
         226,
         180,
         147,
         389
      ]
   },
   {
      "accessLevel":"PUBLIC",
      "amount":1,
      "brand":"",
      "calories":154,
      "foodId":1182,
      "mealTypeId":7,
      "locale":"en_US",
      "name":"Yogurt, Lowfat",
      "unit":{
         "id":91,
         "name":"cup",
         "plural":"cups"
      },
      "units":[
         91,
         256,
         279,
         226,
         180,
         147,
         389
      ]
   }
]
```
## Add Favorite Food
[Add Favorite Food reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/food-logging/#add-favorite-food).

This function takes a food id integer and will add the activity with the given ID to user's list of favorite foods. It will always return an empty JSON string.

Example call:
```php
$fitbit->food()->favorites()->add('12323');
```
Example formatted JSON output:
```json
{}
```
## Delete Favorite Food
[Delete Favorite Fodd reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/food-logging/#delete-favorite-food).

This function takes a food id string and will remove the activity with the given ID from a user's list of favorite foods. This function will always return an empty string.

Example call:
```php
$fitbit->food()->favorites()->remove('12323');
```
Example output:
```json
""
```