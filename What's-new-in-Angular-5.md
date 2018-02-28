Angular 5 was announced to the world on November 1, 2017. The previous Angular version was 4.4.0. This release focused on making Angular smaller and faster to use. Let's go through the major changes in version 5.

## 1. Faster Compiler in Angular 5
A lot of improvements have been made to the Angular compiler to make it faster. The Angular compiler now leverages TypeScript transforms. You can take advantage of it by running:

~~~javascript
ng serve --aot
~~~
Angular.io was used as a case study and the compiler pipeline saved 95% of the build time when an incremental AOT build was performed on it.

##  2. Http Deprecated, HttpClient Here to Stay
Before version 4.3, the @angular/http module was used for making HTTP requests in Angular applications. The Angular team has now deprecated Http in version 5. The HttpClient API from @angular/common/http package that shipped in version 4.3 is now recommended for use in all apps. The HttpClient API features include:

Typed, synchronous response body access, including support for JSON body types.
JSON is an assumed default and no longer needs to be explicitly parsed.
Interceptors allow middleware logic to be inserted into the pipeline.
Immutable request/response objects.
Progress events for both request upload and response download.
Post-request verification & flush based testing framework.

~~~javascript
import { HttpClientModule } from '@angular/common/http';
~~~

##  3. Support for Multiple Export Alias in Angular 5
In Angular 5, you can now give multiple names to your components and directives while exporting. Exporting a component with multiple names can help your users migrate without breaking changes.

~~~javascript
import { Component } from '@angular/core';

@Component({
  selector: 'app-root',
  templateUrl: './app.component.html',
  styleUrls: ['./app.component.css'],
  exportAs:'dashboard, logBoard'
})
export class AppComponent {
  title = 'app';
}
~~~

## 4. Internationalized Number, Date, and Currency Pipes
Angular 5 ships with the new number, date, and currency pipes that increase standardization across browsers and eliminate the need for i18n polyfills. 

~~~javascript
import { NgModule } from '@angular/core';
  import { CommonModule, DeprecatedI18NPipesModule } from '@angular/common';

  @NgModule({
    imports: [
      CommonModule,
      // import deprecated module after
      DeprecatedI18NPipesModule
    ]
  })
  export class AppModule { }
~~~

## 5. Improved Decorator Support in Angular 5

Angular 5 now supports expression lowering in decorators for lambdas, and the value of useValue, useFactory, and data in object literals. Furthermore, a lambda can be used instead of a named function like so:

**In Angular 5**

~~~javascript
  Component({
    provider: [{provide: 'token', useFactory: () => null}]
  })
  export class MyClass {}
~~~

**Before Angular 5**

~~~javascript
  Component({
    provider: [{provide: 'token', useValue: calculated()}]
  })
  export class MyClass {}
~~~

## 6. Forms Validation in Angular 5
In Angular 5, forms now have the ability to decide when the validity and value of a field or form are updated via on blur or on submit, instead of every input event.

**Example Usage**

~~~html
<input name="nickName" ngModel [ngModelOptions]="{updateOn: 'blur'}">
~~~

**Another Example**
~~~html
<form [ngFormOptions]="{updateOn: 'submit'}">
~~~

**In the case of Reactive forms, you can add the option like so:**

~~~javascript
ngOnInit() {
  this.newUserForm = this.fb.group({
    userName: ['Bob', { updateOn: 'blur', validators: [Validators.required] }]
  });
}
~~~

## 7. Animations in Angular 5
In Angular 5, we have two new transition aliases, :increment and :decrement.

~~~javascript

animations: [
  trigger('bannerAnimation', [
   transition(":increment", group([
     query(':enter', [
       style({ left: '100%' }),
       animate('0.5s ease-out', style('*'))
     ]),
     query(':leave', [
       animate('0.5s ease-out', style({ left: '-100%' }))
     ])
   ])),
   transition(":decrement", group([
     query(':enter', [
       style({ left: '-100%' }),
       animate('0.5s ease-out', style('*'))
     ]),
     query(':leave', [
       animate('0.5s ease-out', style({ left: '100%' }))
     ])
   ])),
 ])
]

~~~

## Deprecations and Other Updates
* `NgFor` has been removed as it was deprecated since v4. Use `NgForOf` instead. This does not impact the use of `*ngFor` in your templates.
* `NgProbeToken` has been removed from `@angular/platform-browser` as it was deprecated since v4. Import it from `@angular/core` instead.

## Upgrading to Angular 5
The Angular team built a [Upgrading tool](https://angular-update-guide.firebaseapp.com/) to make upgrading as easy as possible.

## Conclusion
Angular 5 came loaded with new features and significant improvements.
