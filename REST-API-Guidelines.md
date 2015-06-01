## Routes
* The routes in the API must always be representative of resources. The naming convention should largely match the table name in the database, but this is not a requirement (some HABTM tables have a very verbose name, but in the context of a route it can be obvious).
* All routes MUST BE lower case, words separated by hyphens (kebab-case)
Pluralisation of the route name should only occur when the route represents a collection (there is or could be more than one entity)

> #### Example
> 
> There are many Recipes, each one hasOne nutritionalInformation. The route to the nutritional information entity for a recipe would therefore be /recipes/{recipeId}/nutritional-information

* Every entity that is uniquely identifiable by a uuid should be accessible via a top-level parent route. Those that are defined in terms of their parent relationship will need to be a nested route.
* Sometimes it is useful to implement a child route that matches a specific column eg `/users/{userId}/credentials/password` .  This is useful for applying specific permissions to columns. Individual sub-entities should be treated as a partial entity (with the same nested structure as the full entity, just missing values)

## Methods
<table>
    <tbody>
    <tr>
        <th>Method</th>
        <th>Endpoint Type</th>
        <th>Example</th>
        <th>Response Code</th>
        <th>Response Content</th>
        <th>Notes</th>
    </tr>
    <tr>
        <td>HEAD</td>
        <td>Any</td>
        <td>HEAD /users</td>
        <td>*</td>
        <td>N/A</td>
        <td>Headers should be exactly the same as a get request. Used for checking on
            content length or existence of an entity (200 vs 404)
        </td>
    </tr>
    <tr>
        <td rowspan="2">GET</td>
        <td>Collection</td>
        <td>GET /users</td>
        <td><p>200 Ok or 304 Not Modified</p></td>
        <td><span>The collection of users as json array</span></td>
        <td><p>The response shouldn't return any nested entities (See nested entities
            section below), unless specified in the request.</p>

            <p>Pagination should only be implemented if requested by the client, if the response would exceed a size
                threshold throw a 403 Forbidden error with a message to explain pagination should be used.</p></td>
    </tr>
    <tr>
        <td>Entity</td>
        <td>GET /users/61b6d05d-68a6-4944-9ba5-a63f5bc58962</td>
        <td><p><span>200 Ok or 304 Not Modified</span></p></td>
        <td><span>The user entity as a json object</span></td>
        <td>Due to the frontend always needing some entities nested relationships some
            responses might always have a nested entity returned.
        </td>
    </tr>
    <tr>
        <td>POST</td>
        <td>Collection</td>
        <td><span>POST /users</span></td>
        <td><p>201 Created</p></td>
        <td><span>The created entity link(s) (only) in the response.</span></td>
        <td>POST should only be used when creating one or more entities where the
            unique identifier is not known. Generally POST should not be used, as the angular app prefers to generate
            its own uuids
        </td>
    </tr>
    <tr>
        <td rowspan="2">PUT</td>
        <td>Collection</td>
        <td>PUT /users</td>
        <td>201 Created</td>
        <td>Array of entity links created/replaced</td>
        <td><p>Used to bulk add or replace entities.</p>

            <p>Generally this should be avoided as if one or more items fail, the system might be in an undefined state.
                Implementation wise inserts/updated should be wrapped in a transaction, with the transaction rolled back
                if any fail.</p></td>
    </tr>
    <tr>
        <td>Entity</td>
        <td>PUT <span> /users/</span><span>61b6d05d-68a6-4944-9ba5-a63f5bc58962</span>
        </td>
        <td>201 Created</td>
        <td>Link param of entity created</td>
        <td>Should be used in favour of POST to create entities. If the entity already
            exists, it's values should be replaced completely, including nullifying any columns that weren't passed in
            the request (See PATCH for partial updating).
        </td>
    </tr>
    <tr>
        <td rowspan="2">PATCH</td>
        <td>Collection</td>
        <td><span>PATCH /users</span></td>
        <td>204 No Content</td>
        <td>N/A</td>
        <td>Update specified columns in bulk for a set of entities. As above for put,
            if any fail the transaction must be rolled back
        </td>
    </tr>
    <tr>
        <td>Entity</td>
        <td>PATCH <span>/users/</span><span>61b6d05d-68a6-4944-9ba5-a63f5bc58962</span>
        </td>
        <td>204 No Content</td>
        <td>N/A</td>
        <td>Update specified columns for an entity</td>
    </tr>
    <tr>
        <td rowspan="2">DELETE</td>
        <td>Collection</td>
        <td>DELETE /users</td>
        <td>204 No Content</td>
        <td>N/A</td>
        <td>Used for deleting every item in the collection. If an array of entity ids
            is passed, only those entities should be deleted. Database operations should be contained in a transaction
            in case any fail.
        </td>
    </tr>
    <tr>
        <td>Entity</td>
        <td>DELETE
            <span>/users/</span><span>61b6d05d-68a6-4944-9ba5-a63f5bc58962</span></td>
        <td>204 No Content</td>
        <td>N/A</td>
        <td>Delete a single entity.</td>
    </tr>
    </tbody>
</table>

## Status Codes
[All of the status codes](http://en.wikipedia.org/wiki/List_of_HTTP_status_codes) should be used where applicable. The angular app will intercept any 4xx or 5xx error as a critical error, displaying the error message to the user, with the intention that they can raise a ticket (Might add automatic JIRA/Zendesk issue creation to this page)
Sometimes an exception is expected, for example when a HEAD request is issued for a user email address for checking if a user has already registered, 404 might be the expected condition. In this case the angular app will suppress the interceptor.
401 Unauthorised requests should be sent when the auth token has failed for any reason. The client app will handle the reason appropriately based on the exception message/key and prompt the user to take appropriate action (log in again for example).

## Headers
Header should be used for any metadata that needs to be send with the request. Meta data should never be sent in the body of a request. There are [many established headers](http://en.wikipedia.org/wiki/List_of_HTTP_header_fields), so use them in preference before creating a custom header.
Custom headers should not include the x- prefix. This convention [has been deprecated](http://tools.ietf.org/html/rfc6648).

## JSON format
### Headers
All API responses that return content (ie not 204 No Content) should return well formatted JSON response strings, with the header `Content-Type: application/json` included. The request should not indicate that it expects a json response by appending `.json` to the request, rather, it must request the content type with the `Accept: application/json` header. In production mode, unnecessary whitespace must not be included (Pretty Print), but in staging and development this is acceptable if it assists with debugging.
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
The header value will match up with the naming of the relationships for the entity. If the relationship does not exist, a 400 error should be thrown.
For creation/updating of entities, the actual entity endpoint should always be used. If a supplied entity contains nested keys, they will be ignored.

### Response
All nested entities should be placed inside the parent entity, with the key being prefixed by a hash (#). This ensures there is no possible namespace collision between entity property name and entity relationship. If the relationship is belongsTo, the foreign key should be included alongside the nested entity key. See example below (response to above request example)

#### Nested entity example JSON structure
```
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

## Auth
Authentication for private routes on the API use a JSON Web Token (JWT). See [Atlassian's documentation](https://developer.atlassian.com/static/connect/docs/latest/concepts/understanding-jwt.html) for a good explanation of how JWT is implemented. The only difference in implementation is that we will use the RS256 algorithm, as it gives the consumer more flexibility to authenticate the key with symmetric keys (this is more relevant to a mobile app, but implementation difference is trivial, so it might as well be done).
The following claims will be implemented
<table>
    <thead>
    <tr>
        <th>
            <div>Claim</div>
        </th>
        <th>
            <div>Example Value</div>
        </th>
        <th>
            <div>Required</div>
        </th>
        <th>
            <div>Notes</div>
        </th>
    </tr>
    </thead>
    <tbody>
    <tr>
        <td>iss</td>
        <td>api.iqs.io</td>
        <td>[x]</td>
        <td>The issuing server hostname</td>
    </tr>
    <tr>
        <td>aud</td>
        <td>iqs.io</td>
        <td>[x]</td>
        <td>The intended audience, in this case the iqs.io users. This could in future
            be an app name for mobile etc
        </td>
    </tr>
    <tr>
        <td>sub</td>
        <td>
            <pre>8f51baf7-3835-44a8-9460-cb9ef41a5814</pre>
        </td>
        <td>[x]</td>
        <td>The user's id</td>
    </tr>
    <tr>
        <td>nbf</td>
        <td>2015-05-07T07:05:34Z</td>
        <td>[ ]</td>
        <td>"Not Before" When the token can be used. Could be relevant for gift
            certificate redemption?<span> ISO8601 Formatted</span></td>
    </tr>
    <tr>
        <td>iat</td>
        <td>2015-05-07T07:06:24Z</td>
        <td>[x]</td>
        <td>Issued at. When the token was issued.<span> ISO8601 Formatted</span></td>
    </tr>
    <tr>
        <td>exp</td>
        <td>2015-05-07T09:07:01Z</td>
        <td>[x]</td>
        <td>Expiry time of the claim. ISO8601 Formatted</td>
    </tr>
    <tr>
        <td>jti</td>
        <td>y2gwdiy5oq9nqaor</td>
        <td>[x]</td>
        <td>'JWT ID'. Randomly generated to make sure requested tokens have a unique
            signature, even if generated in the same second.
        </td>
    </tr>
    <tr>
        <td>#user</td>
        <td>
<pre>
{
    "_self": "http://api.iqs.io/users/8f51baf7-3835-44a8-9460-cb9ef41a5814",
    "userId": "8f51baf7-3835-44a8-9460-cb9ef41a5814",
    "#userProfile": { 
        "_self": "http://api.iqs.io/users/8f51baf7-3835-44a8-9460-cb9ef41a5814/user-profile",
        "firstName": "Joe",
        "lastName": "Bloggs"
    }
}
</pre>
        </td>
        <td>[x]</td>
        <td>Representation of the user object</td>
    </tr>
    </tbody>
</table>

Tokens are to be sent using the `Authorization: Bearer <token>` header. Note that there can be some issues passing this particular header especially with Apache, so sometimes it will end up in the application as HTTP_AUTHORIZATION env var rewritten by a rewrite rule. This might not be an issue with nginx.
To get a token, the user will exchange their username/password encoded with base64 and passed in the `Authorization: Basic <token>` header. Or if using a separate auth provider like Facebook their access token can be exchanged using the `Authorization: Token <token>`.
While still valid, tokens can be exchanged for a new one using a refresh endpoint.
