## getProfile
[Get Profile reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/user/#get-profile).

This function will return a JSON encoded string containing the data for the current user.

Example call:
```php
$profile = $fitbit->user()->user()->getProfile();
```
Example formatted JSON output:

> `topBadges` array abbreviated, just including the first element.
```json
{
   "user":{
      "age":31,
      "ambassador":false,
      "avatar":"https://static0.fitbit.com/images/profile/defaultProfile_100.png",
      "avatar150":"https://static0.fitbit.com/images/profile/defaultProfile_150.png",
      "avatar640":"https://static0.fitbit.com/images/profile/defaultProfile_640.png",
      "averageDailySteps":10081,
      "clockTimeDisplayFormat":"24hour",
      "corporate":false,
      "corporateAdmin":false,
      "country":"ES",
      "dateOfBirth":"1987-12-31",
      "displayName":"José I.",
      "displayNameSetting":"name",
      "distanceUnit":"METRIC",
      "encodedId":"6Y4RCW",
      "familyGuidanceEnabled":false,
      "features":{
         "exerciseGoal":true
      },
      "foodsLocale":"es_ES",
      "fullName":"José Ignacio",
      "gender":"MALE",
      "glucoseUnit":"METRIC",
      "height":175,
      "heightUnit":"METRIC",
      "isChild":false,
      "locale":"es_ES",
      "memberSince":"2018-11-02",
      "mfaEnabled":false,
      "offsetFromUTCMillis":7200000,
      "startDayOfWeek":"MONDAY",
      "strideLengthRunning":119.80000000000001,
      "strideLengthRunningType":"default",
      "strideLengthWalking":72.60000000000001,
      "strideLengthWalkingType":"default",
      "swimUnit":"METRIC",
      "timezone":"Europe/Madrid",
      "topBadges":[
         {
            "badgeGradientEndColor":"00D3D6",
            "badgeGradientStartColor":"007273",
            "badgeType":"DAILY_STEPS",
            "category":"Pasos diarios",
            "cheers":[

            ],
            "dateTime":"2019-05-15",
            "description":"30.000 pasos en un día",
            "earnedMessage":"¡Felicidades por conseguir tu primera insignia Zapatilla de trail!",
            "encodedId":"228TM5",
            "image100px":"https://static0.fitbit.com/images/badges_new/100px/badge_daily_steps30k.png",
            "image125px":"https://static0.fitbit.com/images/badges_new/125px/badge_daily_steps30k.png",
            "image300px":"https://static0.fitbit.com/images/badges_new/300px/badge_daily_steps30k.png",
            "image50px":"https://static0.fitbit.com/images/badges_new/badge_daily_steps30k.png",
            "image75px":"https://static0.fitbit.com/images/badges_new/75px/badge_daily_steps30k.png",
            "marketingDescription":"¡Has caminado 30.000 pasos y has conseguido la insignia Zapatilla de trail!",
            "mobileDescription":"¡Estás cada vez más arriba en el mundo del fitness!",
            "name":"Zapatilla de trail (30.000 pasos en un día)",
            "shareImage640px":"https://static0.fitbit.com/images/badges_new/386px/shareLocalized/es_ES/badge_daily_steps30k.png",
            "shareText":"¡Hoy he dado 30.000 pasos y he conseguido la insignia Zapatilla de trail! #Fitbit",
            "shortDescription":"30.000 pasos",
            "shortName":"Zapatilla de trail",
            "timesAchieved":1,
            "value":30000
         }
      ],
      "waterUnit":"METRIC",
      "waterUnitName":"ml",
      "weight":64.5,
      "weightUnit":"METRIC"
   }
}
```

## getBadges
[Get Badges reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/user/#get-badges).

This function will return a JSON encoded string containing the badges obtained by the current user.

Example call:
```php
$badges = $fitbit->user()->user()->getBadges();
```
Example formatted JSON output:

> `badges` array abbreviated, just including the first element.
```json
{
   "badges":[
      {
         "badgeGradientEndColor":"00D3D6",
         "badgeGradientStartColor":"007273",
         "badgeType":"DAILY_STEPS",
         "category":"Daily Steps",
         "cheers":[

         ],
         "dateTime":"2019-05-15",
         "description":"30,000 steps in a day",
         "earnedMessage":"Congrats on earning your first Trail Shoe badge!",
         "encodedId":"228TM5",
         "image100px":"https://static0.fitbit.com/images/badges_new/100px/badge_daily_steps30k.png",
         "image125px":"https://static0.fitbit.com/images/badges_new/125px/badge_daily_steps30k.png",
         "image300px":"https://static0.fitbit.com/images/badges_new/300px/badge_daily_steps30k.png",
         "image50px":"https://static0.fitbit.com/images/badges_new/badge_daily_steps30k.png",
         "image75px":"https://static0.fitbit.com/images/badges_new/75px/badge_daily_steps30k.png",
         "marketingDescription":"You've walked 30,000 steps  And earned the Trail Shoe badge!",
         "mobileDescription":"On the path to fitness, you're gaining some serious ground!",
         "name":"Trail Shoe (30,000 steps in a day)",
         "shareImage640px":"https://static0.fitbit.com/images/badges_new/386px/shareLocalized/en_US/badge_daily_steps30k.png",
         "shareText":"I took 30,000 steps and earned the Trail Shoe badge! #Fitbit",
         "shortDescription":"30,000 steps",
         "shortName":"Trail Shoe",
         "timesAchieved":1,
         "value":30000
      }
   ]
}
```

## updateProfile
[Update Profile reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/user/#update-profile).

The Update Profile function receives a [Profile](https://dev.fitbit.com/build/reference/web-api/user/#profile) instance containing the data to be updated, updates a user's profile, to finally return the updated profile. 

Example call:
```php
$startDay = new \Namelivia\Fitbit\User\StartDay(\Namelivia\Fitbit\User\StartDay::MONDAY);
$profile = (new \Namelivia\Fitbit\User\Profile())
  ->setStartDayOfWeek($startDay)
  ->setAboutMe('About me edited while testing my php library');
$updated = $fitbit->user()->user()->updateProfile($profile);
```
Example formatted JSON output:

> `topBadges` array abbreviated, just including the first element.
```json
{
   "user":{
      "age":31,
      "ambassador":false,
      "avatar":"https://static0.fitbit.com/images/profile/defaultProfile_100.png",
      "avatar150":"https://static0.fitbit.com/images/profile/defaultProfile_150.png",
      "avatar640":"https://static0.fitbit.com/images/profile/defaultProfile_640.png",
      "averageDailySteps":10081,
      "clockTimeDisplayFormat":"24hour",
      "corporate":false,
      "corporateAdmin":false,
      "country":"ES",
      "dateOfBirth":"1987-12-31",
      "displayName":"José I.",
      "displayNameSetting":"name",
      "distanceUnit":"METRIC",
      "encodedId":"6Y4RCW",
      "familyGuidanceEnabled":false,
      "features":{
         "exerciseGoal":true
      },
      "foodsLocale":"es_ES",
      "fullName":"José Ignacio",
      "gender":"MALE",
      "glucoseUnit":"METRIC",
      "height":175,
      "heightUnit":"METRIC",
      "isChild":false,
      "locale":"es_ES",
      "memberSince":"2018-11-02",
      "mfaEnabled":false,
      "offsetFromUTCMillis":7200000,
      "startDayOfWeek":"MONDAY",
      "strideLengthRunning":119.80000000000001,
      "strideLengthRunningType":"default",
      "strideLengthWalking":72.60000000000001,
      "strideLengthWalkingType":"default",
      "swimUnit":"METRIC",
      "timezone":"Europe/Madrid",
      "topBadges":[
         {
            "badgeGradientEndColor":"00D3D6",
            "badgeGradientStartColor":"007273",
            "badgeType":"DAILY_STEPS",
            "category":"Pasos diarios",
            "cheers":[

            ],
            "dateTime":"2019-05-15",
            "description":"30.000 pasos en un día",
            "earnedMessage":"¡Felicidades por conseguir tu primera insignia Zapatilla de trail!",
            "encodedId":"228TM5",
            "image100px":"https://static0.fitbit.com/images/badges_new/100px/badge_daily_steps30k.png",
            "image125px":"https://static0.fitbit.com/images/badges_new/125px/badge_daily_steps30k.png",
            "image300px":"https://static0.fitbit.com/images/badges_new/300px/badge_daily_steps30k.png",
            "image50px":"https://static0.fitbit.com/images/badges_new/badge_daily_steps30k.png",
            "image75px":"https://static0.fitbit.com/images/badges_new/75px/badge_daily_steps30k.png",
            "marketingDescription":"¡Has caminado 30.000 pasos y has conseguido la insignia Zapatilla de trail!",
            "mobileDescription":"¡Estás cada vez más arriba en el mundo del fitness!",
            "name":"Zapatilla de trail (30.000 pasos en un día)",
            "shareImage640px":"https://static0.fitbit.com/images/badges_new/386px/shareLocalized/es_ES/badge_daily_steps30k.png",
            "shareText":"¡Hoy he dado 30.000 pasos y he conseguido la insignia Zapatilla de trail! #Fitbit",
            "shortDescription":"30.000 pasos",
            "shortName":"Zapatilla de trail",
            "timesAchieved":1,
            "value":30000
         }
      ],
      "waterUnit":"METRIC",
      "waterUnitName":"ml",
      "weight":64.5,
      "weightUnit":"METRIC"
   }
}
```

## Profile
A `Profile` represents a user profile to be updated, it is instantiated empty and only the fields that are set by calling the setter functions will be updated when calling the [updateProfile](https://github.com/namelivia/fitbit-http-php/wiki/User#updateprofile) function.

Example:

```php
$startDay = new \Namelivia\Fitbit\User\StartDay(\Namelivia\Fitbit\User\StartDay::MONDAY);
$profile = (new \Namelivia\Fitbit\User\Profile())
  ->setStartDayOfWeek($startDay)
  ->setAboutMe('About me edited while testing my php library');
```

These are the setter functions for setting each of its fields:

### setGender
Sets gender, more accurately, sex; (MALE/FEMALE/NA).
```php
(new Profile($this->profile))->setGender(new \Namelivia\Fitbit\User\Gender(\Namelivia\Fitbit\User\Gender::MALE));
```

### setBirthday
Sets the date of birth.
```php
(new Profile($this->profile))->setBirthday(new Carbon('2016-01-23'));
```

### setHeight
Sets the height in centimeters.
```php
(new Profile($this->profile))->setHeight(157);
```

### setAboutMe
Sets the about me string.
```php
(new Profile($this->profile))->setAboutMe('foobar');
```

### setFullname
Sets the full name.
```php
(new Profile($this->profile))->setFullName('Mike Peterson');
```

### setCountry
Sets the country, accepts a two character code.
```php
(new Profile($this->profile))->setCountry('AU');
```

### setState
Sets the US State, two-character code, valid only if country was or being set to US.
```php
(new Profile($this->profile))->setState('AZ');
```

### setCity
Sets the city.
```php
(new Profile($this->profile))->setCity('Barcelona');
```

### setStrideLengthWalking
Sets the walking stride length in centimeters.
```php
(new Profile($this->profile))->setStrideLengthWalking(99);
```

### setStrideLengthRunning
Sets the running stride length in centimeters.
```php
(new Profile($this->profile))->setStrideLengthRunning(129);
```

### setWeightUnit
Sets the default weight unit on website (doesn't affect API)
One of (en_US, en_GB, "any" for METRIC).
```php
(new Profile($this->profile))->setWeightUnit(new \Namelivia\Fitbit\User\WeightUnit(new \Namelivia\Fitbit\User\WeightUnit::GREAT_BRITAIN));
```

### setHeightUnit
Sets the default height/distance unit on website (doesn't affect API).One of (en_US, "any" for METRIC).
```php
(new Profile($this->profile))->setHeightUnit(new \Namelivia\Fitbit\User\HeightUnit(\Namelivia\Fitbit\User\HeightUnit::UNITED_STATES));
```

### setWaterUnit
Sets the default water unit on website (doesn't affect API). One of (en_US, "any" for METRIC).
```php
(new Profile($this->profile))->setWaterUnit(new \Namelivia\Fitbit\User\WaterUnit(\Namelivia\Fitbit\User\WaterUnit::INTERNATIONAL));
```

### setGlucoseUnit
Sets the default glucose unit on website (doesn't affect API). One of (en_US, "any" for METRIC).
```php
(new Profile($this->profile))->setGlucoseUnit(new \Namelivia\Fitbit\User\GlucoseUnit(new \Namelivia\Fitbit\User\GlucoseUnit::INTERNATIONAL);
```

### setTimezone
Sets the timezone in the format "America/Los_Angeles".
```php
(new Profile($this->profile))->setTimezone('Europe\Madrid');
```

### setFoodsLocale
Sets the food database locale; in the format "xx_XX".
```php
(new Profile($this->profile))->setFoodsLocale('es_ES');
```

### setLocale
Sets the ocale of website (country/language). One of the locales, currently – (en_US, fr_FR, de_DE, es_ES, en_GB, en_AU, en_NZ, ja_JP).
```php
(new Profile($this->profile))->setLocaleLang('es_AR');
```

### setLocaleLang
Sets the language in the format "xx". You should specify either locale or both - localeLang and localeCountry (locale is higher priority).
```php
(new Profile($this->profile))->setLocaleLang('es_AR');
```

### setLocaleCountry
Sets the country; in the format "XX", You should specify either locale or both - localeLang and localeCountry (locale is higher priority).
```php
(new Profile($this->profile))->setLocaleCountry('AR');
```

### setStartDayOfWeek
Sets what day the week should start on. Either Sunday or Monday.
```php
(new Profile($this->profile))->setStartDayOfWeek(new \Namelivia\Fitbit\User\StartDay(\Namelivia\Fitbit\User\StartDay::MONDAY);
```

### setClockTimeDisplayFormat
Sets how trackers with a clock should display the time. Either 12hour or 24hour.
```php
(new Profile($this->profile))->setClockTimeDisplayFormat(new \Namelivia\Fitbit\User\TimeFormat(\Namelivia\Fitbit\User\TimeFormat::TWELVE_HOUR);
```