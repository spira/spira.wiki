
## Methods
All standard methods in the HTTP spec should be used. As outlined in the routes section methods are applied to an entity, or a collection of entities. When applied to an entity the entity id _must_ be supplied in the url. See below for more detailed explanation.

#### `HEAD` Collection/Entity
Headers should be exactly the same as a get request. Used for checking on content length or existence of an entity (`200` vs `404`)
#### `GET` Collection
The response shouldn't return any nested entities (See nested entities section below), unless specified in the request.
Pagination should only be implemented if requested by the client, if the response would exceed a size threshold throw a `403 Forbidden` error with a message to explain pagination should be used.
#### `GET` Entity
Due to the frontend always needing some entities, some responses might always have a nested entity returned *only when returning an entity, never a collection*.
#### `POST` Collection
POST should only be used when creating one or more entities where the unique identifier is not known. Generally POST should not be used, as the angular app prefers to generate its own uuids
#### `PUT` Collection
Used to bulk add or replace entities.
Generally this should be avoided as if one or more items fail, the system might be in an undefined state. Implementation wise inserts/updated should be wrapped in a transaction, with the transaction rolled back if any fail.
#### `PUT` Entity
Should be used in favour of POST to create entities. If the entity already exists, it's values should be replaced completely, including nullifying any columns that weren't passed in the request (See PATCH for partial updating).
#### `PATCH` Collection
Update specified columns in bulk for a set of entities. As above for PUT, if any fail the transaction must be rolled back
#### `PATCH` Entity
Update specified columns for an entity
#### `DELETE` Collection
Used for deleting every item in the collection. If an array of entity ids is passed, only those entities should be deleted. Database operations should be contained in a transaction in case any fail.
#### `DELETE` Entity
Delete a single entity.


### Method examples
| Method | Endpoint Type | Example                                          | Response Code              | Response Content                                   |
|--------|---------------|--------------------------------------------------|----------------------------|----------------------------------------------------|
| HEAD   | Any           | HEAD /users                                      | *                          | N/A                                                |
| GET    | Collection    | GET /users                                       | 200 Ok or 304 Not Modified | The collection of users as json array              |
|        | Entity        | GET /users/61b6d05d-68a6-4944-9ba5-a63f5bc58962  | 200 Ok or 304 Not Modified | The user entity as a json object                   |
| POST   | Collection    | POST /users                                      | 201 Created                | The created entity link(s) (only) in the response. |
| PUT    | Collection    | PUT /users                                       | 201 Created                | Array of entity links created/replaced             |
|        | Entity        | PUT /users/61b6d05d-68a6-4944-9ba5-a63f5bc58962  | 201 Created                | Link param of entity created                       |
| PATCH  | Collection    | PATCH /users                                     | 204 No Content             | N/A                                                |
|        | Entity        | PATCH/users/61b6d05d-68a6-4944-9ba5-a63f5bc58962 | 204 No Content             | N/A                                                |
| DELETE | Any           | DELETE /users                                    | 204 No Content             |                                                    |
