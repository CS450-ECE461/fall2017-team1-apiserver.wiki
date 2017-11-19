## Login

POST `/gatekeeper/v1/oauth2/token`
```
{
    "grant_type": "password",
    "client_id": "",
    "username": "",
    "password": ""
}
```
where the client id is defined by gatekeeper, and username and password are existing accounts.
will return user token and account id.
```
{
    "token_type": "Bearer",
    "access_token": "eyJhbGciOiJIUzI1Ni...IsInR5cCI6IkpXVCJ9.",
    "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9....EfPCxzbjGGZIuv2sIBU"
}
```

***

## Account Create
POST `/gatekeeper/v1/accounts` with access token
Body:
```
{
  "account": {
  	"username": "test",
  	"password": "test",
  	"email": "test@test.com",
  }
}
```
which will return:
```
{
    "account": {
        "username": "",
        "email": "",
        "created_by": client_id,
        "_id": "5a0fd5f3bd834b56fc5601ba",
        "_stat": {
            "created_at": "2017-11-18T06:40:51.755Z"
        },
        "scope": [],
        "enabled": true
    }
}
```
under the hood, this'll create a user with the same _id as the account, 
and the front end will send off a `PUT` request:
```
{
    "firstName" : <String>,
    "lastName" : <String>,
}
```
that'll update the user with the information from the registration form

***
##  User

GET `/user/:id` returns complete user model
```
{
    "_id" : ObjectId(),
    "matchCriteriaId": {ObjectId(), ref: MatchCriteria},
    "firstName" : <String>,
    "lastName" : <String>,
    "email" : "<String>,
    "gender" : <String>,
    "bio" : <String>,
    "homeAddress" : <String>,
    "status" : <String>,
    "birthday" : ISODate,
    "dog" : [ 
        {
            "firstName" : <String>,
            "lastName" : <String>,
            "bio" : <String>,
            "gender" : <String>,
            "breed" : <String>,
            "birthday" : ISODate,
            "size" : <String>,
            "fixed" : <String>,
            "_id" : ObjectId,
            "vetVerification" : [String] 
        }]  
}
```

PUT `/user/:id` 
Body: any property you want updated
``` 
{
  "property":"new value"
}
```

PUT `/user/:id/criteria`
Update the match criteria
```
{
    "minAgeOfDog": <Number>,
    "maxAgeOfDog": <Number>,
    "dogSizeC": <String>,
    "vetVerificationC": <Boolean>,
    "statusC": <String>,
    "locationC": {String>,
    "potentialMatchesQueue": {ObjectId(), ref: User}
}
```
