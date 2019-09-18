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
   "meals":[
      {
         "description":"This is a test meal",
         "id":274682175,
         "mealFoods":[
            {
               "accessLevel":"PUBLIC",
               "amount":2.1,
               "brand":"Don simon",
               "calories":46,
               "foodId":536870130,
               "locale":"es_ES",
               "mealTypeId":7,
               "name":"Zumo de Mango y Manzana",
               "unit":{
                  "id":16053,
                  "name":"porción",
                  "plural":"porción"
               },
               "units":[
                  16053,
                  209,
                  189,
                  128,
                  364,
                  349,
                  91,
                  256,
                  279,
                  401
               ]
            }
         ],
         "name":"myMeal"
      }
   ]
}
```

## Create Meal
[Create Meal reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/food-logging/#create-meal).

This function creates a meal with the given food.

Example call:
```php
$newMeal = (new \Namelivia\Fitbit\Food\Meals\Meal('myMeal', 'This is a test meal'))->addFood(
  new \Namelivia\Fitbit\Food\Meals\MealFood($foodId, $unitId, 210)
);
$meal = $fitbit->food()->meals()->create($newMeal);
```
Example formatted JSON output:
```json
{
   "meal":{
      "description":"This is a test meal",
      "id":274682175,
      "mealFoods":[
         {
            "accessLevel":"PUBLIC",
            "amount":2.1,
            "brand":"Don simon",
            "calories":46,
            "foodId":536870130,
            "locale":"es_ES",
            "mealTypeId":7,
            "name":"Zumo de Mango y Manzana",
            "unit":{
               "id":16053,
               "name":"porción",
               "plural":"porción"
            },
            "units":[
               16053,
               209,
               189,
               128,
               364,
               349,
               91,
               256,
               279,
               401
            ]
         }
      ],
      "name":"myMeal"
   }
}
```