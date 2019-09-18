## Get Locales
[Get Locales reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/food-logging/#get-food-locales).

This function returns the food locales that the user may choose to search, log, and create food in.

Example call:
```php
$fitbit->food()->foods()->getLocales();
```
Example formatted JSON output:
> array abbreviated, just including the first and last elements.
```json
[
   {
      "barcode":true,
      "imageUpload":true,
      "label":"United States",
      "value":"en_US"
   },
   {
      "barcode":true,
      "imageUpload":false,
      "label":"Canada (Français)",
      "value":"fr_CA"
   }
]
```
## Get Units
[Get Units reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/food-logging/#get-food-units).

This function returns a list of all valid Fitbit food units in the format requested.

Example call:
```php
$fitbit->food()->foods()->getUnits();
```
Example formatted JSON output:
> array abbreviated, just including the first and last elements.
```json
[
   {
      "id":1,
      "name":"almond",
      "plural":"almonds"
   },
   {
      "id":557,
      "name":"bowl of rice",
      "plural":"bowls of rice"
   }
]
```
## Search Food
[Search Food reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/food-logging/#search-foods).

This function recieves a string containing a query and returns a list of public foods from Fitbit foods database and private foods the user created in the format requested.
Example call:
```php
$fitbit->food()->foods()->search('mango');
```
Example formatted JSON output:
> `foods` array abbreviated, just including the first and last elements.
```json
{
   "foods":[
      {
         "accessLevel":"PUBLIC",
         "brand":"",
         "calories":107,
         "defaultServingSize":1,
         "defaultUnit":{
            "id":16048,
            "name":"taza, con rodajas",
            "plural":"taza, con rodajas"
         },
         "foodId":536858455,
         "isGeneric":false,
         "locale":"es_ES",
         "name":"Mangos",
         "units":[
            16048,
            147,
            18121,
            16001
         ]
      },
      {
         "accessLevel":"PUBLIC",
         "brand":"Carrefour",
         "calories":41,
         "defaultServingSize":1,
         "defaultUnit":{
            "id":26717,
            "name":"porci&#243;n",
            "plural":"porci&#243;n"
         },
         "foodId":697586152,
         "isGeneric":false,
         "locale":"es_ES",
         "name":"Brotes De Judía Mungo",
         "units":[
            26717,
            147
         ]
      }
   ]
}
```
## Get Recent Foods
[Get Recent Foods reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/food-logging/#get-recent-foods).

This function returns the a list of a user's recent foods in the format requested. A recent food provides a quick way to log the food.
Example call:
```php
$fitbit->food()->foods()->recent();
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
## Get Frequent Foods
[Get Recent Foods reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/food-logging/#get-recent-foods).

This function returns a list of a user's frequent foods in the format requested. A frequent food in the list provides a quick way to log the food.
Example call:
```php
$fitbit->food()->foods()->frequent();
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
## Get Food
[Get Food reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/food-logging/#get-food).

This function recieves a string value and returns the details of a specific food in the Fitbit food database or a private food the authorized user has entered in the format requested.

Example call:
```php
$fitbit->food()->foods()->get('536870130');
```
Example formatted JSON output:
```json
{
   "food":{
      "accessLevel":"PUBLIC",
      "brand":"Don simon",
      "calories":22,
      "defaultServingSize":1,
      "defaultUnit":{
         "id":16053,
         "name":"porción",
         "plural":"porción"
      },
      "foodId":536870130,
      "isGeneric":false,
      "locale":"es_ES",
      "name":"Zumo de Mango y Manzana",
      "servings":[
         {
            "multiplier":1,
            "servingSize":1,
            "unit":{
               "id":16053,
               "name":"porción",
               "plural":"porción"
            },
            "unitId":16053
         },
         {
            "multiplier":1,
            "servingSize":100,
            "unit":{
               "id":209,
               "name":"ml",
               "plural":"ml"
            },
            "unitId":209
         },
         {
            "multiplier":10,
            "servingSize":1,
            "unit":{
               "id":189,
               "name":"litro",
               "plural":"litros"
            },
            "unitId":189
         },
         {
            "multiplier":0.29573529958724976,
            "servingSize":1,
            "unit":{
               "id":128,
               "name":"fl oz",
               "plural":"fl oz"
            },
            "unitId":128
         },
         {
            "multiplier":0.049289215356111526,
            "servingSize":1,
            "unit":{
               "id":364,
               "name":"cucharadita",
               "plural":"cucharaditas"
            },
            "unitId":364
         },
         {
            "multiplier":0.14786764979362488,
            "servingSize":1,
            "unit":{
               "id":349,
               "name":"cuch. sop.",
               "plural":"cuch. sop."
            },
            "unitId":349
         },
         {
            "multiplier":2.365882396697998,
            "servingSize":1,
            "unit":{
               "id":91,
               "name":"taza",
               "plural":"tazas"
            },
            "unitId":91
         },
         {
            "multiplier":4.731764793395996,
            "servingSize":1,
            "unit":{
               "id":256,
               "name":"pinta",
               "plural":"pintas"
            },
            "unitId":256
         },
         {
            "multiplier":9.463529586791992,
            "servingSize":1,
            "unit":{
               "id":279,
               "name":"cuarto de galón",
               "plural":"cuartos de galón"
            },
            "unitId":279
         },
         {
            "multiplier":0.10000000149011612,
            "servingSize":1,
            "unit":{
               "id":401,
               "name":"cl",
               "plural":"cl"
            },
            "unitId":401
         }
      ],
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
}
```
## Create Food
[Create Food reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/food-logging/#create-food).

This function recieves an instance of [Food](https://github.com/namelivia/fitbit-http-php/wiki/Foods#food), creates a new private food for a user and returns a response in the format requested.

Example call:
```php
$newFood = new \Namelivia\Fitbit\Food\Foods\Food(
  'testFood',
  '123',
  '1',
  2500,
  new \Namelivia\Fitbit\Food\Foods\FormType(\Namelivia\Fitbit\Food\Foods\FormType::DRY),
  'This is just a test food'
);
$fitbit->food()->foods()->create($newFood);
```
Example formatted JSON output:
```json
{
   "food":{
      "accessLevel":"PRIVATE",
      "brand":"",
      "calories":2500,
      "creatorEncodedId":"6Y4RCW",
      "defaultServingSize":1,
      "defaultUnit":{
         "id":123,
         "name":"fan-fillet",
         "plural":"fan-fillets"
      },
      "foodId":759447733,
      "isGeneric":false,
      "name":"testFood",
      "nutritionalValues":{
         "biotin":0,
         "calcium":0,
         "calories":2500,
         "caloriesFromFat":0,
         "cholesterol":0,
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
         "protein":0,
         "riboflavin":0,
         "saturatedFat":0,
         "sodium":0,
         "sugars":0,
         "thiamin":0,
         "totalCarbohydrate":0,
         "totalFat":0,
         "transFat":0,
         "vitaminA":0,
         "vitaminB12":0,
         "vitaminB6":0,
         "vitaminC":0,
         "vitaminD":0,
         "vitaminE":0,
         "zinc":0
      },
      "servings":[
         {
            "multiplier":1,
            "servingSize":1,
            "unit":{
               "id":123,
               "name":"fan-fillet",
               "plural":"fan-fillets"
            },
            "unitId":123
         }
      ],
      "units":[
         123
      ]
   }
}
```
## Delete Food
[Delete Food reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/food-logging/#delete-custom-food).

This function receives a custom food id and deletes it for a user and returns an empty string.

Example call:
```php
$fitbit->food()->foods()->remove('759447733');
```
Example output:
```
""
```
## Food
A `Food` represents a custom user added Food the values passed to the constructor are `name`, `defaultFoodMeasurementUnitId`, `defaultServingSize` and `calories`. `formType` and `description` are optional so their values can be `null`. `formType` is an instance of [FormType](https://github.com/namelivia/fitbit-http-php/wiki/Foods#formtype). A Food instance [NutritionalValues](https://github.com/namelivia/fitbit-http-php/wiki/Nutritional-Values) can also be set by calling the `setNutritionalValues` method.

Example:

```php
$nutritionalValues = (new \Namelivia\Fitbit\Food\Foods\NutritionalValues())
  ->setCopper(12)
  ->setIron(10)
  ->setProtein(99)
  ->setVitaminA(686);
(new \Namelivia\Fitbit\Food\Foods\Food(
  'testFood',
  '123',
  '1',
  2500,
  new \Namelivia\Fitbit\Food\Foods\FormType(\Namelivia\Fitbit\Food\Foods\FormType::DRY),
  'This is just a test food'
))->setNutritionalValues($nutritionalValues);
```
## FormType
A `FormType` represents the valid form types a custom food can have. There are just two types of them.
Possible values are:
```php
\Namelivia\Fitbit\Food\Foods\FormType::DRY
\Namelivia\Fitbit\Food\Foods\FormType::LIQUID
```