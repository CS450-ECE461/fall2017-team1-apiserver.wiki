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

GET/PUT `/user/:id/criteria`
Get or Update the match criteria.
```
{
    "minAgeOfDog": <Number>,
    "maxAgeOfDog": <Number>,
    "dogSizeC": <String>,
    "vetVerificationC": <Boolean>,
    "statusC": <String>,
    "locationC": {String>,
    "lastInsertedId": <Number>, (not updatable) 
    "potentialMatchesQueue": {ObjectId(), ref: User} (not updatable) 
}
```
PUT `/user/:id/criteriaStatus`
Update only the status for the matching criteria.
***
##  Friend

`GET /v1/friend/:id`, where `:id` is the users id (i.e 5a069b13bd9143509882c584) returns array of users 
```
[
    {
        "_id": "5a127a56faf0225d2cc3d5f1",
        "user1": "5a069b13bd9143509882c584",
        "user2": "5a069b13bd9143509882c581",
        "__v": 0
    },
    {
        "_id": "5a127a56faf0225d2cc3d5f2",
        "user1": "5a069b13bd9143509882c584",
        "user2": "5a069b13bd9143509882c583",
        "__v": 0
    }
]
``` 

to create a user:
`POST /v1/friend/:id`, where `:id` is the users id (i.e 5a069b13bd9143509882c584)
request body where "user2" is the id of the user you want to create a friendship with
```
{
	"user2": "5a069b13bd9143509882c585"
}
```
returns:
```
{
    "__v": 0,
    "user1": "5a069b13bd9143509882c584",
    "user2": "5a069b13bd9143509882c585",
    "_id": "5a127e60e6099061c3703d64"
}
```
for multiple friends, the result will be an array:
```
[
    {
        "_id": "5a19bd5d71ecec063adc2324",
        "user1": "5a069b13bd9143509882c584",
        "user2": "5a069b13bd9143509882c581",
        "__v": 0
    },
    {
        "_id": "5a19bd5d71ecec063adc2325",
        "user1": "5a069b13bd9143509882c584",
        "user2": "5a069b13bd9143509882c583",
        "__v": 0
    }
]
```


