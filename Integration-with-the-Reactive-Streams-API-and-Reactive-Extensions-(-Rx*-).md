In this article I will try to position this library in relation to the other major APIs and frameworks out there.

* [Reactive Extensions](https://rx.codeplex.com/)
* [Reactive Streams API for the JVM](http://www.reactive-streams.org/)

Radioactive is simpler than these frameworks and only deals with a specific streaming behavior ( PULL, Signaled ).

As an exercise, we can try to describe Radioactive in terms of Streams, publishers, subscribers and signals:

* radioactive expressions are Publishers
* Conversely, Publishers can be exposed as radioactive expressions
* A stream ( Publisher ) exposes a sequence of values
* These values can be either proper values or errors
* At any given point in time a Publisher "contains" one value ( presumably its last value ). You can read this value synchronously
* The Publisher emits a single event. This event signals that its contained value has changed
* radioactive.react() is a Consumer. It is a PULL based consumer with a very specific behavior: It requests a value, waits for a notification that a new value is available, requests another value, etc.
* There is a special "value" that is neither a result or an error. It is represented by a subclass of the Javascript Error class called PendingSignal and signals that the Publisher is in an undefined/pending state. This state may occur at the beginning. Before any data has "arrived".
