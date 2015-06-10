## JSON format
### Headers
All API responses that return content (ie not `204 No Content`) should return well formatted JSON response strings, with the header `Content-Type: application/json` included. The request should not indicate that it expects a json response by appending `.json` to the request, rather, it must request the content type with the `Accept: application/json` header. In production mode, unnecessary whitespace must not be included (Pretty Print), but in staging and development this is acceptable if it assists with debugging.

### Keys
All keys in the JSON payload must be camelCased. The `_self` key must be included in every entity to indicate the uri that that entity can be reached at. This link must be absolute.
See entity nesting structure below for details on key naming for nested entities.

## Entity nesting
### Request
To reduce number of api calls which improved both front and backend performance, it is sometimes desirable to get an entity with it's child or related entities nested in the response.
This should be requested with an `Include-Nested` header field, in dot notation, comma separated.
> #### Example
> 
> Requesting a recipe with methodGroups, methods and ingredients and tags
> GET /recipes/{recipeId}
Include-Nested: author.userProfile, methodSteps
The header value will match up with the naming of the relationships for the entity. If the relationship does not exist, a `400 Bad Request` error should be thrown.
For creation/updating of entities, the actual entity endpoint should always be used. If a supplied entity contains nested keys, they will be ignored.

### Response
All nested entities should be placed inside the parent entity, with the key being prefixed by a hash (`#`). This ensures there is no possible namespace collision between entity property name and entity relationship. If the relationship is belongsTo, the foreign key should be included alongside the nested entity key. See example below (response to above request example)

#### Nested entity example JSON structure
```json
{
    "_self": "http://api.spira.io/recipes/e520f441-b436-4227-893c-4e30e075ecb5",
    "recipeId": "e520f441-b436-4227-893c-4e30e075ecb5",
    "title": "Joe's tasty guacamole",
    "authorId": "8f51baf7-3835-44a8-9460-cb9ef41a5814",
    "#author": {
        "_self": "http://api.spira.io/users/8f51baf7-3835-44a8-9460-cb9ef41a5814",
        "userId": "8f51baf7-3835-44a8-9460-cb9ef41a5814",
        "#userProfile": {
            "_self": "http://api.spira.io/users/8f51baf7-3835-44a8-9460-cb9ef41a5814/user-profile",
            "firstName": "Joe",
            "lastName": "Bloggs"
        }
    },
    "#methodSteps": [
        {
            "_self": "http://api.spira.io/method-steps/52d87406-402c-42de-89cf-5b63c56e2d02",
            "methodStepId": "52d87406-402c-42de-89cf-5b63c56e2d02"
        }
    ]
}
```

### Typecasting
The following typecasting should be applied to all values
<table>
    <thead>
    <tr>
        <th>
            <div>Type</div>
        </th>
        <th>
            <div>Cast</div>
        </th>
        <th>
            <div>Note</div>
        </th>
    </tr>
    </thead>
    <tbody>
    <tr>
        <td>Number (INT, FLOAT, DECIMAL)</td>
        <td>Number</td>
        <td>Make sure that no number gets passed in JSON as a string</td>
    </tr>
    <tr>
        <td>Date</td>
        <td><a href="http://en.wikipedia.org/wiki/ISO_8601">ISO8601</a></td>
        <td>This can either be in Zulu time eg 2015-05-07T07:05:34Z or with timezone
            offset eg 2015-05-03T15:38:45+10:00
        </td>
    </tr>
    <tr>
        <td>UUID</td>
        <td>String</td>
        <td>UUIDs are stored in the database as a binary value. They should be cast to
            36 character string with hyphen separators
        </td>
    </tr>
    </tbody>
</table>
