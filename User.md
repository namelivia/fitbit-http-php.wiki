## Get Profile
[Get Profile reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/user/#get-profile).

This function will return a JSON encoded string containing the data for the current user.

Example calls:
```php
$profile = $fitbit->user()->user()->getProfile();
```
Example formatted JSON output:

> `topBadges` array abbreviated, just including first element.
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

## Get Badges
[Get Badges reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/user/#get-badges).

This function will receive a [Resource](https://github.com/namelivia/fitbit-http-php/wiki/Time-Series#resource), and two [Carbon](https://carbon.nesbot.com/) dates and will return a JSON encoded list with the data for the requested resource from the first provided date to the second provided day.
Example calls:
```php
$yesterday = Carbon\Carbon::yesterday();
$oneMonth = Carbon\Carbon::today()->subMonths(1);
$range = $fitbit->activities()->timeSeries()->getByDateRange($resource, $oneMonth, $yesterday);
```
Example formatted JSON output:

> `activities-tracker-calories` array abbreviated, just including first and last element.
```json
{
   "activities-tracker-calories":[
      {
         "dateTime":"2019-06-22",
         "value":"3241"
      },
      {
         "dateTime":"2019-07-21",
         "value":"3097"
      }
   ]
}
```
