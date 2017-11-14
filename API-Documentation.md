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