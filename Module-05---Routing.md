## Day 4 - Reactive X, Operators, and Server Communication
### Projects:
|     |     |
| --- | --- |
| [fun-with-routing](https://github.com/kobi2294/Course-012020-Magal-Angular/tree/master/Module%2005/fun-with-routing) | Adding the router module and configuring routes |
| [movies-app](https://github.com/kobi2294/Course-012020-Magal-Angular/tree/master/Module%2005/movies-app) | Building a multi-page data browser app with page params and guards |

### Introduction to Routing
* We talked about the advantages of using the url for in-app navigation
* We saw how to add the `RouterModule` to the application and configure it using the `forRoot` method
* We saw how to define routes, and the components they represent
* We saw how to define a rule that redirects from one address to another
* We saw how to use `RouterLink` for client side navigation
* We saw how to use `RouterLinkActive` to mark navigation bars current view
* We saw how to navigate programmatically
* We saw how to separate the routing logic into a distinct module

### Building a data browser app 
* We saw how to create core module to hold the services and data model
* We understood what "importing" a module really means
    * Making the components, directives and pipes available for use in the consumer module templates
    * Defining providers for services so they may be consumed in the consumer module components
* We defined a data model, data and service that provides data per request
* We saw how to create routes that contain parameters
* We talk about the fact that the routing mechanism is lazy, in the sense that it does not destroy components if the next route can also use them
* We understood that we need to read route parameters using observables, instead of snapshots - using the reactive paradigm
* We saw how to create guards to protect from routing to forbidden pages
* We saw how to make the guard redirect to another route
* We saw the pitfalls of writing asynchronous guards and how to overcome them
* Finally we have created a guard that checks that the user is authenticated, and reroutes him to a login page and then back to the page the user has requested
* Read more about routing in the [angular router documentation](https://angular.io/guide/router). 