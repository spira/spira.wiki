
## Auth
Authentication for private routes on the API use a JSON Web Token (JWT). See [Atlassian's documentation](https://developer.atlassian.com/static/connect/docs/latest/concepts/understanding-jwt.html) for a good explanation of how JWT is implemented. The only difference in implementation is that we will use the RS256 algorithm, as it gives the consumer more flexibility to authenticate the key with symmetric keys (this is more relevant to a mobile app, but implementation difference is trivial, so it might as well be done).
The following claims will be implemented

| Claim | Required | Notes                                                                                                                     |
|-------|----------|---------------------------------------------------------------------------------------------------------------------------|
| iss   | Yes      | The issuing server hostname                                                                                               |
| aud   | Yes      | The intended audience, in this case the spira.io users. This could in future be an app name for mobile etc                |
| sub   | Yes      | The user's id                                                                                                             |
| nbf   | No       | "Not Before" When the token can be used. Could be relevant for gift certificate redemption? ISO8601 Formatted             |
| iat   | Yes      | Issued at. When the token was issued.ISO8601 Formatted                                                                    |
| exp   | Yes      |  Expiry time of the claim. ISO8601 Formatted                                                                              |
| jti   | Yes      | 'JWT ID'. Randomly generated to make sure requested tokens have a unique signature, even if generated in the same second. |
| #user | Yes      | Representation of the user object                                                                                         |

#### Example JWT payload value
```json
{
    "iss": "api.spira.io",
    "aud": "spira.io",
    "sub": "8f51baf7-3835-44a8-9460-cb9ef41a5814",
    "nbf": "2015-05-07T07:05:34Z",
    "iat": "2015-05-07T07:06:24Z",
    "exp": "2015-05-07T09:07:01Z",
    "jti": "y2gwdiy5oq9nqaor",
    "#user": {
        "_self": "http://api.spira.io/users/8f51baf7-3835-44a8-9460-cb9ef41a5814",
        "userId": "8f51baf7-3835-44a8-9460-cb9ef41a5814",
        "#userProfile": {
            "_self": "http://api.spira.io/users/8f51baf7-3835-44a8-9460-cb9ef41a5814/user-profile",
            "firstName": "Joe",
            "lastName": "Bloggs"
        }
    }
}
```

Tokens are to be sent using the `Authorization: Bearer <token>` header. Note that there can be some issues passing this particular header especially with Apache, so sometimes it will end up in the application as HTTP_AUTHORIZATION env var rewritten by a rewrite rule. This might not be an issue with nginx.
To get a token, the user will exchange their username/password encoded with base64 and passed in the `Authorization: Basic <token>` header. Or if using a separate auth provider like Facebook their access token can be exchanged using the `Authorization: Token <token>`.
While still valid, tokens can be exchanged for a new one using a refresh endpoint.