In today’s I will explain a very useful tutorial which will help all AngularJS beginner and just started with angularJS, then you should keep close attention in this post. This is a very basic tutorial which helps you to create a simple login page using angular js, PHP, and MySQL.

### Login conditions

**There are only three points in the application where the login modal should appear:**

* When I’m on a welcome page and I click “Login”.
* When I am not logged in and I attempt to visit a page that requires a login, e.g. my profile page.
* When I attempt to make a request that requires a login, e.g. my session has expired whilst I’m attempting to post something.

### Routing of pages

we'll be defining our application routes, for example, how to handle a request like /home. In order to define routes, we'll need an AngularJS module called ngRoute. To use ngRoute we first need to inject it or add it into our application. We'll use angular.module to add the ngRoute module to our app as shown below:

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


```
<div ng-view></div>
```

ngView is a directive which helps to render the view attached to a particular route into the main layout, index.html. So each time the route changes, the content of the above-shown div changes.

Now let's create a new view for the user to Login. Inside the app, directory creates a new folder called home. Inside the home, create two files called home.html and home.js. Open up home.html and include the following HTML code:

**Step 1: Create your HTML (login.html)**

```
<html ng-app="myapp">
<head>
    <link rel="stylesheet" href="css/mystyles.css">
    <link rel="stylesheet" href="css/bootstrap.min.css">
<script type="text/javascript" src="js/angular.min.js"></script>
 <script type = "text/javascript" src = "js/logger.js"></script>
 
</head>
<body ng-controller = "empcontroller">
<form action="">
<h1>Login Form</h1>
<div>
<input type="text" placeholder="Username" required="" id="username" ng-model="user" />
</div>
<div>
<input type="password" placeholder="Password" required="" id="password" ng-model="pswd"/>
</div>
<div class="alert alert-danger" role="alert" ng-show="errorMsg">{{errorMsg}}</div>
<div>
<input type = "button" value = "LOGIN" ng-click = "insertdata()" id = "butt"/>
</div>
</form>
</body>
</html>
```

**Step 2: let’s create our PHP (login.php) file that will help in connecting us to our local database (using WAMP or XAMP ).**

```
<?php
/*
in this tutorial, we want a web app which will authenticate users
before a user can have access to the content of our web app
 
just like i made mention of ...in the previous tutorial,
the $con is to create a new mysqli function, which will help to connect to our database.
if you want to know more about this, try to go to https://easyboy2.wordpress.com/2016/06/20/using-angujarjs-with-php-mysqli-with-the-aid-of-xamp/*/
$con = new mysqli("localhost", "root", "1234", "tutorial1");
 
$data = json_decode(file_get_contents("php://input"));
$username = mysqli_real_escape_string($con, $data->theusername);
$password = mysqli_real_escape_string($con,$data->thepassword);
 
/*Note: we now have a new table in our database with the name
authentication*/
 
$query =("SELECT id FROM authentication WHERE username= '$username' and password= '$password'");
$que = mysqli_query($con, $query);
$count = mysqli_num_rows($que);
 
if($count==1){
echo 'correct';}
else{
echo 'wrong';
}
?>
```

**Step 3: Let us create our external javascript file…(logger.js)**

```
'use strict';
/*
We want to write a function which will communicate with our php file
for user authentication.
*/
var app = angular.module('myapp', [])
app.controller('empcontroller', function($scope, $http){
$scope.insertdata=function(){
console.log("triggered");
$http.post("login.php",{'theusername':$scope.user, 'thepassword':$scope.pswd})
.success(function(data, status, headers, config) {
var mssg = data.MESSAGE;
 
console.log(data);
if(data.trim()==='correct'){
 
window.location.href = 'homes.html';
} else {
$scope.errorMsg = "Login not correct";
}
})
.error(function(data, status, headers, config) {
$scope.errorMsg = 'Unable to LOGIN';
})
 
}});
```





