I have planned to start writing about AngularJS. I have begun to learn AngularJS a few months back, it's a great feature for website UI developers. It is also easy to learn with interesting features available.

* AngularJS version 1.0 was released in 2012.

* Reference for Angular js Tutorial: W3Schools, Tutorialspoint and C# Corner.

### AngularJS Basics

AngularJS is a full featured JavaScript framework, with the core goal of simplification. It excels at building dynamic, single page web apps and supports the Model View Controller (MVC) programming structure. It powers sites include Google, Virgin America, and HBO’s mobile site for iPad. Other highlights:

* Open-source, front-end JavaScript framework developed by Google
* A library of JavaScript code based on standard JS and HTML, with minimal modifications (meaning, it’s less likely to break)
* Handles the heavy lifting of DOM manipulation and AJAX glue that once had to be coded from scratch
* Encourages the developer to use modular building blocks of JavaScript code that can be categorized and are easy to test
* Can be added to any HTML page with a <script> tag

### Tech differentiators of AngularJS include:

* Two-way data bindings
* Controllers
* Expressions, which bind data to HTML
* $Scope, a novel way of handling variable dependency and global variables
* Directives, which extend HTML attributes. “Extending” is the key to how AngularJS works

![](https://qph.ec.quoracdn.net/main-qimg-e4fd26b9a1713b64a0f2915bc32527e6.webp)

### Why to use AngularJS

AngularJS gives you everything you need to build the client-side of an application. It will also make it easier to keep your web project organized and modular to avoid repeating code. Advanced features like two-way data binding and dependency injection allow you to quickly create visually stunning and engaging applications that would otherwise take months of development time if you used vanilla JavaScript and jQuery.

* **AngularJS is opinionated.** As a comprehensive client-side solution, AngularJS is naturally opinionated on how a CRUD application should be developed. That means there is definitely an “Angular” way of building a web project, and you’ll need to check with the development team as to whether AngularJS is a right fit for your project’s development workflow.
* **Not all projects require a framework as robust as AngularJS.** For simpler websites, there are lighter weight frameworks like Backbone.js that are better suited to the task.
* **Not suited for data intensive or tricky DOM manipulation.** AngularJS uses “dirty checking” when managing changes to the DOM—the AngularJS digest checks all variables watched by all $scopes for changes. Any value change among any of the variables forces an update of the DOM. While this isn’t a problem for your average website, applications that require heavy DOM manipulation like GUI (Graphic User Interface) editors and video games will start to lag. Another noteworthy use-case where AngularJS would run into trouble is large photo galleries that see huge volumes of traffic, like Instagram—while there are workarounds, you are better off using a more powerful rendering engine for your view, like React.

### Best AngularJS world known applications created :

* PayPal
* Netflix
* Weather
* The Guardian
* Lego


### I will describe the components of AngularJS with suitable examples-

AngularJS extends HTML with **ng-directives**.

* **ng-app** − This directive defines and links an AngularJS application to HTML.

* **ng-model** − This directive binds the values of AngularJS application data to HTML input controls.

* **ng-bind** − This directive binds the AngularJS Application data to HTML tags.

**Step 1 − Load framework**

```
<script src = "https://ajax.googleapis.com/ajax/libs/angularjs/1.3.14/angular.min.js"></script>
```

**Step 2 − Define AngularJS Application using ng-app directive**

``
<div ng-app = "">
   ...
</div>
```

**Step 3 − Define a model name using ng-model directive**

```<p>Enter your Name: <input type = "text" ng-model = "name"></p>```

**Step 4 − Bind the value of above model defined using ng-bind directive.**

```<p>Hello <span ng-bind = "name"></span>!</p>```

### First Example

```<html>
   
   <head>
      <title>AngularJS First Application</title>
   </head>
   
   <body>
      <h1>Sample Application</h1>
      
      <div ng-app = "">
         <p>Enter your Name: <input type = "text" ng-model = "name"></p>
         <p>Hello <span ng-bind = "name"></span>!</p>
      </div>
      
      <script src = "https://ajax.googleapis.com/ajax/libs/angularjs/1.3.14/angular.min.js"></script>
      
   </body>
</html>```

### EVERYTHING CHANGES WITH ANGULAR 2.0

After Angular 2 initially left Beta on May 2, 2016, and a “final” official release of Angular 2.0.0 on September 14, 2016, the Angular team has finally ditched the tentative “-rc.x” versioning system for something more traditional and production worthy. More than an update, Angular 2 is a major rewrite of the AngularJS framework. Here’s a brief list of what’s new with Angular 2:

* **Angular 2 is based entirely on components**—say goodbye to $scope and controllers, and hello to @components, Angular’s latest take on the dependency injection model. A component is basically a directive with a template.
* Streamlined directives—Creating your own directives has gotten even easier with the new @Directive annotation, simply set your selector, properties, and host listeners.
* **ECMAScript 6 (ES6)**—Angular 2.0 supports the latest JavaScript standard.
* **Support for TypeScript**— great news for .NET developers, Microsoft’s open-source extension to ES6 will be supported by Angular 2. That means you get access to all the advantages, libraries, and technologies associated with TypeScript.
* **Server-Side Rendering**— One-way AngularJS was starting to show its age was its lack of server-side rendering. In addition to link previews in message posts, progressive enhancement (static server rendered view for cases where JavaScript is disabled in the browser), and the advantages of server rendered content for SEO, it was simply a faster form of rendering a view upon initial loading of a web page. Since Angular 2 was rewritten from the ground up, this feature was naturally included in the update.


