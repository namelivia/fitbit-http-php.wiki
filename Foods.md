## Get Locales
[Get Locales reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/food-logging/#get-food-locales).

This function will return the food locales that the user may choose to search, log, and create food in.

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

This function will  returns a list of all valid Fitbit food units in the format requested.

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