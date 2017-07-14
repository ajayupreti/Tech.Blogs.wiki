In today’s I will explain a very useful tutorial which will help all AngularJS beginner and just started with angularJS, then you should keep close attention in this post. This is a very basic tutorial which helps you to create a simple login page using angular js, PHP, and MySQL.

### Login conditions

**There are only three points in the application where the login modal should appear:**

* When I’m on a welcome page and I click “Login”.
* When I am not logged in and I attempt to visit a page that requires a login, e.g. my profile page.
* When I attempt to make a request that requires a login, e.g. my session has expired whilst I’m attempting to post something.

### Routing of pages

**we'll be defining our application routes, for example, how to handle a request like /home. In order to define routes, we'll need an AngularJS module called ngRoute. To use ngRoute we first need to inject it or add it into our application. We'll use angular.module to add the ngRoute module to our app as shown below:** 

```
angular.module('myApp', [
  'ngRoute'
])
```

The ngRoute module has a component called $routeProvider which is useful for configuring routes. We'll inject $routeProvider into the config method of angular.module and define our routes in its callback function as shown below:

```
 
angular.module('myApp', [
  'ngRoute'
]).
config(['$routeProvider', function($routeProvider) {
     // Routes will be here
}]);
```

Next, open up index.html and remove the script references to view1 and view2. Remove everything from the body of index.html except the script references and the div shown below with the ngView directive.

```
<div ng-view></div>
```

ngView is a directive which helps to render the view attached to a particular route into the main layout, index.html. So each time the route changes, the content of the above-shown div changes.

Now let's create a new view for the user to Login. Inside the app, directory creates a new folder called home. Inside the home, create two files called home.html and home.js. Open up home.html and include the following HTML code:



