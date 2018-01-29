# Introduction
Reactive programming combines methods and concepts of functional programming techniques to give new approach to asynchronous programming.

RxJs stands for Reactive Extensions for Javascript.

RxJS is a library for reactive programming using Observables to make it easier to compose asynchronous or callback-based code.

RxJS is about pushing data to the subscribers over time.

## The main players of RxJS

### Observable
It is a data stream that pushes data over time. An observable gets data from some data source (a socket, an array, UI events) one element at a time. To be precise, an observable knows how to do three things:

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