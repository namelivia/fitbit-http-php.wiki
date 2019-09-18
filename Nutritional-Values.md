For both [Food](https://github.com/namelivia/fitbit-http-php/wiki/Foods#food) and [PrivateFoodLog](https://github.com/namelivia/fitbit-http-php/wiki/Food-Logs#privatefoodlog) instances a `NutritionalValues` instance can be passed using their `setNutritionalValues` method, however Fitbit's API would ignore some specific nutritional values for the `PrivateFoodLog`.

`NutritionalValues` represents a list of available nutritional values that can be set by calling it's setter functions for every available nutritional value, these functions are:
```php
 public function setCaloriesFromFat(int $caloriesFromFat)
 public function setTotalFat(int $totalFat)
 public function setTransFat(int $transFat)
 public function setSaturatedFat(int $saturatedFat)
 public function setCholesterol(int $cholesterol)
 public function setSodium(int $sodium)
 public function setPotassium(int $potassium)
 public function setTotalCarbohydrate(int $totalCarbohydrate)
 public function setDietaryFiber(int $zinc)
 public function setSugars(int $sugars)
 public function setProtein(int $protein)
 public function setVitaminA(int $vitaminA)
 public function setVitaminB6(int $vitaminB6)
 public function setVitaminB12(int $vitaminB12)
 public function setVitaminC(int $vitaminC)
 public function setVitaminD(int $vitaminD)
 public function setVitaminE(int $vitaminE)
 public function setBiotin(int $biotin)
 public function setFolicAcid(int $folicAcid)
 public function setNiacin(int $niacin)
 public function setPantothenicAcid(int $pantothenicAcid)
 public function setRiboflavin(int $riboflavin)
 public function setThiamin(int $thiamin)
 public function setCalcium(int $calcium)
 public function setCopper(int $copper)
 public function setIron(int $iron)
 public function setMagnesium(int $magnesium)
 public function setPhosphorus(int $phosphorus)
 public function setIodine(int $iodine)
 public function setZinc(int $zinc)
```

So for setting a nutritional values configuration having zinc, iodine and iron would be.
Example:
```php
$nutritionalValues = (new \Namelivia\Fitbit\Food\Foods\NutritionalValues())
  ->setZinc(12)
  ->setIodine(12)
  ->setIron(10);
```