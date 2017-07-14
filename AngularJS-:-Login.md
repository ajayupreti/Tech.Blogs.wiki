In today’s I will explain a very useful tutorial which will help all AngularJS beginner and just started with angularJS, then you should keep close attention in this post. This is a very basic tutorial which helps you to create a simple login page using angular js, PHP, and MySQL.

### The conditions

There are only three points in the application where the login modal should appear:

* When I’m on a welcome page and I click “Login”.
* When I am not logged in and I attempt to visit a page that requires a login, e.g. my profile page.
* When I attempt to make a request that requires a login, e.g. my session has expired whilst I’m attempting to post something.

### Determining which pages require a logged in user

There are many advantages to using ui-router over ngRoute and in this case, we will be taking advantage of how we can attach additional properties to a route and how those properties will cascade down to the children of that route. In the following code, we make sure to set a requireLogin property for each state.

```
// routes.js

app.config(function ($stateProvider) {

  $stateProvider
    .state('welcome', {
      url: '/welcome',
      // ...
      data: {
        requireLogin: false
      }
    })
    .state('app', {
      abstract: true,
      // ...
      data: {
        requireLogin: true // this property will apply to all children of 'app'
      }
    })
    .state('app.dashboard', {
      // child state of `app`
      // requireLogin === true
    })

});
```

Clearly, for routes that do not require a login, we set requireLogin to false. We could leave this undefined, but I prefer to show my intent.

### Building the loginModal service

The following is an example of how I might write such a wrapper for the $modal service.

```
// loginModal.js

app.service('loginModal', function ($modal, $rootScope) {

  function assignCurrentUser (user) {
    $rootScope.currentUser = user;
    return user;
  }

  return function() {
    var instance = $modal.open({
      templateUrl: 'views/loginModalTemplate.html',
      controller: 'LoginModalCtrl',
      controllerAs: 'LoginModalCtrl'
    })

    return instance.result.then(assignCurrentUser);
  };

});
```

