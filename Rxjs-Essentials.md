# Introduction
* Reactive programming combines methods and concepts of functional programming techniques to give new approach to asynchronous programming.

* RxJs stands for Reactive Extensions for Javascript.

* RxJS is a library for reactive programming using Observables to make it easier to compose asynchronous or callback-based code.

* RxJS is about pushing data to the subscribers over time.

## The main players of RxJS
![](https://yakovfain.files.wordpress.com/2017/08/ch5_producer_observable_subscribers.png)
### Observable
It is a data stream that pushes data over time. An observable gets data from some data source (a socket, an array, UI events) one element at a time. 
To be precise, an observable knows how to do three things:

* Emit the next element to the observer
* Throw an error on the observer
* Inform the observer that the stream is over

### Observer
The observer is a consumer of observable values. It is an object/function which knows how to handle the data. An observer object provides up to three callbacks:

* The function to handle the next element emitted by the observable
* The function to handle errors thrown by the observable
* The function to handle the end of stream

### Subscriber
The subscriber connects an observable and observer by invoking the method subscribe() and disconnects them by invoking unsubscribe().

### Operator
It is a function which can be applied to trim values or en-route value transformation

### Subject
Includes both an Observable and Observer(s)


## Creating Observables
There are different ways of turning a data piece or data source into an Observable:

**1. Observable.from([1,2,3,4,5])**

converts an array or iterable into Observable. You can also use any an iterable data collection or a generator function as an argument of from()

**2. Observable.create(myObserver)**

returns an Observable that can invoke methods on Observer that you will create and supply as an argument

**3. Observable.fromEvent(myInput, 'keyup')**

converts an event into an Observable

**4. Observable.fromPromise(myPromise)**

converts a Promise into an Observable

**5. Observable.of(1,2,3)**

turns the sequence of numbers into an Observable

**6. Observable.range(100)**

returns a sequence of integers (0,1,2,3…) in the specified range

**7. Observable.interval(100)**

returns a sequence of integer (0,1,2,3…) every second

## RxJS Operators

![](https://raw.githubusercontent.com/rohit120582sharma/Documentation/master/images/operator.png)

Operators are methods on the Observable type, such as .map(...), .filter(...), .merge(...), etc. When called, they do not change the existing Observable instance. Instead, they return a new Observable, whose subscription logic is based on the rest Observable.

### The map() operator
The map() operator transforms one value to another. It takes a given value from the observable stream and applies the provided transforming function to it.

![](https://yakovfain.files.wordpress.com/2017/08/ch5_map.png?w=760&h=265)

### The filter() operator
The filter() operator takes a function predicate as an argument, which returns true if the emitted value meets the criteria, or false otherwise. Only the values that meet the criteria will make it to the observer.

![](https://yakovfain.files.wordpress.com/2017/08/ch5_filter.png?w=760&h=269)

### The reduce() operator
The operator reduce() that allows you aggregate values emitted by an observable.

![](https://raw.githubusercontent.com/rohit120582sharma/Documentation/master/images/rxjs-reduce-operator.png)


## Combining RxJS Observables

* ### The concat() operator
Subscribe to the next observable only when the previous completes. It's useful for a sequential processing, e.g. HTTP requests.
```
// Emulate first HTTP request that takes 3 sec
let threeSecHTTPRequest = Observable.timer(3000).mapTo('First response');
// Emulate second HTTP request that takes 1 sec
let oneSecHTTPRequest = Observable.timer(1000).mapTo('Second response');
// Subscription
Observable
	.concat(threeSecHTTPRequest, oneSecHTTPRequest)
	.subscribe(res=>console.log(res));
```

* ### The merge() operator
Combining observables of the same type. It emits data of multiple observables interleave

```
// Emulate first HTTP request that takes 3 sec
let threeSecHTTPRequest = Observable.timer(3000).mapTo('First response');
// Emulate second HTTP request that takes 1 sec
let oneSecHTTPRequest = Observable.timer(1000).mapTo('Second response');
// Subscription
Observable
	.merge(threeSecHTTPRequest, oneSecHTTPRequest)
	.subscribe(res=>console.log(res));
```

* ### The flatMap() operator
In some cases, you need to treat each item emitted by an observable as another observable. In other words, the outer observable emits the inner observables. Does it mean that we need to write nested subscribe() calls (one for the outer observable and another for the inner one)? No, we don’t. The flatMap() operator takes each item from the outer observable and auto-subscribes to it.

The flatMap() is used to “transform the items emitted by an observable into observables, then flatten the emissions from those into a single observable”.

In RxJS, flatMap() is an alias of mergeMap() so these two operators have the same functionality.

```
getDrinks()
	.flatMap(drinks=>drinks)
	.subscribe(
		(drink)=>{ console.log("Subscriber got " + drink.name + ": " + drink.price); },
		(error)=>{ console.err(error); },
		()=>{ console.log("The stream of drinks is over"); }
	);
```


## Subject

A RxJS Subject is an object that contains the observable and observer(s). This means that you can push the data to its observer(s) using next() as well as subscribe to it. A Subject can have multiple observers, which makes it useful when you need to implement for multi-casting – emit a value to multiple subscribers.

## Multicasting with BehaviorSubject
* Behavior Subject is a type of subject
* Represent a value that changes over time
* Every subscriber gets the initial or the latest value emitted by the BehaviorSubject
* Examples: login status, state
```
/* app.state.service.ts */

export class AppStateService{
	public stateEvent:BehaviorSubject<string> = new BehaviorSubject('');

	constructor(){
	}
	set searchCriteria(value:string){
		this.stateEvent.next(value);
	}
}
```

```
/* app.search.component.ts */

export class AppSearchComponent{
	private searchInput:FormControl;

	constructor(private stateService:AppStateService){
		this.searchInput
			.valueChanges
			.debounceTime(300)
			.do(value=>console.log(`The user entered ${value}`))
			.subscribe(
				(searchValue)=>{
					this.stateService.searchCriteria = searchValue;
				}
			);
	}
}
```

```
/* app.ebay.component.ts */

export class AppEbayComponent implements OnDestroy{
	private searchFor:string;
	private subscription:Subscription;

	constructor(private stateService:AppStateService){
		this.subscription = this.stateService
					.stateEvent
					.subscribe(
						(event)=>{
							this.searchFor = event;
						}
					);
	}
	ngOnDestroy(){
		this.subscription.unsubscribe();
	}
}
```