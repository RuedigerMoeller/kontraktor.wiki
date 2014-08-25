## Short introduction to Actors

An actor is similar to a class, except

* a method call (or msg) delivers results asynchronous
* all methods of an actor are executed single threaded (no concurrency)

Technically this is realized by associating a message queue with each instance of an actor. The actor's excecution thread then will read messages (method calls) from this queue and process them in order.

### Why Actor's

* Actors provide an easier way to deal with concurrency compared to conventional multithreading/locking. Especially once a system grows, lock-based multithreaded software gets out of control quickly (race conditions, deadlocks, starvation due to lock contention)
* because of the asynchronous message passing, actor based applications can be easily distributed later on without the need to change the source. This does not work well with 'normal' classes as a synchronous method calls are hit massively by network latency.

### Why another actor framework and not Akka

Akka is a great framework and has paved the way and made the Actor pattern popular and well known. I have taken many ideas from Akka. BUT:

* Akka is somewhat scala'ish, some boilerplate code is required when using it from Java. Kontraktor is for Java, code is very compact, no definition of message classes or actor interfaces required.
* Kontraktor uses a typed Actor implementation (tooling like code completion and refactoring still work)
* Kontraktor differs in design philosophy as it orients for a course grained actor design. The majority of your code still will be plain OOP. A Kontraktor Actor can be seen as kind of replacements for multithreading and to structure your application its possible to run your actors distributed for scaling or other reasons.
* Kontraktor Actors can be assigned more explicitely to threads. There is no magic pony execution service. Has advantages and disadvantages ofc.
* Kontraktor 2.x has a different model for remoting actors.
* Building distributed/SOA/microservice apps with ease is key focus.
