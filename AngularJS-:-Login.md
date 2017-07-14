## The conditions

There are only three points in the application where the login modal should appear:

* When I’m on a welcome page and I click “Login”.
* When I am not logged in and I attempt to visit a page that requires a login, e.g. my profile page.
* When I attempt to make a request that requires a login, e.g. my session has expired whilst I’m attempting to post something.

## Determining which pages require a logged in user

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
