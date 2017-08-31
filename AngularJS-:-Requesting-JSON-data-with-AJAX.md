If you’re someone who is only just getting their feet wet with AngularJS development, you’ll eventually reach a point where you can’t learn much more without data to manipulate. You’ve probably realized trying to learn Angular while also learning to write an API and a database can be quite a headache. So, how do we get working data without taking the focus away from learning Angular?
Let’s take a simple example: your app has users and you want to display their name and maybe some additional info about them. You don’t have a database or API, but you still want to flesh out the business logic. With Angular Services and JSON data, we can totally make this possible. Let’s start with the JSON data.


# Your JSON Data
There are plenty of ways to implement data into your Angular services — some open source and others not so much. For the sake of simplicity, this tutorial will use static JSON files. Here is an example of some mock user data you might want to include in your app:

```
[
    {
        “name”: “Ankit”,
        “age” : “26”,
        “eyeColor” : “blue”
    },
    {
        “name”: “Sushant”,
        “age” : “45”,
        “eyeColor”: “hazel”
    },
    {
        “name”: “John”,
        “age” : “35”,
        “eyeColor”: “brown”
    }
]
```

# Custom Angular Services and $HTTP
To get our data into our app, we need to hook it up to an Angular Service. Angular Services help our app by keeping the server side logic separate from our business logic. In our case, we’ll use it to handle API requests to retrieve our mock data. This will ensure that we can reuse those requests while also keeping that code out of our controller. Our service, which is a normal javascript file, looks like this:

```
(function() {
    
    var app = angular.module(‘modusDemo’);
    app.service(‘userService’, function($http) {
        this.getUsers =function() {
            return $http.get(‘userData.json’);
        }
    })
})();
```