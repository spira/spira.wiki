## Internal exceptions
Internal exceptions should always return with a `500 Internal Server Error` status, with the json response always returning a message explaining the issue, and optionally with a stack trace (only in development)

> Internal exception Example
> ```json
> {
>     "message": "Something went wrong",
>     "debug": {
>         "exception": "RuntimeException",
>         "message": "Something went wrong",
>         "code": 0,
>         "file": "/data/api/app/Http/Controllers/TestController.php",
>         "line": 57,
>         "trace": [
>             "#0 [internal function]: App\\Http\\Controllers\\TestController->internalException()",
>             "#1 /data/api/vendor/illuminate/container/Container.php(523): call_user_func_array(Array, Array)",
>             "#2 /data/api/vendor/laravel/lumen-framework/src/Application.php(1297): Illuminate\\Container\\Container->call(Array, Array)",
>             "#3 /data/api/vendor/laravel/lumen-framework/src/Application.php(1262): Laravel\\Lumen\\Application->callControllerCallable(Array, Array)",
>             "#4 /data/api/vendor/laravel/lumen-framework/src/Application.php(1233): Laravel\\Lumen\\Application->callLumenController(Object(App\\Http\\Controllers\\TestController), 'internalExcepti...', Array)",
>             "#5 /data/api/vendor/laravel/lumen-framework/src/Application.php(1201): Laravel\\Lumen\\Application->callControllerAction(Array)",
>             "#6 /data/api/vendor/laravel/lumen-framework/src/Application.php(1186): Laravel\\Lumen\\Application->callActionOnArrayBasedRoute(Array)",
>             "#7 /data/api/vendor/laravel/lumen-framework/src/Application.php(1164): Laravel\\Lumen\\Application->handleArrayBasedFoundRoute(Array)",
>             "#8 /data/api/vendor/laravel/lumen-framework/src/Application.php(1091): Laravel\\Lumen\\Application->handleFoundRoute(Array)",
>             "#9 /data/api/vendor/laravel/lumen-framework/src/Application.php(1036): Laravel\\Lumen\\Application->dispatch(NULL)",
>             "#10 /data/api/public/index.php(28): Laravel\\Lumen\\Application->run()",
>             "#11 {main}"
>         ]
>     }
> }
> ```

## Validation errors
When the request body is invalid (for `POST`, `PUT` and `PATCH` requests) the server must return a `400 Bad Request` exception

When the error is with the entity values or keys, the following structure must be used:

> Example
> ```json
> {
>     "message": "There was an issue with the validation of provided entity",
>     "invalid": {
>         "entityId": [
>             {
>                 "type": "uuid",
>                 "message": "Must be a valid uuid"
>             }
>         ],
>         "email": [
>             {
>                 "type": "missing",
>                 "message": "Value for key email must be set"
>             },
>             {
>                 "type": "email",
>                 "message": "Must be a valid email address"
>             }
>         ]
>     },
>     "debug": {
>         "exception": "ValidationException",
>         "message": "Error with the validation of provided entity",
>         "code": 0,
>         "file": "/data/api/app/Http/Controllers/TestController.php",
>         "line": 57,
>         "trace": [
>             "[...omitted...]"
>         ]
>     }
> }
> ```

> In the above example, the `entityId` key was sent but not valid and `email` key was not sent.

## Validation of multiple entities
When multiple entities are sent eg in a `PUT` or `POST` request, the validation should be as above, however encapsulated in an array, so indicate which entity failed and where it was relative to the passing ones. The ones that pass should be indicated with a `null` value to preserve offset.

Note that when multiple entities are created, they are completed in a transaction and if any one fails the transaction is rolled back. This allows the front end to correct the errors and retry the full request.

> Example:
> ```json
> [
>     null,
>     null,
>     {
>         "message": "There was an issue with the validation of provided entity",
>         "invalid": {
>             "entityId": [
>                 {
>                     "type": "uuid",
>                     "message": "Must be a valid uuid"
>                 }
>             ],
>             "email": [
>                 {
>                     "type": "missing",
>                     "message": "Value for key email must be set"
>                 },
>                 {
>                     "type": "email",
>                     "message": "Must be a valid email address"
>                 }
>             ]
>         },
>         "debug": {
>             "exception": "ValidationException",
>             "message": "Error with the validation of provided entity",
>             "code": 0,
>             "file": "/data/api/app/Http/Controllers/TestController.php",
>             "line": 57,
>             "trace": [
>                 "[...omitted...]"
>             ]
>         }
>     },
>     null
> ]
> ```
> In the above example, four entities were sent, entity 0, 1 and 3 were valid and entity 2 was invalid.