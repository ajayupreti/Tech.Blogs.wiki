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

Next, we have to add the animations property to the @Component() decorator:

* Remember when we imported a trigger function up top, The trigger animation function is the starting point of each unique Animation animation.
* The first argument accepts the name of the animation, and the second argument accepts all of the other animation functions that we imported.

~~~javascript
@Component({
  selector: 'app-root',
  template: `
  <p>I will animate</p>
  `,
  styles: [``],
  animations: [
    trigger('myAwesomeAnimation', [

    ]),
  ]
})
~~~

# Animation States and transitions

* The state function allows you to define different states that you can call and transition between. The first argument accepts a unique name, and the second argument accepts the style function.

![](https://2.bp.blogspot.com/-ZxUDP4yKl2A/WYr5k8hgc8I/AAAAAAAAQc8/Le6M3ZxuKTca2o4tcvZHJHxRYqWzGYnVgCEwYBhgL/s1600/Angular%2B4%2BAnimations%2BExample.png)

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

# Multi-step animations with keyframes

What if you want to control the intermediate steps in an animation? That’s where keyframes come in.

Every keyframe has an offset ranging from 0.0 to 1.0, which represents its position in time relative to the animation duration. If an animation runs for 1000ms, a keyframe offset of 0.25 is equivalent to 250ms.

Let’s build on the last example with keyframes.



# Adding Animation callbacks

A callback is fired when an animation is started and also when it is done.

In the keyframes example, you have a trigger called @divState. You can hook those callbacks like this:
~~~javascript
transition('* => move',
  animate('2000ms', keyframes([
    style({transform: 'translateX(0)    rotateY(0)',        offset: 0}),
    style({transform: 'translateX(50%)  rotateY(90deg)',    offset: 0.33}),
    style({transform: 'translateY(-75%) rotateY(180deg)',   offset: 0.66}),
    style({transform: 'translateX(-100%)',                  offset: 1.0})
  ])
))
~~~

~~~javascript
<div style="width: 100px; height: 100px"
        [@divState]="state"
        (@divState.start)="animationStarted($event)"
        (@divState.done)="animationEnded($event)">
</div>
~~~

The callbacks receive an AnimationEvent that contains useful properties such as fromState, toState and totalTime.

This, in a nutshell, is how animations work in Angular. 