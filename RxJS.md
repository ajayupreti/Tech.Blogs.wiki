This article is the first in a series of articles to introduce RxJS. This series of articles start with a small example that walks deep into RxJS's use in a variety of scenarios. Correspondingly, there are also some explanations for the various RxJS operators (if you can not keep going, this article will use a Todo list as an example to show how RxJS combines various synchronous/asynchronous services in this The process, the initial contact with RxJS classmates may be fogged with various operators and combinations, but it does not matter, the purpose of this film is to let everyone understand how RxJS is used 

# Observable

To respond to a user pressing Enter, we first get the user-entered event and turn it into an Observable. In RxJS, we can directly use the fromEvent operator to transform an eventListener directly into an Observable:

```
// src/app.ts
import { Observable } from 'rxjs'

const $input = <HTMLInputElement>document.querySelector('.todo-val')

const input$ = Observable.fromEvent<KeyboardEvent>($input, 'keydown')
    .do(e => console.log(e))

const app$ = input$

app$.subscribe()
```

# Use filter for data filtering

But we do not care about the other values entered by the user, just need to get the value of the press Enter event and respond. At this point we only need to filter this Observable:

```
import { Observable } from 'rxjs'

const $input = <HTMLInputElement>document.querySelector('.todo-val')

const input$ = Observable.fromEvent<KeyboardEvent>($input, 'keydown')
  .filter(r => r.keyCode === 13)
  .do(r => console.log(r))

const app$ = input$

app$.subscribe()
```

# Use map for data transformation

In order to accomplish turning the text in the input box into a to-do item at carriage return, we need to get the value in input and turn it into a todo-item node. This process is a typical map of the process: 
can be compared to the Array Map: [... KeyboardEvent] => [... HTMLElement] 
First enter the EnterEvent to KeyboardEvent map to string, filter out the null value

```
import { Observable } from 'rxjs'

const $input = <HTMLInputElement>document.querySelector('.todo-val')

const input$ = Observable.fromEvent<KeyboardEvent>($input, 'keydown')
  .filter(r => r.keyCode === 13)

const app$ = input$
  .map(() => $input.value)
  .filter(r => r !== '')
  .do(r => console.log(r))

app$.subscribe()
```


# From Observable mergeMap to new Observable
After you create this item, we give them to add their own event listener to complete click on a to-do item, make it into the finished state functions, and can only add new eventListener out after the creation of these item. So this process is the process of Observable <= = map => Observable <MouseEvent> => merge. There is an operator in RxJS that can do this map and merge in one step:

```
//emit 'Hello'
const source = Rx.Observable.of('Hello');
//map to inner observable and flatten
const example = source.mergeMap(val => Rx.Observable.of(`${val} World!`));
//output: 'Hello World!'
const subscribe = example.subscribe(val => console.log(val));
```