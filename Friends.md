## Get Friends
[Get Friends reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/friends/#get-friends).

This function will return a JSON encoded list with the users friends.

Example call:
```php
$friends = $fitbit->friends()->friends()->get();
```
Example formatted JSON output:
```json
{
 "data": [
   {
     "type": "person",
     "id": "1236K9",
     "attributes": {
       "avatar": "https://static0.fitbit.com/images/profile/defaultProfile_150.png",
       "child": false,
       "friend": true,
       "name": "Nick"
     }
   },
  {
     "type": "person",
     "id": "GGNJL9",
     "attributes": {
       "avatar": "https://static0.fitbit.com/images/profile/defaultProfile_150.png",
       "child": false,
       "friend": true,
       "name": "Alan"
     }
   }
 ]
}
```

## Get Friends Leaderboard
[Get Friends Leaderboard reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/friends/#get-friends-leaderboard).

Gets the user's friends leaderboard.
Authorized user (self) is also included in the response. Leaderboard has last seven (7) days worth of data (including data from the previous six days plus today's data in real time).

Example call:
```php
$friends = $fitbit->friends()->friends()->leaderboard();
```
Example formatted JSON output:
```json


{
 "data": [
   {
     "type": "ranked-user",
     "id": "22JP9H",
     "attributes": {
       "step-rank": 1,
       "step-summary": 6392.0
     },
     "relationships": {
       "user": {
         "data": {
           "type": "person",
           "id": "22JP9H"
         }
       }
     }
   },
   {
     "type": "ranked-user",
     "id": "32FKD5",
     "attributes": {
       "step-rank": 2,
       "step-summary": 5205.0
     },
     "relationships": {
       "user": {
         "data": {
           "type": "person",
           "id": "32FKD5"
         }
       }
     }
   },
   {
     "type": "inactive-user",
     "id": "33KF8Z",
     "relationships": {
       "user": {
         "data": {
           "type": "person",
           "id": "33KF8Z"
         }
       }
     }
   }
 ],
 "included": [
   {
     "type": "person",
     "id": "22JP9H",
     "attributes": {
       "avatar": "https://static0.fitbit.com/images/profile/defaultProfile_150.png",
       "child": false,
       "friend": true,
       "name": "Person 523387"
     }
   },
   {
     "type": "person",
     "id": "32FKD5",
     "attributes": {
       "avatar": "https://static0.fitbit.com/images/profile/defaultProfile_150.png",
       "child": false,
       "friend": true,
       "name": "James"
     }
   },
   {
     "type": "person",
     "id": "33KF8Z",
     "attributes": {
       "avatar": "https://static0.fitbit.com/images/profile/defaultProfile_150.png",
       "child": false,
       "friend": true,
       "name": "Erin"
     }
   }
 ]
}
```
## Invite Friends
[Invite Friends reference on the official Fitbit documentation](https://dev.fitbit.com/build/reference/web-api/friends/#invite-friend).

These two functions create an invitation to become friends with the authorized user. This function will always return an empty string.
Invitations can be accepted or rejected via the Accept/Reject invitation functions described below.

### Invite by Id

This function will get a user id as a string and will send an invitation that is created silently and can only be fetched through the Get Invitations endpoint.

Example call:
```php
$invited = $fitbit->friends()->friends()->inviteById('6Y4RCW');
```

Example output:
```json
""
```

### Invite by Email

This function will get a email id as a string and will create an invitation email that will be sent to the specified recipient to be accepted or rejected later.

Example call:
```php
$invited = $fitbit->friends()->friends()->inviteById('foo@bar.com');
```

Example output:
```json
""
```