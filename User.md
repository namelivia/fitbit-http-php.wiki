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
Receives a [Gender](https://github.com/namelivia/fitbit-http-php/wiki/User#gender) instance as the input and sets the gender.
```php
(new Profile($this->profile))->setGender(new \Namelivia\Fitbit\User\Gender(\Namelivia\Fitbit\User\Gender::MALE));
```

### setBirthday
Receives a [Carbon](https://carbon.nesbot.com/docs/) date as input and sets the date of birth.
```php
(new Profile($this->profile))->setBirthday(new Carbon('2016-01-23'));
```

### setHeight
Receives an integer representing the height in centimeters and sets the user's height.
```php
(new Profile($this->profile))->setHeight(157);
```

### setAboutMe
Receives a string and sets the user's about me text.
```php
(new Profile($this->profile))->setAboutMe('Some about me text');
```

### setFullname
Receives a string and sets the user's full name.
```php
(new Profile($this->profile))->setFullName('Mike Peterson');
```

### setCountry
Receives a two character string code for the country and sets the user's country.
```php
(new Profile($this->profile))->setCountry('AU');
```

### setState
Receives a two character string code for the state and sets the user's state, valid only if country was or being set to US.
```php
(new Profile($this->profile))->setState('AZ');
```

### setCity
Receives a string with the city name, sets the user's city.
```php
(new Profile($this->profile))->setCity('Barcelona');
```

### setStrideLengthWalking
Receives an integer and representing the walking stride length in centimeters and sets it.
```php
(new Profile($this->profile))->setStrideLengthWalking(99);
```

### setStrideLengthRunning
Receives an integer and representing the runnig stride length in centimeters and sets it.
```php
(new Profile($this->profile))->setStrideLengthRunning(129);
```

### setWeightUnit
Receives a [WeightUnit](https://github.com/namelivia/fitbit-http-php/wiki/User#weightunit) instance as the input and sets the user's weight unit on the website. Doesn't affect API.
```php
(new Profile($this->profile))->setWeightUnit(new \Namelivia\Fitbit\User\WeightUnit(new \Namelivia\Fitbit\User\WeightUnit::GREAT_BRITAIN));
```

### setHeightUnit
Receives a [HeightUnit](https://github.com/namelivia/fitbit-http-php/wiki/User#heightunit) instance as the input and sets the user's weight unit on the website. Doesn't affect API.
```php
(new Profile($this->profile))->setHeightUnit(new \Namelivia\Fitbit\User\HeightUnit(\Namelivia\Fitbit\User\HeightUnit::UNITED_STATES));
```

### setWaterUnit
Receives a [WaterUnit](https://github.com/namelivia/fitbit-http-php/wiki/User#waterunit) instance as the input and sets the user's water unit on the website. Doesn't affect API.
```php
(new Profile($this->profile))->setWaterUnit(new \Namelivia\Fitbit\User\WaterUnit(\Namelivia\Fitbit\User\WaterUnit::INTERNATIONAL));
```

### setGlucoseUnit
Receives a [GlucoseUnit](https://github.com/namelivia/fitbit-http-php/wiki/User#glucoseunit) instance as the input and sets the user's glucose unit on the website. Doesn't affect API.
```php
(new Profile($this->profile))->setGlucoseUnit(new \Namelivia\Fitbit\User\GlucoseUnit(new \Namelivia\Fitbit\User\GlucoseUnit::INTERNATIONAL);
```

### setTimezone
Receives a string in the format "America/Los_Angeles" and sets the user's timezone.
```php
(new Profile($this->profile))->setTimezone('Europe\Madrid');
```

### setFoodsLocale
Receives a string in the format "xx_XX" and sets the user's food database locale.
```php
(new Profile($this->profile))->setFoodsLocale('es_ES');
```

### setLocale
Receives a [Language](https://github.com/namelivia/fitbit-http-php/wiki/User#language) instance as the input and sets the locale of website (country/language) for the user.
```php
(new Profile($this->profile))->setLocale(new \Namelivia\Fitbit\User\Language(\Namelivia\Fitbit\User\Language::JA_JP));
```

### setLocaleLang
Receives a string in in the format "xx" and sets the user's locale language. You should specify either locale or both - localeLang and localeCountry (locale is higher priority).
```php
(new Profile($this->profile))->setLocaleLang('es');
```

### setLocaleCountry
Receives a string in in the format "XX" and sets the user's locale country. You should specify either locale or both - localeLang and localeCountry (locale is higher priority).

```php
(new Profile($this->profile))->setLocaleCountry('AR');
```

### setStartDayOfWeek
Receives a [StartDay](https://github.com/namelivia/fitbit-http-php/wiki/User#startday) instance as the input and sets  what day the week should start on for the user.

```php
(new Profile($this->profile))->setStartDayOfWeek(new \Namelivia\Fitbit\User\StartDay(\Namelivia\Fitbit\User\StartDay::MONDAY);
```

### setClockTimeDisplayFormat
Receives a [TimeFormat](https://github.com/namelivia/fitbit-http-php/wiki/User#timeformat) instance as the input and sets how the user's trackers with a clock should display the time.
```php
(new Profile($this->profile))->setClockTimeDisplayFormat(new \Namelivia\Fitbit\User\TimeFormat(\Namelivia\Fitbit\User\TimeFormat::TWELVE_HOUR);
```
## Gender
Represents the user's gender.
To create a gender instance either the `Gender::MALE`, `Gender::FEMALE` or `Gender::OTHER` constants must be passed to the constructor.
Examples:
```php
$male = new \Namelivia\Fitbit\User\Gender(\Namelivia\Fitbit\User\Gender::MALE);
$female = new \Namelivia\Fitbit\User\Gender(\Namelivia\Fitbit\User\Gender::FEMALE);
$other = new \Namelivia\Fitbit\User\Gender(\Namelivia\Fitbit\User\Gender::OTHER);
```
## WeightUnit
Represents one of the available weight untis.
To create a WeightUnit instance either the `WeightUnit::GREAT_BRITAN`, `WeightUnit::UNITED_STATES` or `WeightUnit::INTERATIONAL` constants must be passed to the constructor.
```php
$greatBritain = new \Namelivia\Fitbit\User\WeightUnit(\Namelivia\Fitbit\User\WeightUnit::GREAT_BRITAIN);
$unitedStates = new \Namelivia\Fitbit\User\WeightUnit(\Namelivia\Fitbit\User\WeightUnit::UNITED_STATES);
$international = new \Namelivia\Fitbit\User\WeightUnit(\Namelivia\Fitbit\User\WeightUnit::INTERNATIONAL);
```
## HeightUnit
Represents one of the available height untis.
To create a HeightUnit instance either the `HeightUnit::UNITED_STATES` or `HeightUnit::INTERATIONAL` constants must be passed to the constructor.
```php
$unitedStates = new \Namelivia\Fitbit\User\HeightUnit(\Namelivia\Fitbit\User\HeightUnit::UNITED_STATES);
$international = new \Namelivia\Fitbit\User\HeightUnit(\Namelivia\Fitbit\User\HeightUnit::INTERNATIONAL);
```
## WaterUnit
Represents one of the available water untis.
To create a WaterUnit instance either the `WaterUnit::UNITED_STATES` or `WaterUnit::INTERATIONAL` constants must be passed to the constructor.
```php
$unitedStates = new \Namelivia\Fitbit\User\WaterUnit(\Namelivia\Fitbit\User\WaterUnit::UNITED_STATES);
$international = new \Namelivia\Fitbit\User\WaterUnit(\Namelivia\Fitbit\User\WaterUnit::INTERNATIONAL);
```
## GlucoseUnit
Represents one of the available glucose untis.
To create a GlucoseUnit instance either the `GlucoseUnit::UNITED_STATES` or `GlucoseUnit::INTERATIONAL` constants must be passed to the constructor.
```php
$unitedStates = new \Namelivia\Fitbit\User\GlucoseUnit(\Namelivia\Fitbit\User\GlucoseUnit::UNITED_STATES);
$international = new \Namelivia\Fitbit\User\GlucoseUnit(\Namelivia\Fitbit\User\GlucoseUnit::INTERNATIONAL);
```
## Language
A Language represents a valid language to select on Fitbit.

The currently available values are:
```
\Namelivia\Fitbit\User\Language\EN_US
\Namelivia\Fitbit\User\Language\FR_FR
\Namelivia\Fitbit\User\Language\DE_DE
\Namelivia\Fitbit\User\Language\ES_ES
\Namelivia\Fitbit\User\Language\EN_GB
\Namelivia\Fitbit\User\Language\EN_AU
\Namelivia\Fitbit\User\Language\EN_NZ
\Namelivia\Fitbit\User\Language\JA_JP
```
## StartDay
Represents the user's start day of the week.
To create a gender instance either the `StartDay::MONDAY` or `StartDay::SUNDAY` constants must be passed to the constructor.
$monday = new \Namelivia\Fitbit\User\StartDay(\Namelivia\Fitbit\User\StartDay::MONDAY);
$sunday = new \Namelivia\Fitbit\User\StartDay(\Namelivia\Fitbit\User\StartDay::SUNDAY);
## TimeFormat
Represents the user's tracker selected time format.
To create a gender instance either the `TimeFormat::TWELVE_HOUR` or `TimeFormat::TWENTYFOUR_HOUR` constants must be passed to the constructor.
$12hour = new \Namelivia\Fitbit\User\TimeFormat(\Namelivia\Fitbit\User\TimeFormat::TWELVE_HOUR);
$24hour = new \Namelivia\Fitbit\User\TimeFormat(\Namelivia\Fitbit\User\TimeFormat::TWENTYFOUR_HOUR);