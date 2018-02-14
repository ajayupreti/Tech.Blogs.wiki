Angular offers the ability to create powerful animations and activate them based on a variety of factors. You can place animations on any HTML elements, and make them occur based on Angular lifecycles, user events and more.

One of the changes from Angular 2 to 4 was the fact that they moved the animation functions from the angular core library, into their own animations library. This means that if you wish to integrate animations within your Angular 4 app, you will need to use npm to install the animations package, as well as import the library within the app.module.ts file. 
## Specifically, the following adjustments are required:

* You probably need to install the new animations package (running the command never hurts): npm install --save @angular/animations 
* Add the BrowserAnimationsModule  to your imports[]  array in AppModule
* This Module needs to be imported from @angular/platform-browser/animations'  => import { BrowserAnimationsModule } from '@angular/platform-browser/animations'  (in the AppModule!)
* You then import trigger , state , style  etc from @angular/animations  instead of @angular/core 

