	                                     Routing

Each route can have different attributes; some of the common attributes are:
path - URL to be shown in the browser when application is on the specific route
component - component to be rendered when the application is on the specific route
redirectTo - redirect route if needed; each route can have either component or redirect attribute defined in the route (covered later in this chapter)
pathMatch - optional property that defaults to 'prefix'; determines whether to match full URLs or just the beginning. When defining a route with empty path string set pathMatch to 'full', otherwise it will match all paths.
children - array of route definitions objects representing the child routes of this route (covered later in this chapter).

RouterModule:
RouterModule.forRoot takes the Routes array as an argument and returns a configured router module.

Route Parameter:
- To display details for specific things for eg:- display detail of particular employee then we use id of that employee. Id in the path places the parameter in the path. It should be use like localhost:4200/employee/3.
https://gist.github.com/anonymous/f2eaec5d4edc09f85c608b0cc56030e3

Child Routes:
When some routes may only be accessible and viewed within other routes it may be appropriate to create them as child routes.
https://gist.github.com/lavina-desai/befaa5282b5d966b52988aa0c9c9f554
