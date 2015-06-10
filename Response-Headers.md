
## Status Codes
[All of the status codes](http://en.wikipedia.org/wiki/List_of_HTTP_status_codes) should be used where applicable. The angular app will intercept any `4xx` or `5xx` error as a critical error, displaying the error message to the user, with the intention that they can raise a ticket (Maybe add automatic JIRA/Zendesk issue creation to this page)
Sometimes an exception is expected, for example when a HEAD request is issued for a user email address for checking if a user has already registered, `404 Not Found` might be the expected condition. In this case the angular app will suppress the interceptor.

### Specific status code notes
* `201 Created` response code should be sent when an entity is created
* `204 No Content` response code should be sent only when a `200 OK` would have been sent but there is no response body
* `401 Unauthorised` response code should be sent when the auth token has failed for any reason. The client app will handle the reason appropriately based on the exception message/key and prompt the user to take appropriate action (log in again for example).
* `403 Forbidden` response should be sent when an authenticated user tries to do an action they are not allowed to do.
* `400 Bad Request` response code should _only_ be sent when the content type could not be processed (eg malformed json)
* `422 Unprocessable Entity` should be sent for any validation issue
* `405 Method not allowed` should only be used for non implemented or relevant methods. c.f. 403 above


## Headers
Header should be used for any metadata that needs to be send with the request. Meta data should never be sent in the body of a request. There are [many established headers](http://en.wikipedia.org/wiki/List_of_HTTP_header_fields), so use them in preference before creating a custom header.
Custom headers should not include the `x-` prefix. This convention [has been deprecated](http://tools.ietf.org/html/rfc6648).