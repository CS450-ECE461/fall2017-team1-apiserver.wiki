## Login

POST `/gatekeeper/v1/oauth2/token`
```
{
    "grant_type": "",
    "client_id": "",
    "client_secret": ""
}
```
with a valid id and secret, the request will be returned a token. 
With the token in the header, make a POST request to `/v1/login` 
```
{
  "username": "",
  "password": ""
}
```
will return 
```
{
    "_id": "",
    "accountId": "",
    "firstName": "",
    "lastName": ",
    .
    .
    .
    "dog": [
        {
            "firstName": "",
            "lastName": "",
            "bio": "",
           .
           .
           .
        }
    ]
}
```