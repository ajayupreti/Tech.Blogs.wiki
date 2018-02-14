# Introduction
Angular offers the ability to create powerful animations and activate them based on a variety of factors.

One of the changes from Angular 2 to 5 was the fact that they moved the animation functions from the angular core library, into their own animations library. 

# Specifically, the following adjustments are required:

* You probably need to install the new animations package (running the command never hurts): `npm install --save @angular/animations `
* Add the `BrowserAnimationsModule`  to your imports[]  array in `AppModule`
* This Module needs to be imported from` @angular/platform-browser/animations`  => `import { BrowserAnimationsModule } from '@angular/platform-browser/animations'`  (in the AppModule).

# Getting your component ready for animation

First, we need to import some animation functions to the top of the intended component:


`import { trigger,state,style,transition,animate,keyframes } from '@angular/animations'; `

For animation to work, all of these functions with exception to keyframes is required. If your component template won't include multi-step animations, then you can omit keyframes.

Next, we have to add the animations property to the @Component() decorator:

~~~javascript
@Component({
  selector: 'app-root',
  template: `
  <p>I will animate</p>
  `,
  styles: [``],
  animations: [

   // Define animations here.

  ]
})
~~~

Just to make things simple, we're using inline HTML and CSS here. 
Next, let's define an actual animation.

# Adding Animation callbacks

A callback is fired when an animation is started and also when it is done.

In the keyframes example, you have a trigger called @divState. You can hook those callbacks like this:

~~~javascript
<div style="width: 100px; height: 100px"
        [@divState]="state"
        (@divState.start)="animationStarted($event)"
        (@divState.done)="animationEnded($event)">
</div>
~~~

The callbacks receive an AnimationEvent that contains useful properties such as fromState, toState and totalTime.

This, in a nutshell, is how animations work in Angular. 