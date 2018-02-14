# Introduction
Angular offers the ability to create powerful animations and activate them based on a variety of factors.

One of the changes from Angular 2 to 5 was the fact that they moved the animation functions from the angular core library, into their own animations library. 

# Following adjustments are required:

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

# Animation States and transitions
* Remember when we imported a trigger function up top? The trigger animation function is the starting point of each unique Animation animation.
* The first argument accepts the name of the animation, and the second argument accepts all of the other animation functions that we imported.
* The state function allows you to define different states that you can call and transition between. The first argument accepts a unique name, and the second argument accepts the style function.

~~~javascript
animations: [
    trigger('divState', [
      state('normal', style({
        background-color: 'red',
        transform: 'translateX(0)'
      })),
      state('highlighted', style({
        background-color: 'blue',
        transform: 'translateX(100px)'
      })),
      transition('normal <=> highlighted', animate(300)),
      transition('highlighted => normal', animate(800))
    ]),
]
~~~

Notice the comma after the trigger function? That's there so that you can define multiple animations, each with unique animation names defined within the first argument.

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