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
## Get Meal
[Get Meal reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/food-logging/#get-meal).

This function gets a meal id string and retrieves a meal for the id.

Example call:
```php
$fitbit->food()->meals()->get('274653805');
```
Example formatted JSON output:
```json
{
   "meal":{
      "description":"This is a test meal",
      "id":274653805,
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
## Create Meal
[Create Meal reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/food-logging/#create-meal).

This function gets a [Meal](https://github.com/namelivia/fitbit-http-php/wiki/Meals#meal) instance and creates a meal with the given set of foods.

Example call:
```php
$newMeal = (new \Namelivia\Fitbit\Food\Meals\Meal('myMeal', 'This is a test meal'))->addFood(
  new \Namelivia\Fitbit\Food\Meals\MealFood('536870130', '16053', 210)
);
$fitbit->food()->meals()->create($newMeal);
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
## Edit Meal
[Edit Meal reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/food-logging/#edit-meal).

This function gets a string with the id of the meal that will be edited and an instance of [Meal](https://github.com/namelivia/fitbit-http-php/wiki/Meals#meal) and will edit the meal entry with the new meal information provided.

Example call:
```php
$editedMeal = (new \Namelivia\Fitbit\Food\Meals\Meal('editedMeal', 'This is a test meal'))->addFood(
  new \Namelivia\Fitbit\Food\Meals\MealFood($foodId, $unitId, 210)
);
$fitbit->food()->meals()->edit('274698387', $editedMeal);

```
Example formatted JSON output:
```json
{
   "meal":{
      "description":"This is a test meal",
      "id":274698387,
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
      "name":"editedMeal"
   }
}
```

## Delete Meal
[Delete Meal reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/food-logging/#delete-meal).

This function gets a meal id string and deletes a user's meal with the given meal id.

Example call:
```php
$fitbit->food()->meals()->remove('274682175');
```
Example formatted JSON output:
```json
""
```

## Meal
A `Meal` represents a meal a user had, the constructor needed parameters are `name` and `description` it can contain zero or more [MealFood](https://github.com/namelivia/fitbit-http-php/wiki/Meals#mealfood) instances that can be added by calling the `addFood` method on the meal instance. In the following example we will create a meal with just one [MealFood](https://github.com/namelivia/fitbit-http-php/wiki/Meals#mealfood).

Example:

```php
$newMeal = (new \Namelivia\Fitbit\Food\Meals\Meal('myMeal', 'This is a test meal'))->addFood(
  new \Namelivia\Fitbit\Food\Meals\MealFood('536870130', '16053', 210)
);
```

## MealFood
A `MealFood` represents a food that is part of a [Meal](https://github.com/namelivia/fitbit-http-php/wiki/Meals#meal), it has three parameters that need to be passed to the constructor, `foodId`, `unitId` and `amount` that will be divided by 100. 
Example:

```php
new \Namelivia\Fitbit\Food\Meals\MealFood('536870130', '16053', 210)
```