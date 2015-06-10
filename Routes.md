## Routes
* The routes in the API must always be representative of resources. The naming convention should largely match the table name in the database, but this is not a requirement (some HABTM tables have a very verbose name, but in the context of a route it can be obvious).
* All routes MUST BE lower case, words separated by hyphens (kebab-case)
Pluralisation of the route name should only occur when the route represents a collection (there is or could be more than one entity)

> #### Example
> 
> There are many Recipes, each one hasOne nutritionalInformation. The route to the nutritional information entity for a recipe would therefore be /recipes/{recipeId}/nutritional-information

* Every entity that is uniquely identifiable by a uuid should be accessible via a top-level parent route. Those that are defined in terms of their parent relationship will need to be a nested route.
* Sometimes it is useful to implement a child route that matches a specific column eg `/users/{userId}/credentials/password` .  This is useful for applying specific permissions to columns. Individual sub-entities should be treated as a partial entity (with the same nested structure as the full entity, just missing values)
