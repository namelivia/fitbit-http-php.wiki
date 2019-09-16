## Get Favorite Foods
[Get Favorite Activities reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/food-logging/#get-favorite-foods).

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
        "brand":"Philadelphia Brand",
        "calories":60,
        "defaultServingSize":2,
        "defaultUnit":{"id":349,"name":"tbsp","plural":"tbsp"},
        "foodId":12323,
        "name":"Cream Cheese, Ranch, Whipped",
        "servings":[
            {
                "multiplier":1,
                "servingSize":2,
                "unitId":349
                "unit":{"id":349,"name":"tbsp","plural":"tbsp"},
            },
            {
                "multiplier":1,
                "servingSize":0.7400000095367432,
                "unitId":226
            }
        ],
        "units":[349,364,226,180,147,389],
        "nutritionalValues":
                {
                    "biotin":0,
                    "calcium":0,
                    "calories":60,
                    "caloriesFromFat":52,
                    "cholesterol":15,
                    "copper":0,
                    "dietaryFiber":0,
                    "folicAcid":0,
                    "iodine":0,
                    "iron":0,
                    "magnesium":0,
                    "niacin":0,
                    "pantothenicAcid":0,
                    "phosphorus":0,
                    "potassium":0,
                    "protein":1,
                    "riboflavin":0,
                    "saturatedFat":3.5,
                    "sodium":150,
                    "sugars":1,
                    "thiamin":0,
                    "totalCarbohydrate":1,
                    "totalFat":6,
                    "transFat":0,
                    "vitaminA":300,
                    "vitaminB12":0,
                    "vitaminB6":0,
                    "vitaminC":0,
                    "vitaminD":0,
                    "vitaminE":0,
                    "zinc":0
                }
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