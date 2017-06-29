I have planned to start writing about AngularJS. I have begun to learn AngularJS a few months back, it's a great feature for website UI developers. It is also easy to learn with interesting features available.

Front-end web developers rely most heavily on JavaScript (JS) to create the interactive aspects of a website that users see in their browsers—and, where there’s JS, there are frameworks and libraries being employed to streamline and simplify its complex code. AngularJS a comprehensive JavaScript framework—and it gives AngularJS developers everything they need to set up the front-end of a web application, with a modular approach to web design and a large support community.

* Angular is open source, completely free and used by thousands of developers around the world. It is licensed under the Apache license version 2.0.

* AngularJS version 1.0 was released in 2012.

* Miško Hevery, a Google employee, begun to work with AngularJS in 2009.

* The idea turned out very well and the project is now officially supported by Google.

* Reference for Angular js Tutorial: W3Schools,Tutorialspoint and C# Corner Member DJ for Angular Js.

## AngularJS Basics

AngularJS is a full featured JavaScript framework, with the core goal of simplification. It excels at building dynamic, single page web apps and supports the Model View Controller (MVC) programming structure. It powers sites include Google, Virgin America, and HBO’s mobile site for iPad. Other highlights:

* Open-source, front-end JavaScript framework developed by Google
* A library of JavaScript code based on standard JS and HTML, with minimal modifications (meaning, it’s less likely to break)
* Handles the heavy lifting of DOM manipulation and AJAX glue that once had to be coded from scratch
* Encourages the developer to use modular building blocks of JavaScript code that can be categorized and are easy to test
* Can be added to any HTML page with a <script> tag

## Tech differentiators of AngularJS include:

* Two-way data bindings
* Controllers
* Expressions, which bind data to HTML
* $Scope, a novel way of handling variable dependency and global variables
* Directives, which extend HTML attributes. “Extending” is the key to how AngularJS works

## Why to use AngularJS

AngularJS gives you everything you need to build the client-side of an application. It will also make it easier to keep your web project organized and modular to avoid repeating code. Advanced features like two-way data binding and dependency injection allow you to quickly create visually stunning and engaging applications that would otherwise take months of development time if you used vanilla JavaScript and jQuery.

* **AngularJS is opinionated.** As a comprehensive client-side solution, AngularJS is naturally opinionated on how a CRUD application should be developed. That means there is definitely an “Angular” way of building a web project, and you’ll need to check with the development team as to whether AngularJS is a right fit for your project’s development workflow.
* **Not all projects require a framework as robust as AngularJS.** For simpler websites, there are lighter weight frameworks like Backbone.js that are better suited to the task.
* **Not suited for data intensive or tricky DOM manipulation.** AngularJS uses “dirty checking” when managing changes to the DOM—the AngularJS digest checks all variables watched by all $scopes for changes. Any value change among any of the variables forces an update of the DOM. While this isn’t a problem for your average website, applications that require heavy DOM manipulation like GUI (Graphic User Interface) editors and video games will start to lag. Another noteworthy use-case where AngularJS would run into trouble is large photo galleries that see huge volumes of traffic, like Instagram—while there are workarounds, you are better off using a more powerful rendering engine for your view, like React.

##  I will describe the components of AngularJS with suitable examples-

* **STEP 1 -The ng-app directive tells AngularJS that the <div> element is the "owner" of an AngularJS application**


![](http://csharpcorner.mindcrackerinc.netdna-cdn.com/UploadFile/91b369/basics-of-angular-js-part-1/Images/image1.png)

* **STEP 2- The ng-model directive binds the value of the input field to the application variable name.**


![](http://csharpcorner.mindcrackerinc.netdna-cdn.com/UploadFile/91b369/basics-of-angular-js-part-1/Images/image2.png)

* **STEP 3-The ng-bind directive binds the innerHTML of the <p> element to the application variable name.**


![](http://csharpcorner.mindcrackerinc.netdna-cdn.com/UploadFile/91b369/basics-of-angular-js-part-1/Images/image3.png)

## EVERYTHING CHANGES WITH ANGULAR 2.0

After Angular 2 initially left Beta on May 2, 2016, and a “final” official release of Angular 2.0.0 on September 14, 2016, the Angular team has finally ditched the tentative “-rc.x” versioning system for something more traditional and production worthy. More than an update, Angular 2 is a major rewrite of the AngularJS framework. Here’s a brief list of what’s new with Angular 2:

* **Angular 2 is based entirely on components**—say goodbye to $scope and controllers, and hello to @components, Angular’s latest take on the dependency injection model. A component is basically a directive with a template.
* Streamlined directives—Creating your own directives has gotten even easier with the new @Directive annotation, simply set your selector, properties, and host listeners.
* **ECMAScript 6 (ES6)**—Angular 2.0 supports the latest JavaScript standard.
* **Support for TypeScript**—great news for .NET developers, Microsoft’s open-source extension to ES6 will be supported by Angular 2. That means you get access to all the advantages, libraries, and technologies associated with TypeScript.
* **Server-Side Rendering**—One way AngularJS was starting to show its age was its lack of server-side rendering. In addition to link previews in message posts, progressive enhancement (static server rendered view for cases where JavaScript is disabled in the browser), and the advantages of server rendered content for SEO, it was simply a faster form of rendering a view upon initial loading of a webpage. Since Angular 2 was rewritten from the ground up, this feature was naturally included in the update.


