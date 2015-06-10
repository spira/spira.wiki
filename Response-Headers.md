
## Status Codes
[All of the status codes](http://en.wikipedia.org/wiki/List_of_HTTP_status_codes) should be used where applicable. The angular app will intercept any `4xx` or `5xx` error as a critical error, displaying the error message to the user, with the intention that they can raise a ticket (Maybe add automatic JIRA/Zendesk issue creation to this page)
Sometimes an exception is expected, for example when a HEAD request is issued for a user email address for checking if a user has already registered, `404 Not Found` might be the expected condition. In this case the angular app will suppress the interceptor.
`401 Unauthorised` requests should be sent when the auth token has failed for any reason. The client app will handle the reason appropriately based on the exception message/key and prompt the user to take appropriate action (log in again for example).

## Headers
Header should be used for any metadata that needs to be send with the request. Meta data should never be sent in the body of a request. There are [many established headers](http://en.wikipedia.org/wiki/List_of_HTTP_header_fields), so use them in preference before creating a custom header.
Custom headers should not include the `x-` prefix. This convention [has been deprecated](http://tools.ietf.org/html/rfc6648).